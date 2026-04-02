# Downloads to Disk

> Note: This page is a work in progress.
> It is being actively expanded and refined.

If you are new to OCInferno, read [Getting Started](Getting-Started), [CLI Module Reference](CLI-Module-Reference), and [Authentication Reference](Auth-Reference) first.

This page focuses on what is actually written to disk when using `--download`, where files are stored, and which modules/tokens produce each artifact type.

## Table of Contents

- [Download Behavior at a Glance](#download-behavior-at-a-glance)
- [Output Path Layout](#output-path-layout)
- [Downloaded Artifacts by Module](#downloaded-artifacts-by-module)
  - [Object Storage Downloads](#object-storage-downloads)
  - [Vault Secret Bundle Downloads](#vault-secret-bundle-downloads)
  - [Vault Deep Dive (Preserved Walkthrough)](#vault-deep-dive-preserved-walkthrough)
  - [API Gateway Downloads](#api-gateway-downloads)
  - [Artifact Registry Downloads](#artifact-registry-downloads)
  - [Core Compute Downloads](#core-compute-downloads)
  - [Resource Manager Template Downloads](#resource-manager-template-downloads)
- [enum_all Download Tokens](#enum_all-download-tokens)
- [Quick Command Recipes](#quick-command-recipes)
- [Troubleshooting](#troubleshooting)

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

#### Vault Deep Dive

OCI uses Vault service resources (vaults and keys) plus secret management resources (secrets/versions/bundles). For download workflows, the key artifact is secret bundle content because that contains the retrievable secret value.

##### Secret Creation Workflow (UI)

- A user creates a `Vault` in the target compartment.
![Vault Secret 1](_images/vault-secret-01.png)

- A user creates an encryption key inside a vault.
![Vault Secret 2](_images/vault-secret-02.png)
![Vault Secret 3](_images/vault-secret-03.png)
![Vault Secret 4](_images/vault-secret-04.png)

- A user creates secrets through Secret Management.
![Vault Secret 5](_images/vault-secret-05.png)
![Vault Secret 6](_images/vault-secret-06.png)
![Vault Secret 7](_images/vault-secret-07.png)

- A user creates additional secret versions over time.
![Vault Secret 8](_images/vault-secret-08.png)
![Vault Secret 9](_images/vault-secret-09.png)
![Vault Secret 10](_images/vault-secret-10.png)

##### Secret Bundle Model

- Secret values are retrieved from secret bundle APIs.
- Bundle versions align 1:1 with secret versions.
- If a secret has multiple versions, each version can have a corresponding downloadable bundle value.

##### Required Permissions

In practice, read-level secret-bundle access is typically sufficient for value retrieval.

Example statements:

```text
Allow group SecretAdmins to manage secret-bundles in compartment AppCompartment
Allow group SecretAdmins to {SECRET_BUNDLE_READ} in compartment AppCompartment
```

##### Module Runs

```bash
# Enumerate vault/secrets metadata
modules run enum_vault --save

# Download secret bundle values
modules run enum_vault --secrets --download --save
```

Download layout:

```text
<output_root>/<workspace>/downloads/vault/<vault_id>/secrets/<secret_bundle_id>_values.txt
```

##### Example Output Pattern

```text
[*] Dumped 3 secret values to disk (see File_path column for exact files).
Resource Type: Secret Bundle Values
Columns: Secret_id | Secret_name | Version_number | File_path | Mode | Vault_id
```

##### Manual OCI Validation (Optional)

```bash
# List vaults
oci kms management vault list --compartment-id <tenancy_ocid> --all

# List secrets in a vault
oci vault secret list --compartment-id <scope_ocid> --vault-id <vault_ocid> --all

# List secret versions
oci vault secret-version list --secret-id <secret_ocid> --all

# Retrieve latest bundle content
oci secrets secret-bundle get --secret-id <secret_ocid>

# Retrieve specific version
oci secrets secret-bundle get --secret-id <secret_ocid> --version-number 1
```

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

Current implementation note:
- Some routed tokens are present for selector parity (`orm_variables`, `orm_jobs`, `iot_models`, `iot_instances`), but do not currently emit file artifacts in their module implementations.

## Quick Command Recipes

Download everything in scope:

```bash
modules run enum_all --download --comp --save
```

Download only Object Storage + Vault + API content/spec:

```bash
modules run enum_all --download buckets,vault_secrets,api_content,api_specs --comp --save
```

Download all except Object Storage payloads:

```bash
modules run enum_all --download --not-downloads object_storage --comp --save
```

Use exclusion-only mode (all except selected token groups):

```bash
modules run enum_all --not-downloads object_storage,api_specs --comp --save
```

Run a focused module download:

```bash
modules run enum_vault --secrets --download --save
modules run enum_objectstorage --objects --download --save
modules run enum_apigateway --apis --sdks --download --save
```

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
