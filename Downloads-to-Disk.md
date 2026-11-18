# Downloads to Disk

If you are new to OCInferno, read [Getting Started](Getting-Started), [Orchestration Module Reference](Orchestration-Module-Reference), and [Authentication Reference](Authentication-Reference) first.

This page focuses on what is actually written to disk when using `--download`, where files are stored, and which modules/tokens produce each artifact type.

## Table of Contents

- [Download Behavior at a Glance](#user-content-download-behavior-at-a-glance)
- [Output Path Layout](#user-content-output-path-layout)
- [Downloaded Artifacts by Module](#user-content-downloaded-artifacts-by-module)
  - [Object Storage Downloads](#user-content-object-storage-downloads)
  - [Vault Secret Bundle Downloads](#user-content-vault-secret-bundle-downloads)
  - [API Gateway Downloads](#user-content-api-gateway-downloads)
  - [Artifact Registry Downloads](#user-content-artifact-registry-downloads)
  - [Core Compute Downloads](#user-content-core-compute-downloads)
  - [Resource Manager Template Downloads](#user-content-resource-manager-template-downloads)
  - [Functions Config Downloads](#user-content-functions-config-downloads)
  - [Container Instances Config Downloads](#user-content-container-instances-config-downloads)
  - [DevOps Pipeline Config Downloads](#user-content-devops-pipeline-config-downloads)
  - [Certificate Bundle Downloads](#user-content-certificate-bundle-downloads)
  - [DataFlow Script Downloads](#user-content-dataflow-script-downloads)
  - [Data Science Artifact Downloads](#user-content-data-science-artifact-downloads)
- [enum_all Download Tokens](#user-content-enum_all-download-tokens)
- [Quick Command Recipes](#user-content-quick-command-recipes)
- [Troubleshooting](#user-content-troubleshooting)

## Download Behavior at a Glance

- `modules run enum_all --download`
  - Enables download routing for all token groups.
- `modules run enum_all --download <tokens>`
  - Enables download routing only for selected token groups.
- `modules run enum_all --not-downloads <tokens>`
  - Excludes selected token groups. If used alone, behavior is "all tokens except excluded tokens".
- If both `--download` and `--not-downloads` are passed, exclusions are subtracted from the `--download` selection.
- If neither `--download` nor `--not-downloads` is passed, `enum_all` does not route download behavior.

## Output Path Layout

Canonical download layout is:

```text
<output_root>/<workspace>/downloads/<service>/<compartment>/<subdirs...>/<filename>
```

Notes:
- Default output root is `./ocinferno_output`.
- Most modules use session-managed `get_download_save_path(...)`.

## Downloaded Artifacts by Module

### Object Storage Downloads

Module: `enum_objectstorage`

What gets downloaded:
- Object contents from enumerated bucket objects.

Typical path:

```text
.../downloads/objectstorage/<compartment>/<namespace>/<bucket>/<object_path>
```

Common flags:
- `--objects --download`
- Optional filters: `--prefix`, `--name-regex`, `--min-bytes`, `--max-bytes`, `--newer-than`, `--older-than`, `--limit`

### Vault Secret Bundle Downloads

Module: `enum_vault`

What gets downloaded:
- Secret bundle plaintext values (secret versions).

Typical path:

```text
.../downloads/vault/<vault_id>/secrets/<secret_bundle_id>_values.txt
```

Common flags:
- `--secrets --download`
- Optional selectors: `--version-number`, `--version-range`, `--stage`, `--secret-version-name`, `--secret-name`

### API Gateway Downloads

Module: `enum_apigateway`

What gets downloaded:
- API content blobs (OpenAPI/body content)
- API deployment specification blobs
- SDK artifact files
- Optional generated `curl_requests.sh` when `--curl-from-openapi` is used

Typical paths:

```text
.../downloads/api-gateway/<compartment>/api-content/<api_id>/api_content.<ext>
.../downloads/api-gateway/<compartment>/api-spec/<api_id>/deployment_spec.<ext>
.../downloads/api-gateway/<compartment>/sdks/<sdk_id>/<sdk_artifact_filename>
```

Common flags:
- `--apis --download`
- `--sdks --download`
- Optional: `--curl-from-openapi [--base-url ...]`

### Artifact Registry Downloads

Module: `enum_artifactregistry`

What gets downloaded:
- Generic artifact content by path/version (or by artifact id fallback).

Typical path:

```text
.../downloads/artifactregistry/<compartment>/generic_artifacts/<repository_id>/<artifact_path_parent>/<artifact_name>__<version>
```

Common flags:
- `--artifacts --download`
- Optional: `--all` (all versions) or default latest-per-path behavior
- Optional scoping: `--repo-id`, `--path`

### Core Compute Downloads

Module: `enum_core_compute`

What gets downloaded:
- Instance metadata artifacts:
  - user-data text
  - additional metadata JSON/text
- Instance Agent command history JSON per instance
- Instance Agent execution artifacts:
  - execution details JSON
  - execution output text
- Merged per-instance command/output text files

Typical paths:

```text
.../downloads/compute/<compartment>/instance_metadata/<instance_id>_user_data.txt
.../downloads/compute/<compartment>/instance_metadata/<instance_id>_additional_metadata.txt
.../downloads/compute/<compartment>/instance_agent_run_command/<region>_<instance_name>_run_command_history.json
.../downloads/compute/<compartment>/instance_agent_commands/<command_id>/executions/<instance_id>/<sequence>_execution_details.json
.../downloads/compute/<compartment>/instance_agent_commands/<command_id>/executions/<instance_id>/<sequence>_execution_output.txt
.../downloads/compute/<compartment>/instance_agent_commands/<instance_id>_cmds
```

Common flags:
- `--instances --download`
- `--instance-agent-commands --download`
- `--instance-agent-command-executions --download`

### Resource Manager Template Downloads

Module: `enum_resourcemanager`

What gets downloaded:
- Template Terraform config ZIP
- Template logo blob

Typical path:

```text
.../downloads/resource-manager/<compartment>/template-content/<template_id>/template_tf_config.zip
.../downloads/resource-manager/<compartment>/template-content/<template_id>/template_logo
```

Common flags:
- `--templates --download`

### Functions Config Downloads

Module: `enum_functions`

What gets downloaded:
- Function environment variable config (developer-supplied key/value pairs).

Typical path:

```text
.../downloads/functions/<compartment>/<function_id>_config.json
```

Common flags:
- `--functions --download`

### Container Instances Config Downloads

Module: `enum_container_instances`

What gets downloaded:
- Container environment variables, command overrides, and arguments for each container in the instance.

Typical path:

```text
.../downloads/container-instances/<compartment>/<container_instance_id>/<container_id>_env.json
```

Common flags:
- `--instances --download`

### DevOps Pipeline Config Downloads

Module: `enum_devops`

What gets downloaded:
- Build pipeline stage parameters and pipeline-level parameter defaults.
- Deploy pipeline stage parameters and deployment-level parameter defaults.

Typical path:

```text
.../downloads/devops/<compartment>/build-pipelines/<pipeline_id>_params.json
.../downloads/devops/<compartment>/deploy-pipelines/<pipeline_id>_params.json
```

Common flags:
- `--build-pipelines --download`
- `--deploy-pipelines --download`

### Certificate Bundle Downloads

Module: `enum_certificates`

What gets downloaded:
- Certificate PEM bundles (certificate chain plus exportable private key material where the certificate association allows it).

Typical path:

```text
.../downloads/certificates/<compartment>/<certificate_id>_bundle.pem
```

Common flags:
- `--certificates --download`

### DataFlow Script Downloads

Module: `enum_dataflow`

What gets downloaded:
- Data Flow application driver scripts (Python/Spark) and any associated archive files registered with the application.

Typical path:

```text
.../downloads/dataflow/<compartment>/<application_id>/driver_script.<ext>
.../downloads/dataflow/<compartment>/<application_id>/archive.<ext>
```

Common flags:
- `--applications --download`

### Data Science Artifact Downloads

Module: `enum_datascience`

What gets downloaded:
- Model artifact bundles (serialized model files, metadata).
- Job artifact bundles (scripts, configs submitted with the job).

Typical paths:

```text
.../downloads/datascience/<compartment>/models/<model_id>/model_artifact.<ext>
.../downloads/datascience/<compartment>/jobs/<job_id>/job_artifact.<ext>
```

Common flags:
- `--models --download`
- `--jobs --download`

## enum_all Download Tokens

Common token mapping in `enum_all`:

| Token | Module Target | Artifact Focus |
| --- | --- | --- |
| `buckets`, `objects`, `blobs`, `object_storage` | `enum_objectstorage` | Object payloads from Object Storage |
| `api_content`, `api_specs`, `sdks` | `enum_apigateway` | API content/spec blobs and SDK files |
| `artifacts` | `enum_artifactregistry` | Generic artifact content |
| `vault_secrets` | `enum_vault` | Secret bundle plaintext values |
| `compute` | `enum_core_compute` | Instance metadata and instance-agent artifacts |
| `orm_templates` | `enum_resourcemanager` | Template tf config/logo files |
| `function_config` | `enum_functions` | Function env-var config (developer-supplied metadata) |
| `container_env` | `enum_container_instances` | Container env vars / command / arguments (metadata) |
| `devops_pipeline_config` | `enum_devops` | Build/deploy pipeline parameters (metadata) |
| `certificate_bundles` | `enum_certificates` | Certificate PEM bundles (chain + exportable private material) |
| `dataflow_scripts` | `enum_dataflow` | Data Flow Spark/PySpark driver scripts + archives |
| `datascience_artifacts` | `enum_datascience` | Data Science model + job artifact bundles |
| `devops_repos` | `enum_devops` | DevOps code repository git clone |
| `orm_variables` | `enum_resourcemanager` | Stack Terraform config (`tf_config.zip`) + variables |
| `orm_jobs` | `enum_resourcemanager` | Job Terraform config + state (`tf_state.json`) |
| `iot_models`, `iot_instances` | `enum_iot` | Digital-twin model spec / instance content |

Not wired into `enum_all` tokens (run the module directly for these):
- **BDS bootstrap script** — `modules run enum_bds --download` fetches the cluster
  bootstrap script content from its `bootstrap_script_url`.
- **Logging log content** — `modules run enum_logs --download` pulls log entries
  (stdout/stderr) via the Logging Search API, with `--hours`, `--log-type`,
  `--search`/`--cred-hunt`, and `--start-time`/`--end-time` filters.

**Umbrella categories.** `--download`/`--not-downloads` also accept the category keywords `metadata` and
`content` directly (composable with individual tokens, e.g. `--download metadata vault_secrets`):
- `metadata` (light): `compute`, `api_content`, `api_specs`, `orm_jobs`, `function_config`, `container_env`,
  `devops_pipeline_config`.
- `content` (heavy -- object/secret/artifact payloads): `buckets`, `objects`, `blobs`, `object_storage`,
  `vault_secrets`, `artifacts`, `sdks`, `orm_variables`, `orm_templates`, `iot_models`, `iot_instances`,
  `certificate_bundles`, `dataflow_scripts`, `datascience_artifacts`.

## Quick Command Recipes

Download everything in scope:

```bash
modules run enum_all --download --comp
```

Download only Object Storage + Vault + API content/spec:

```bash
modules run enum_all --download buckets,vault_secrets,api_content,api_specs --comp
```

Download all except Object Storage payloads:

```bash
modules run enum_all --download --not-downloads object_storage --comp
```

Use exclusion-only mode (all except selected token groups):

```bash
modules run enum_all --not-downloads object_storage,api_specs --comp
```

Run a focused module download:

```bash
modules run enum_vault --secrets --download
modules run enum_objectstorage --objects --download
modules run enum_apigateway --apis --sdks --download
```

Re-download from the DB (no live enumeration API calls):

```bash
# Re-download everything that was previously enumerated
modules run process_download_cached --download

# Re-download only Object Storage and Vault secrets
modules run process_download_cached --download buckets vault_secrets

# Re-download the "content" category but skip vault secrets
modules run process_download_cached --download content --not-downloads vault_secrets
```

> `process_download_cached` reads resource rows already in the workspace DB and runs download
> handlers against them — no `List*` API calls are made. Run `enum_all` (or a per-service module)
> first to populate the DB, then use this module to recover byte content without re-scanning.

## Troubleshooting

- No downloaded files:
  - Confirm the module/component supports `--download`.
  - Confirm list/enumeration data exists in-scope (compartment, region, filters).
- enum_all selective behavior confusion:
  - `--download` = full download mode.
  - `--download <tokens>` = selective mode.
  - `--not-downloads` alone = all minus exclusions.
  - `--download` + `--not-downloads` = selected tokens minus exclusions.
- Path confusion:
  - Check workspace root under `./ocinferno_output/<workspace>/downloads/...`.
  - Vault uses vault-centric pathing under `downloads/vault/...`.
