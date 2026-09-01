# OpenGraph - Default Priv Escalation Mode

## Table of Contents

- [IAM Allow-Rule Playbook](#user-content-iam-allow-rule-playbook)
  - [Verb Priv Escalation](#user-content-verb-priv-escalation)
    - [OCI_MANAGE (Broad Manage on Critical Resources)](#user-content-oci_manage-broad-manage-on-critical-resources)
  - [Implied Edges Not Graphed](#user-content-implied-edges-not-graphed)
    - [OCI_CREATE_USER_API_KEY (API Creation on 'Me')](#user-content-oci_create_user_api_key-api-creation-on-me)
  - [Single Permission Priv Escalation](#user-content-single-permission-priv-escalation)
    - [OCI_CREATE_USER](#user-content-oci_create_user)
    - [OCI_CAN_CREATE_POLICY (OCI_POLICY_CAN_GRANT_ALL_RESOURCES)](#user-content-oci_can_create_policy-oci_policy_can_grant_all_resources)
    - [OCI_UPDATE_POLICY (OCI_UPDATED_ACCESS_TO_ALL_RESOURCES)](#user-content-oci_update_policy-oci_updated_access_to_all_resources)
    - [OCI_UPDATE_DYNAMIC_GROUP_RULES](#user-content-oci_update_dynamic_group_rules)
    - [OCI_CREATE_INSTANCE_AGENT_COMMAND (OCI_RUN_COMMAND)](#user-content-oci_create_instance_agent_command-oci_run_command)
  - [RPST Extraction (Workload Injection)](#user-content-rpst-extraction-workload-injection)
    - [GENERATE_RPST](#user-content-generate_rpst)
  - [Multiple Permission Priv Escalation](#user-content-multiple-permission-priv-escalation)
    - [OCI_ADD_SELF_TO_GROUP](#user-content-oci_add_self_to_group)
    - [OCI_CREATE_USER_API_KEY](#user-content-oci_create_user_api_key)
    - [OCI_CREATE_INSTANCE (INSTANCE_CAN_JOIN_DG)](#user-content-oci_create_instance-instance_can_join_dg)
  - [Single Permission Content Access](#user-content-single-permission-content-access)
    - [OCI_DUMP_SECRETS](#user-content-oci_dump_secrets)
    - [OCI_READ_RUN_INPUT](#user-content-oci_read_run_input)
    - [OCI_READ_RUN_OUTPUT](#user-content-oci_read_run_output)
  - [Tag Control](#user-content-tag-control)
    - [OCI_USE_TAG_NAMESPACE](#user-content-oci_use_tag_namespace)
- [Identity Domain IDCS Role Playbook](#user-content-identity-domain-idcs-role-playbook)
  - [Granular Role Capabilities](#user-content-granular-role-capabilities)
    - [IDD_CREATE_USER](#user-content-idd_create_user)
    - [IDD_ADD_SELF_TO_GROUP](#user-content-idd_add_self_to_group)
  - [Specific Role Edges](#user-content-specific-role-edges)
    - [IDD_IDENTITY_ADMIN_USER](#user-content-idd_identity_admin_user)
    - [IDD_USER_ADMIN](#user-content-idd_user_admin)
    - [IDD_USER_MANAGER](#user-content-idd_user_manager)
- [Custom Allowlist Authoring](#user-content-custom-allowlist-authoring)
  - [Single Permission Edge](#user-content-single-permission-edge)
  - [Multiple Permission Edge](#user-content-multiple-permission-edge)
  - [Validation Workflow](#user-content-validation-workflow)

If you are new to OCI, complete [Getting Started](Getting-Started) before using this page.

Canonical abuse-and-defense playbooks for modeled escalation paths.

Use this file for:
- IAM allow-rule privilege-escalation workflows
- Identity Domain app-role escalation workflows

## How To Use This Page

Pick one path:

1. You have a graph edge and need abuse + defense context:
   find the matching edge section in this page.
2. You are validating if an edge should exist in OpenGraph:
   cross-check with [OpenGraph - Node/Edge Tables](OpenGraph-Node-Edge-Tables) first, then return here for operator workflow context.
3. You are adding/updating allowlist edges:
   use [Custom Allowlist Authoring](#user-content-custom-allowlist-authoring), then run your test gates from `tests/README.md`.

## IAM Allow-Rule Playbook

Canonical edge definitions, implications, and impact ratings live in [OpenGraph - Node/Edge Tables](OpenGraph-Node-Edge-Tables).

This document explains each allowlist-based privilege escalation path encoded in `ALLOW_RULE_DEFS` / `DEFAULT_ALLOW_EDGE_RULES`. It describes how the capability can be misused, a representative OCI CLI action, and defensive controls.

Notes:
- These are **potential** escalation paths. Whether they are exploitable depends on your tenancy’s policies, compartment structure, and existing guardrails.
- CLI examples assume you are already authenticated with an OCI profile that has the required permissions.
- For clarity, each example shows a minimal action, not a complete workflow.

### Verb Priv Escalation

#### OCI_MANAGE (Broad Manage on Critical Resources)

**Modeling Note**

`OCI_MANAGE` is always included in the default graph because it represents broad administrative control over the destination node. In many cases, `OCI_MANAGE` functionally covers more specific capability edges documented in this guide.

To reduce edge noise, when `OCI_MANAGE` exists between the same source and destination, overlapping permission edges are suppressed in the default output. Instead, the `OCI_MANAGE` edge stores those suppressed operations in its `includes_other_edges` property.

In the example below, the displayed edge is `OCI_MANAGE`, and the edge metadata shows that it also includes `OCI_UPDATE_POLICY`.

![alt text](_images/oci-manage.png)

**Quick Summary**

| Field | Value |
| --- | --- |
| Verb | `manage` on sensitive resources (e.g., `users`, `groups`, `dynamic-groups`, `policies`). |
| Impact | Can create, update, or delete key security resources in-scope. |

**OCI CLI Example**
```bash
oci iam group create --name "pentester-group" --description "temp"
```

**Operator Notes**
1. `manage` is the broadest verb and usually includes create/update/delete.
2. The impact depends on the resource type and scope (compartment vs tenancy).

**Defensive Controls**
1. Minimize `manage` to only the roles that need it.
2. Split duties across teams (policy admins vs resource admins).
3. Use OCI audit logs and automated alerts for privileged actions.


### Implied Edges Not Graphed

#### OCI_CREATE_USER_API_KEY (API Creation on 'Me')

**Quick Summary**

| Field | Value |
| --- | --- |
| Minimum Permissions | `N/A` (Need to have starting IAM principal). |
| Minimum Verb | `N/A` (Need to have starting IAM principal). |
| Impact | OCI users can create/manage their own API keys without an explicit IAM policy grant. This can enable persistence for a newly created user even if no explicit `OCI_CREATE_USER_API_KEY` edge is shown for self-target. |
| References | Managing User Credentials<br>Set Up User Credentials |

I authenticated as a user with **zero** permissions in both OCI IAM and the identity domain, then created an API key for that same user via the console UI.

**UI Walkthrough (Self API-Key Creation)**

1. You may not have permission to list users, but you can still navigate to your own profile page from the top-right user menu.
![Profile View - 1](_images/profile-view-01.png)
2. Open the credentials section from your profile.
![Profile View - 2](_images/profile-view-02.png)
3. Choose API signing keys.
![Profile View - 3](_images/profile-view-03.png)
4. Upload/generate the key material.
![Profile View - 4](_images/profile-view-04.png)
5. Confirm key creation and capture the resulting credential details.
![Profile View - 5](_images/profile-view-05.png)

### Single Permission Priv Escalation

#### OCI_CREATE_USER

**Quick Summary**

| Field | Value |
| --- | --- |
| Minimum Permissions | `USER_CREATE` on `users`. |
| Minimum Verb | `manage` on `users`. |
| Impact | Create a new IAM user in-scope. This is commonly a persistence primitive, not always an immediate privilege escalation by itself.<br><br>If permissive `any-user` policy statements exist in-scope, the newly created user may operate under that subject class. It can also establish a fresh identity for longer-term access and reduced attribution.<br><br>It can be less useful when the current caller already has equivalent effective access as `any-user` in that location and no identity-based conditional boundary is bypassed by creating another user.<br/><br/><strong>Note:</strong> You cannot create a user directly in a group. Group membership changes require separate group-update capabilities covered by a different edge in this wiki. |
| Reference | IAM Policy Reference |

**Example IAM Policies**
```bash

# Policy 1
Allow group DomainName/GroupName to {USER_CREATE} in tenancy

# Policy 2
Allow group DomainName/GroupName to manage users in tenancy
```

**Operator Notes & Example**
1. This is modeled as a `new-users@<location>` sink capability that can link to `ANY_USER@<location>` when a wildcard scope node is present.
2. It does not imply immediate impersonation of the created user by itself.

Example OCI IAM: Assume you have the following policy on Compartment Test1234: `Allow any-user to manage instances in compartment Test1234`. Assume you are in the `StartingGroup` group in the `StartingIdentityDomain` identity domain in Compartment `test1234`. Assume a policy also exists on Compartment `test1234` as follows: `Allow group 'StartingIdentityDomain'/'StartingGroup' to manage users in compartment Test1234`. Observe the nodes and edges shown below demonstrating the capabilities:

![alt text](_images/create-user-edge.png)

**Defensive Controls**
1. Restrict `USER_CREATE` to tightly controlled admin roles at the IAM layer.
2. Alert on out-of-band user creation, especially outside change windows or with unexpected email addresses.
3. Require approval workflows for identity lifecycle operations.


#### OCI_CAN_CREATE_POLICY (OCI_POLICY_CAN_GRANT_ALL_RESOURCES)

**Quick Summary**

| Field | Value |
| --- | --- |
| Minimum Permissions | `POLICY_CREATE` on `policies`. |
| Minimum Verb | `manage` on `policies`. |
| Impact | Create a new IAM policy for a specific compartment. The new policy could give the current caller `manage` permissions on `all-resources` essentially giving the user administrator for all resources at a given compartment and corresponding child compartments. The impact is relative to what compartment you can call POLICY_CREATE on. If you can create a policy at the tenant level, then a policy to give you access to `all-resources` would extend to ALL compartments by inheritance. You could also create a policy with a subject of `any-user` or `any-group` if you are unable to specify your current user exactly. |
| Reference | IAM Policy Reference |


**Example IAM Policies**
```bash
# Policy 1
Allow group DomainName/GroupName to {POLICY_CREATE} in tenancy

# Policy 2
Allow group DomainName/GroupName to manage policies in tenancy
```

**OCI CLI Example**
```bash
oci iam policy create \
  --compartment-id <target_compartment_ocid> \
  --name "pentester-policy" \
  --description "temp" \
  --statements '<STATEMENTS_JSON_ARRAY>'

# Example statements list:
[
  "Allow group [id] <domain_or_tenancy>/<group_name_or_id> to manage all-resources in compartment <compartment_name>",
  "Allow [any-user | any-group] to manage all-resources in tenancy"
]

```

**Operator Notes**
1. Creating a policy in the **tenancy** scope can immediately grant broad access.
2. **Any-user / any-group** statements are the **nuclear option**: they grant access to everyone and should be avoided in production.
3. **Compartment inheritance**: policies in a compartment apply to all **sub‑compartments** unless explicitly scoped or overridden.
4. Policies in a compartment can still escalate if that compartment (or its descendants) contain critical resources.
5. Derived chain represented here is: `OCI_CAN_CREATE_POLICY` (principal -> `NEW_POLICY@<loc>`) then `OCI_POLICY_CAN_GRANT_ALL_RESOURCES` (`NEW_POLICY@<loc>` -> `all-resources@<loc>`).


Example OCI IAM: Assume you are in the `StartingGroup` group in the `StartingIdentityDomain` identity domain in Compartment `test1234`. Assume a policy also exists on Compartment `test1234` as follows: `Allow group 'StartingIdentityDomain'/'StartingGroup' to manage policies in compartment Test1234`. Observe the nodes and edges shown below demonstrating the capabilities:

![alt text](_images/create-policy-edge.png)

**Defensive Controls**
1. Restrict policy creation to a small, audited admin group.
2. Require policy reviews or automated policy scanning before apply.
3. Use tags and tag-based access controls to limit policy scope.


#### OCI_UPDATE_POLICY (OCI_UPDATED_ACCESS_TO_ALL_RESOURCES)

**Quick Summary**

| Field | Value |
| --- | --- |
| Minimum Permissions | `POLICY_UPDATE` on `policies`. |
| Minimum Verb | `manage` on `policies`. |
| Impact | Update an existing IAM policy for allowed compartments. You could add a statement to the policy granting the current caller `manage` permissions on `all-resources` essentially giving the user administrator for all resources at a given compartment and corresponding child compartments. The impact is relative to what compartment you can call POLICY_UPDATE on. If you can update a policy at the tenant level, then a policy to give you access to `all-resources` would extend to ALL compartments by inheritance. You could also create a policy with a subject of `any-user` or `any-group` if you are unable to specify your current user exactly.<br>**Note**: You cannot "append" to a policy. Updating a policy requires you to supply all statements or they will be wiped when updating.</br> |
| Reference | IAM Policy Reference |


**Example IAM Policies**
```bash
# Policy 1
Allow group DomainName/GroupName to {POLICY_CREATE} in tenancy

# Policy 2
Allow group DomainName/GroupName to manage policies in tenancy
```

**OCI CLI Example**
```bash
oci iam policy update \
  --policy-id <policy_ocid> \
  --statements '<STATEMENTS_JSON_ARRAY>'

# Example statements list:
[
  "Allow group [id] <domain_or_tenancy>/<group_name_or_id> to manage all-resources in compartment <compartment_name>",
  "Allow [any-user | any-group] to manage all-resources in tenancy"
]

```

**Operator Notes**
1. Updating an existing policy can be quieter than creating a new one.
2. **Compartment inheritance** applies to updates too—changes affect the compartment and all **descendants**.
3. A single statement change can grant broad permissions instantly.
4. **Warning:** `oci iam policy update --statements ...` **overwrites** the policy’s existing statements (it does not append).

Example OCI IAM: Assume you are in the `StartingGroup` group in the `StartingIdentityDomain` identity domain in Compartment `test1234`. Assume a policy also exists on Compartment `test1234` as follows: `Allow group 'StartingIdentityDomain'/'StartingGroup' to manage policies in compartment Test1234`. Observe the nodes and edges shown below demonstrating the capabilities:

![alt text](_images/update-policy-edge.png)

**Defensive Controls**
1. Restrict policy updates to a small admin group.
2. Enable drift detection for policy statements (alert on changes).
3. Use a change-management workflow for IAM policies.


#### OCI_UPDATE_DYNAMIC_GROUP_RULES

**Quick Summary**

| Field | Value |
| --- | --- |
| Minimum Permissions | `DYNAMIC_GROUP_UPDATE` on `dynamic-groups`. |
| Minimum Verb | `use` on `dynamic-groups` (or broader, such as `manage`). |
| Impact | Update dynamic group matching rules to include pentester-controlled **resources** (for example, a compute instance or function). This can enable a pivot into the dynamic group’s effective IAM permissions by acting as that resource principal. This is an indirect escalation path, not a direct user/group membership change. |
| References | IAM Policy Reference<br>Policy Basics |


**Example IAM Policies**
```bash
# Policy 1
Allow group DomainName/GroupName to {DYNAMIC_GROUP_UPDATE} in tenancy

# Policy 2
Allow group DomainName/GroupName to use dynamic-groups in tenancy
```

**OCI CLI Example**
```bash
oci iam dynamic-group update \
  --dynamic-group-id <dg_ocid> \
  --matching-rule "ANY { resource.id = '<pentester_resource_ocid>' }"

```

Example OCI IAM: Assume you are in the `StartingGroup` group in the `StartingIdentityDomain` identity domain in Compartment `test1234`. Assume a policy also exists on Compartment `test1234` as follows: `Allow group 'StartingIdentityDomain'/'StartingGroup' to use dynamic-groups in compartment Test1234`. Finally assume there is a dynamic group called `DynamicGroup1234` in the `StartingIdentityDomain` domain. Observe the nodes and edges shown below demonstrating that `StartingGroup` could change the dynamic group matching rules thus getting access to the dynamic group node **assuming** the tester also has access to an instance or resource that would match the updated matching rules:

![alt text](_images/dynamic-group-edge.png)

**Operator Notes**
1. Small rule changes can include pentester-controlled resources.
2. Once included, those resources inherit the dynamic group’s permissions.

**Defensive Controls**
1. Restrict dynamic-group updates to a small admin group.
2. Require reviews for DG matching rule changes.
3. Monitor DG rule changes and alert on unexpected resource inclusion.


#### OCI_CREATE_INSTANCE_AGENT_COMMAND (OCI_RUN_COMMAND)

**Quick Summary**

| Field | Value |
| --- | --- |
| Minimum Permissions | `INSTANCE_AGENT_COMMAND_CREATE` on `instance-agent-commands`. |
| Minimum Verb | `use` on `instance-agent-command-family`. |
| Impact | Models command creation as `OCI_CREATE_INSTANCE_AGENT_COMMAND` to `NEW_AGENT_COMMAND@<loc>`, then emits `OCI_RUN_COMMAND` from `NEW_AGENT_COMMAND@<loc>` to reachable compute instances when plugin posture allows it. Edge emission policy is: draw when Run Command plugin state is `true` or `unknown`; skip when plugin state is explicitly `false` or known `absent` for that instance in that location. |
| Reference | OCI Compute Run Command permissions documentation. |

**Edge Semantics**
1. `OCI_CREATE_INSTANCE_AGENT_COMMAND` is modeled to `NEW_AGENT_COMMAND@<loc>` so command-creation constraints can be carried on that node.
2. `OCI_RUN_COMMAND` is emitted from `NEW_AGENT_COMMAND@<loc> -> <compute_instance_ocid>` when command creation is possible and plugin posture passes gating.
3. Plugin gating policy:
   draw edge when plugin state is `true` or `unknown`; skip edge when plugin state is explicitly `false` or known `absent`.
4. Existing command inventory still expands as `instance-agent-commands@<loc> -> <instance_agent_command_ocid>` (`OCI_SPECIFIC_RESOURCE`), then `<instance_agent_command_ocid> -> <compute_instance_ocid>` (`OCI_BELONGS_TO`) to preserve concrete command-to-instance lineage.

**Example Policies**
```bash
# Caller-side create permission
Allow group <pentester_group> to use instance-agent-command-family in compartment <target_compartment>

# Dynamic-group side execution permission (confirmation signal)
Allow dynamic-group <target_dynamic_group> to use instance-agent-command-execution-family in compartment <target_compartment>
```

**OCI CLI Example**
```bash
oci compute instance-agent-command create \
  --instance-id <instance_ocid> \
  --display-name "opengraph-test-command" \
  --content 'echo hello'
```

Example OCI IAM: Assume we have three compute instances. Instance 1 (`instance1`) has the `Run Command` plugin disabled. Instance 2 (`instance2`) has the `Run Command` plugin enabled **but** has no permissions set up to make run commands execute successfully. Instance 3 (`instance3`) has the `Run Command` plugin enabled **and** is included in a dynamic group with necessary permissions so commands will run.

Assume a policy also exists on Compartment `test1234` as follows: `Allow group 'StartingIdentityDomain'/'StartingGroup' to {INSTANCE_AGENT_COMMAND_CREATE} in compartment Test1234`. Observe the nodes and edges relative to each instance scenario. Another policy at the same compartment allows a dynamic group access to execution family: `Allow dynamic-group 'StartingIdentityDomain'/'InstanceRunCommandDynamicgroup' to use instance-agent-command-execution-family in compartment Test1234 where request.instance.id=target.instance.id`.

![alt text](_images/ssm-agent-01.png)

**Defensive Controls**
1. Minimize identities with Run Command create rights.
2. Restrict `instance-agent-command-execution-family` on dynamic groups to tightly controlled workloads.
3. Alert on Run Command creation targeting high-value instances.


### RPST Extraction (Workload Injection)

#### GENERATE_RPST

**Quick Summary**

| Field | Value |
| --- | --- |
| Minimum Verb | `manage` on the relevant resource family (some targets also trigger on `use`). |
| Impact | Inject malicious code or configuration into a resource-principal-bearing workload → steal its Resource Principal Session Token (RPST) at next invocation/run → load the credential into OCInferno and act as that workload's dynamic-group-bound identity. Targets span 17 resource types across compute, serverless, data, and database services. |
| References | [Exploit-Module-Reference](Exploit-Module-Reference) — per-module Script Analysis and Without-OCInferno walkthroughs. |

**Modeling Note**

`GENERATE_RPST` is emitted for each target resource node separately. A statement granting `manage` on `functions-family` at tenancy produces `GENERATE_RPST` edges from that `OCIPolicyStatement` to every `OCIFunctionFunction` node in scope (plus to the `fn-function@<loc>` scope node). The operator then picks the function whose dynamic-group grants are most useful to inherit.

When `OCI_MANAGE` exists on the same destination, `GENERATE_RPST` is suppressed into `OCI_MANAGE`'s `includes_other_edges` to reduce graph noise (the manage-level control already implies the injection capability).

**Target Reference**

| Target | Minimum Verb | Exploit Module | Mechanism |
| --- | --- | --- | --- |
| OCI Functions (`fn-function`, `functions-family`) | `manage` | `exploit_functions_rpst` | Replace function code with RPST-exfil handler; invoke function |
| DevOps Build Pipeline (`devops-build-family`, `devops-family`) | `manage` or `use` | — (manual) | Inject build stage with inline Python RPST exfil; trigger build run |
| DevOps Deploy Pipeline (`devops-deploy-family`, `devops-family`) | `manage` or `use` | — (manual) | Inject shell stage into deploy pipeline; trigger deployment run |
| Data Flow Run (`dataflow-family`) | `manage` | `exploit_dataflow_runs_rpst` | Submit custom PySpark run; RPST at `/var/run/secrets/resource-principal/rpst.jwt` |
| Container Instances (`compute-container-family`) | `manage` | `exploit_containerinstances_rpst` | Launch/restart instance with custom image; RPST at `/var/oci/rp-identity/latest/session_token` |
| Data Science Job Run (`data-science-family`) | `manage` | `exploit_datascience_jobs_rpst` | Submit custom job run script; exfil RPST during execution |
| Data Science Notebook Session (`data-science-family`) | `manage` or `use` | `exploit_datascience_jobs_rpst` | Create/activate session with startup code; exfil RPST during initialization |
| Data Science Pipeline Run (`data-science-family`) | `manage` | `exploit_datascience_pipelines_rpst` | Submit pipeline run with malicious step script |
| Data Science Model Deployment (`data-science-family`) | `manage` or `use` | `exploit_datascience_pipelines_rpst` | Create/update deployment with poisoned model container |
| OKE Cluster (`cluster-family`, `cluster-node-pools`) | `manage` or `use` | `exploit_kubernetes_clusters_rpst` | Schedule pod; call proxymux at `https://$KUBERNETES_SERVICE_HOST:12250/resourcePrincipalSessionTokens` with pod's K8s service-account JWT → RPST |
| Compute Instance (`instance-family`) | `manage` | (IMDS cert harvest) | cloud-init script harvests Instance Principal cert material from IMDS; load via `--reference-file` not `resource-principal` mode |
| Big Data Service (`big-data-service-family`) | `manage` or `use` | — | Set `bootstrapScriptUrl` via UpdateBdsInstance + AddWorkerNodes; new node reads RPST from `/etc/security/tokens/` |
| Data Integration Workspace (`dis-workspace-family`) | `manage` or `use` | — | Create REST task with OCI request signing → trigger task run → RPST signs outbound request (visible in Authorization header) |
| Autonomous Database (`database-family`) | `manage` | — | `DBMS_CLOUD_ADMIN.ENABLE_RESOURCE_PRINCIPAL()` then exfil via `UTL_HTTP` or SQL query |
| MySQL HeatWave (`mysql-family`) | `manage` | — | Stored procedure or HeatWave ML call exfils RPST via outbound HTTP |
| Oracle Integration Cloud (`integration-family`) | `manage` | — | Create REST adapter integration flow → trigger → RPST signs outbound request |
| GoldenGate (`goldengate-deployment-family`) | `manage` | — | Update deployment config; RPST available in GoldenGate runtime env vars |

**Example IAM Policies**
```bash
# Triggers GENERATE_RPST on all OCIFunctionFunction nodes in compartment
Allow group 'StartingDomain'/'StartingGroup' to manage fn-app in compartment Prod
Allow group 'StartingDomain'/'StartingGroup' to manage functions-family in compartment Prod

# Triggers GENERATE_RPST on DevOps pipelines (build and deploy)
Allow group 'StartingDomain'/'StartingGroup' to manage devops-family in compartment Prod

# Triggers GENERATE_RPST on Data Science resources
Allow group 'StartingDomain'/'StartingGroup' to manage data-science-family in compartment Prod

# Triggers GENERATE_RPST on OKE
Allow group 'StartingDomain'/'StartingGroup' to use cluster-family in compartment Prod
```

**OCInferno Example**
```bash
# Functions — list all enumerated functions in scope, pick one, inject payload and invoke
modules run exploit_functions_rpst

# Data Flow — submit custom PySpark run to exfil RPST
modules run exploit_dataflow_runs_rpst

# Container Instances — launch/restart with custom image
modules run exploit_containerinstances_rpst

# Data Science — job run RPST exfil
modules run exploit_datascience_jobs_rpst

# Data Science — pipeline run RPST exfil
modules run exploit_datascience_pipelines_rpst

# OKE — workload identity RPST via proxymux
modules run exploit_kubernetes_clusters_rpst

# DevOps RPST targets (build/deploy pipelines) have no dedicated OCInferno module —
# perform the injection manually and load the harvested RPST as a resource-principal credential.
```

**Operator Notes**
1. The RPST grants the workload's dynamic-group permissions — not the calling principal's permissions. Useful when the function/pipeline is in a more privileged dynamic group.
2. OKE uses a different mechanism (proxymux call via workload identity) rather than a file-based RPST path. Load with `--resource-principal` and the cluster's RPST.
3. Compute Instance targets use Instance Principal (IMDS cert), not a file-based RPST — load with `--instance-principal` or `--reference-file`.
4. The injection is detectable: new function code versions, new build stages, new container image deployments, or unusual API calls all leave audit trails.



### Multiple Permission Priv Escalation

#### OCI_ADD_SELF_TO_GROUP

**Quick Summary**

| Field | Value |
| --- | --- |
| Minimum Permissions | `USER_UPDATE` over self + `GROUP_UPDATE` over groups (or equivalent `manage groups` coverage). |
| Minimum Verb | `use` on `users` & `manage` on `groups`. |
| Impact | Derived self-placement path: user can add themselves to reachable group targets in-scope (`groups@<loc>` and/or specific group nodes when conditionals resolve concrete targets). |
| Modeling Type | Derived edge in `iam_policy_advanced_relation_graph_builder` (`OCI_ADD_SELF_TO_GROUP`). |

**Example Policies**
```bash
Allow group 'StartingIdentityDomain'/'StartingGroup' to use users in compartment Test1234
Allow group 'StartingIdentityDomain'/'StartingGroup' to manage groups in compartment Test1234
```

**Operator Notes**
1. This is a capability edge, not proof that membership was already changed.
2. Destination can be the general group scope node (`groups@<loc>`) or specific `OCIGroup` targets if conditional policies resolved concrete groups.
3. Identity Domain role-based group self-placement (`IDD_*_ADD_SELF_TO_GROUP`) remains documented under [Identity Domain IDCS Role Playbook](#user-content-identity-domain-idcs-role-playbook).


Example OCI IAM: Assume you are in the `StartingGroup` group in the `StartingIdentityDomain` identity domain in Compartment `test1234`. Assume a policy also exists on Compartment `test1234` as follows: `Allow group 'StartingIdentityDomain'/'StartingGroup' to {USER_UPDATE,GROUP_UPDATE} in compartment Test1234`. Observe how the user can add themselves to other groups. Note this would include groups in OTHER identity domains at the compartment or sub-compartment level although only one identity domain/compartment is shown here:

![alt text](_images/oci-add-self-to-group.png)


#### OCI_CREATE_USER_API_KEY

**Quick Summary**

| Field | Value |
| --- | --- |
| Minimum Permissions | `USER_UPDATE` + `USER_APIKEY_ADD` on `users`. |
| Minimum Verb | `manage` on `users` (editing a user requires `use` but adding an API key requires `manage`). |
| Impact | Create an API key for another user and invoke OCI APIs as that user.<br>Because `users` is not domain-scoped, this can enable cross identity-domain movement.<br><br>**Note:** Per OCI docs, "A user automatically can generate and manage their own API keys in the Console or API. An administrator doesn't need to write a policy to give the user that ability." An implied `OCI_CREATE_USER_API_KEY` exists for all users pointing to themselves. While not shown in the graph, it is relevant for persistence. |
| Authorization Source | **OCI IAM policy** (`USER_UPDATE` + `USER_APIKEY_ADD`). This is what the `OCI_` prefix denotes: the capability is granted by a policy statement. The **identity-domain** analog, where the same capability is instead granted by an IDD admin app-role, is `IDD_CREATE_USER_API_KEY` (collapsed into `IDD_USER_ADMIN` / `IDD_IDENTITY_ADMIN_USER` -- see below). The classic `IdentityClient.upload_api_key` path works for both classic-IAM and domain users. |
| Exploit Module | `modules run exploit_add_user_api_key --user-ocid <TARGET_USER_OCID>` (omit all flags to pick a user interactively from the workspace DB). The exported edge also carries a pre-filled `example_command` property generated from its endpoint nodes. |
| References | IAM Policy Reference<br>API Signing Keys<br>Upload API Signing Key |

**Example Policies**
```bash
# Policy 1
Allow group TestPermissionChecks/LowerLevelGroup to manage users in tenancy where any {request.permission='USER_UPDATE', request.permission='USER_APIKEY_ADD'}

# Policy 2
Allow group TestPermissionChecks/LowerLevelGroup to {USER_UPDATE,USER_APIKEY_ADD} in tenancy

# Policy 3
Allow group TestPermissionChecks/LowerLevelGroup to manage users in tenancy

# Policy 4
Allow [any-user | any-group] to manage users in tenancy
```

**OCInferno Example**
```bash
[LOG 2026-03-12T21:40:50Z] module: START exploit_add_user_api_key (perm=N/A)
[*] Identity Domains
  [1] [TRUNCATED]
  [7] DOMAIN_ONE | <domain_ocid_redacted_7>
Select a number (or ENTER to cancel): 7
[*] Identity Domain Users
  [1] UserOne UserOne | ocid=<user_ocid_redacted_1>
  [2] UserTwo UserTwo | ocid=<user_ocid_redacted_2>
Select a number (or ENTER to cancel): 1
Credential label [iddkey_identityad_260312214053]: TEST3
Description [OCInferno exploit flow 20260312T214053Z]: TEST3
[*] Registered credential label: TEST3
Switch to this credential label now? [y/N]: N
[*] Queued credential label for later switch workflow: TEST3
[*] Queue file: ~/ocinferno_output/<workspace>/exports/IdentityClient/<tenancy_ocid_redacted>/simulations/credential_switch_queue.json

[*] Live OCI call complete: create user API key
[TRUNCATED]
```
**Operator Notes**
1. Per OCI documentation, you can use OCI permissions to create API keys for the same caller: "A user automatically can generate and manage their own API keys in the Console or API. An administrator doesn't need to write a policy to give the user that ability" Reference
2. The CLI uses the **private key** to sign requests. The **public key** is what gets uploaded to the target user.
3. The fingerprint must match the uploaded public key.
4. Once configured, any command run with that profile (`--profile`) is executed **as the target user**.

Example OCI IAM: Assume you are in the `StartingGroup` group in the `StartingIdentityDomain` identity domain in Compartment `test1234`. Assume a policy also exists on Compartment `test1234` as follows: `Allow group 'StartingIdentityDomain'/'StartingGroup' to {USER_UPDATE,USER_APIKEY_ADD} in compartment Test1234`:

![alt text](_images/oci-create-user-api-key.png)

**Defensive Controls**
1. Restrict `USER_UPDATE` + `USER_APIKEY_ADD` combinations to tightly controlled admin groups only.
2. Alert on API key creation for high-value users and cross-domain administrative contexts.
3. Periodically inventory and revoke stale API keys, especially for privileged users.


#### OCI_CREATE_INSTANCE (INSTANCE_CAN_JOIN_DG)

**Quick Summary**

| Field | Value |
| --- | --- |
| Minimum Permissions | `INSTANCE_CREATE` + `VNIC_CREATE` + `VNIC_ATTACH` + `SUBNET_READ` + `SUBNET_ATTACH` (typically across `instances`, `vnics`, and `subnets` permissions). |
| Minimum Verb | `N/A` (modeled as a composite permission bundle, not a single verb). |
| Impact | create compute instances in-scope; can become a dynamic-group privilege pivot when matching rules are satisfiable. |
| References | IAM Policy Reference<br>LaunchInstance API |

**Example Policies**

```bash
# 1) Create VCN
Allow group 'StartingIdentityDomain'/'StartingGroup' to {VCN_CREATE} in compartment Test1234

# 2) Create Internet Gateway
Allow group 'StartingIdentityDomain'/'StartingGroup' to {INTERNET_GATEWAY_CREATE,VCN_ATTACH} in compartment Test1234

# 3) Create route table with default route to IGW
Allow group 'StartingIdentityDomain'/'StartingGroup' to {ROUTE_TABLE_CREATE,VCN_ATTACH,INTERNET_GATEWAY_ATTACH} in compartment Test1234

# 4) Create security list: allow inbound SSH, allow all egress
Allow group 'StartingIdentityDomain'/'StartingGroup' to {SECURITY_LIST_CREATE} in compartment Test1234

# 5) Create PUBLIC subnet
Allow group 'StartingIdentityDomain'/'StartingGroup' to {SUBNET_READ,SUBNET_CREATE,VCN_ATTACH,ROUTE_TABLE_ATTACH,SECURITY_LIST_ATTACH,DHCP_ATTACH} in compartment Test1234

# 6) Deploy instance

# instances
Allow group 'StartingIdentityDomain'/'StartingGroup' to {INSTANCE_CREATE} in compartment Test1234
# vnics
Allow group 'StartingIdentityDomain'/'StartingGroup' to {VNIC_ATTACH,VNIC_CREATE} in compartment Test1234
# subnet
Allow group 'StartingIdentityDomain'/'StartingGroup' to {SUBNET_READ,SUBNET_ATTACH} in compartment Test1234
```

**OCI SCRIPT**
```bash
# ===== REQUIRED INPUTS =====
COMPARTMENT_ID="ocid1.compartment.oc1...."
AD="AxHY:PHX-AD-1"
IMAGE_ID="ocid1.image.oc1...."
SSH_KEY_FILE="$HOME/.ssh/id_rsa.pub"

# Use a fixed shape if you want to avoid shape-config.
# Change if unavailable in your tenancy/region.
SHAPE="VM.Standard.E2.1.Micro"

# ===== NETWORK SETTINGS =====
VCN_CIDR="10.0.0.0/16"
SUBNET_CIDR="10.0.1.0/24"

# ===== NAMES =====
VCN_NAME="demo-vcn"
IGW_NAME="demo-igw"
RT_NAME="demo-public-rt"
SL_NAME="demo-public-sl"
SUBNET_NAME="demo-public-subnet"
INSTANCE_NAME="demo-instance"

# 1) Create VCN
VCN_ID=$(oci network vcn create \
  --compartment-id "$COMPARTMENT_ID" \
  --cidr-block "$VCN_CIDR" \
  --display-name "$VCN_NAME" \
  --dns-label "demovcn" \
  --query 'data.id' \
  --raw-output)

echo "VCN_ID=$VCN_ID"

# 2) Create Internet Gateway
IGW_ID=$(oci network internet-gateway create \
  --compartment-id "$COMPARTMENT_ID" \
  --vcn-id "$VCN_ID" \
  --is-enabled true \
  --display-name "$IGW_NAME" \
  --query 'data.id' \
  --raw-output)

echo "IGW_ID=$IGW_ID"

# 3) Create route table with default route to IGW
cat > route-rules.json <<EOF
[
  {
    "cidrBlock": "0.0.0.0/0",
    "networkEntityId": "$IGW_ID"
  }
]
EOF

ROUTE_TABLE_ID=$(oci network route-table create \
  --compartment-id "$COMPARTMENT_ID" \
  --vcn-id "$VCN_ID" \
  --display-name "$RT_NAME" \
  --route-rules file://route-rules.json \
  --query 'data.id' \
  --raw-output)

echo "ROUTE_TABLE_ID=$ROUTE_TABLE_ID"

# 4) Create security list: allow inbound SSH, allow all egress
cat > ingress-security-rules.json <<'EOF'
[
  {
    "source": "0.0.0.0/0",
    "protocol": "6",
    "isStateless": false,
    "tcpOptions": {
      "destinationPortRange": {
        "min": 22,
        "max": 22
      }
    }
  }
]
EOF

cat > egress-security-rules.json <<'EOF'
[
  {
    "destination": "0.0.0.0/0",
    "protocol": "all",
    "isStateless": false
  }
]
EOF

SECURITY_LIST_ID=$(oci network security-list create \
  --compartment-id "$COMPARTMENT_ID" \
  --vcn-id "$VCN_ID" \
  --display-name "$SL_NAME" \
  --ingress-security-rules file://ingress-security-rules.json \
  --egress-security-rules file://egress-security-rules.json \
  --query 'data.id' \
  --raw-output)

echo "SECURITY_LIST_ID=$SECURITY_LIST_ID"

printf '["%s"]\n' "$SECURITY_LIST_ID" > security-list-ids.json

# 5) Create PUBLIC subnet
SUBNET_ID=$(oci network subnet create \
  --compartment-id "$COMPARTMENT_ID" \
  --vcn-id "$VCN_ID" \
  --cidr-block "$SUBNET_CIDR" \
  --display-name "$SUBNET_NAME" \
  --dns-label "pubsub" \
  --prohibit-public-ip-on-vnic false \
  --route-table-id "$ROUTE_TABLE_ID" \
  --security-list-ids file://security-list-ids.json \
  --query 'data.id' \
  --raw-output)

echo "SUBNET_ID=$SUBNET_ID"

# 6) Launch instance with public IP on primary VNIC
INSTANCE_ID=$(oci compute instance launch \
  --availability-domain "$AD" \
  --compartment-id "$COMPARTMENT_ID" \
  --shape "$SHAPE" \
  --display-name "$INSTANCE_NAME" \
  --image-id "$IMAGE_ID" \
  --ssh-authorized-keys-file "$SSH_KEY_FILE" \
  --subnet-id "$SUBNET_ID" \
  --assign-public-ip true \
  --query 'data.id' \
  --raw-output)

echo "INSTANCE_ID=$INSTANCE_ID"
```

**Operator Notes**
1. The raw edge models create capability only (`new-compute-instance@<location>` sink scope).
2. Derived logic can then model whether newly created instances can land in privileged dynamic-groups.

Example OCI IAM: Assume you are in the `StartingGroup` group in the `StartingIdentityDomain` identity domain in Compartment `test1234`. Assume policies also exist on Compartment `test1234` granting: `INSTANCE_CREATE`, `VNIC_CREATE`, `VNIC_ATTACH`, `SUBNET_READ`, and `SUBNET_ATTACH`. Assume there is a dynamic group called `DYNAMICGROUP1234` that has a matching rule matching all `resource.type = instance`. Observe below how when you can create an instance that could be added to a dynamic group, it creates the OCI_CREATE_INSTANCE and INSTANCE_CAN_JOIN_DG edges. Note if there is no INSTANCE_CAN_JOIN_DG edge then no OCI_CREATE_INSTANCE edge is created.

![alt text](_images/oci-create-instance.png)

**Defensive Controls**
1. Restrict LaunchInstance permission sets (`INSTANCE_CREATE` + VNIC/subnet prerequisites) to approved automation and provisioning roles.
2. Monitor unexpected instance launches, especially in high-value compartments.
3. Review dynamic-group rules that trust broad instance attributes.


### Single Permission Content Access

#### OCI_DUMP_SECRETS

**Quick Summary**

| Field | Value |
| --- | --- |
| Minimum Permissions | `SECRET_BUNDLE_READ` on `secret-bundles`. |
| Minimum Verb | `read` on `secret-bundles`. |
| Impact | A principal that can read secret bundles can get to the secret content itself. Secret bundles can contain high-value secrets for other systems or data. Note that “bundles” are not directly visible in the UI. A secret bundle is the logical container for a secret value and aligns 1:1 with a secret version, which is visible in the UI. Review [Downloads to Disk](Downloads-to-Disk) for walkthroughs. |
| Reference | IAM Policy Reference |

**OCI CLI Example**
```bash
oci secrets secret-bundle get \
  --secret-id <secret_ocid>
```

**Operator Notes**
1. Secret bundles typically include the plaintext secret value.
2. A single secret can unlock access to other systems.

Example OCI IAM: Assume you are in the `StartingGroup` group in the `StartingIdentityDomain` identity domain in Compartment `test1234`. Assume policies also exist on Compartment `test1234` granting: `SECRET_BUNDLE_READ`. Note the relationship in the final graph for secret `testSecret`.

![alt text](_images/secret-read.png)

**Defensive Controls**
1. Restrict secret read permissions to workloads and services that need them.
2. Use compartment/tag scoping and secret rotation policies.
3. Monitor secret access and alert on unusual retrievals.


#### OCI_READ_RUN_INPUT

**Quick Summary**

| Field | Value |
| --- | --- |
| Minimum Permissions | `INSTANCE_AGENT_COMMAND_READ` over `instance-agent-commands`. |
| Minimum Verb | `read` on `instance-agent-commands`. |
| Impact | Run Command input can include plaintext command text, arguments, and inline secrets/tokens. Reading command input may expose credential material that can be reused for follow-on movement. |
| Reference | OCI IAM core policy reference (verb/resource combinations). |

**Example Policies**
```bash
Allow group ExampleGroup to read instance-agent-command-family in compartment ExampleCompartment
Allow group ExampleGroup to {INSTANCE_AGENT_COMMAND_READ} in compartment ExampleCompartment
```

**OCI CLI Example**
```bash
oci instance-agent command get --command-id <command_ocid> --instance-id <instance_ocid>
```

`Allow group 'StartingIdentityDomain'/'StartingGroup' to {INSTANCE_AGENT_COMMAND_READ} in compartment Test1234`

![alt text](_images/read-run-input.png)

#### OCI_READ_RUN_OUTPUT

**Quick Summary**

| Field | Value |
| --- | --- |
| Minimum Permissions | `INSTANCE_AGENT_COMMAND_EXECUTION_INSPECT` over `instance-agent-commands`. |
| Minimum Verb | `read` on `instance-agent-commands`. |
| Impact | Run Command output can contain plaintext secrets/tokens returned by scripts (for example cloud metadata calls or credential file reads). Reading output can expose reusable credentials. |
| Reference | OCI IAM core policy reference (verb/resource combinations). |

**Example Policies**
```bash
Allow group ExampleGroup to read instance-agent-command-execution-family in compartment ExampleCompartment
Allow group ExampleGroup to {INSTANCE_AGENT_COMMAND_EXECUTION_INSPECT} in compartment ExampleCompartment
```

**OCI CLI Example**
```bash
oci instance-agent command-execution get --command-id <command_ocid> --instance-id <instance_ocid>
```

**Operator Notes**
1. Frequently combined with command-create to form full command-and-collect control.
2. Output collection can include credential material if commands target metadata/token files.

`Allow group 'StartingIdentityDomain'/'StartingGroup' to {INSTANCE_AGENT_COMMAND_EXECUTION_INSPECT} in compartment Test1234`

![alt text](_images/read-run-output.png)

**Defensive Controls**
1. Restrict output-read permissions for Run Command.
2. Alert on repeated command output retrieval from privileged instances.
3. Correlate with command-create events.


### Tag Control

#### OCI_USE_TAG_NAMESPACE

**Quick Summary**

| Field | Value |
| --- | --- |
| Minimum Permissions | `TAG_NAMESPACE_USE` on `tag-namespaces`. |
| Minimum Verb | `N/A` (permission-based edge using `TAG_NAMESPACE_USE`). |
| Impact | This edge provides context for tag namespace use during resource creation/update workflows. It is not a standalone privilege-escalation edge by itself, but can support higher-impact chains when combined with tag-conditional placement paths. |
| Reference | OCI IAM policy reference for tag namespace permissions. |

**Example Policies**
```bash
Allow group ExampleGroup to {TAG_NAMESPACE_USE} in compartment ExampleCompartment
```

**Operator Notes**
1. This is usually a supporting edge, not a standalone tenancy-takeover edge.
2. It becomes high-impact when combined with create/placement paths that rely on tag predicates.

`Allow group 'StartingIdentityDomain'/'StartingGroup' to {TAG_NAMESPACE_USE} in compartment Test1234`

![alt text](_images/use-tag.png)

**Defensive Controls**
1. Restrict `TAG_NAMESPACE_USE` to approved build/deploy identities only.
2. Monitor unusual namespace/key usage by identities that normally do not set defined tags.
3. Pair with strict governance on `TAG_NAMESPACE_UPDATE`.


## Identity Domain IDCS Role Playbook

### Granular Role Capabilities

Canonical edge definitions, implications, and impact ratings live in [OpenGraph - Node/Edge Tables](OpenGraph-Node-Edge-Tables).

This document summarizes high‑risk Identity Domain (IDCS) app roles and how they can be abused. It maps to the edges emitted by `identity_domain_graph_builder.py`:

```
Principal --APP_ROLE_GRANTED--> AppRole --ROLE_IN_APPLICATION--> App
```

Some roles also emit additional edges via handler logic (for example, `IDD_IDENTITY_ADMIN_USER`, `IDD_USER_ADMIN`, `IDD_USER_MANAGER`, `IDD_ADD_SELF_TO_GROUP`).

#### IDD_CREATE_USER

**Quick Summary**

| Field | Value |
| --- | --- |
| Applicable Roles | `Identity Domain Administrator`, `User Administrator` |
| Minimum IDCS AppRoles | `IDCSAppId_Identity Domain Administrator`, `IDCSAppId_User Administrator` |
| Edge Shape | `OCIIDDAppRole -> <IdentityDomain>/new_user@<loc>` |
| Impact | Create new users in the same identity domain scope for persistence and identity-bridging paths. |
| References | Identity Domains user create CLI<br>IAM Policy Reference |

**Example App Role/Grant (SDK-Grant Version)**
```json
{
  "source_tables": [
    "identity_domain_grants",
    "identity_domain_app_roles",
    "identity_domain_apps"
  ],
  "observed_examples_obfuscated": [
    {
      "grant_id": "faux-grant-7b91f64e",
      "domain_ocid": "ocid1.domain.oc1..exampledomainalpha001",
      "app_id": "IDCSAppId",
      "grantee_type": "User",
      "grantee_name": "Example User A",
      "grantee_id": "11111111aaaa2222bbbb3333cccc4444",
      "entitlement": {
        "attribute_name": "appRoles",
        "attribute_value": "e4bf6ce94d97408b8cdaeeedfd121061"
      },
      "resolved_app_role": {
        "display_name": "Identity Domain Administrator",
        "unique_name": "IDCSAppId_Identity Domain Administrator"
      }
    },
    {
      "grant_id": "faux-grant-18d2ca30",
      "domain_ocid": "ocid1.domain.oc1..exampledomainalpha001",
      "app_id": "IDCSAppId",
      "grantee_type": "Group",
      "grantee_name": "Example Administrators",
      "grantee_id": "9999dddd8888cccc7777bbbb6666aaaa",
      "entitlement": {
        "attribute_name": "appRoles",
        "attribute_value": "e4bf6ce94d97408b8cdaeeedfd121061"
      },
      "resolved_app_role": {
        "display_name": "Identity Domain Administrator",
        "unique_name": "IDCSAppId_Identity Domain Administrator"
      }
    }
  ]
}
```

**Example App Role/Grant (UI Version)**

![alt text](_images/identity-domain-ui-view.png)

**Operator Notes**
1. This edge does not imply immediate impersonation of the created user by itself.
2. If permissive `any-user` policy statements exist, create-user can become an identity-bridge into broader IAM policy subject coverage.

Example IDCSApp: Assume a user in the `StartingIdentityDomain` called `MyTestCaller` was assigned to the `User Administrator` role in the UI (aka the IDCSApp). Observe how the user can create a new_user scoped to that specific identity domain which in turn is in any-user.

![alt text](_images/create-user-edge-idd.png)

#### IDD_ADD_SELF_TO_GROUP

**Quick Summary**

| Field | Value |
| --- | --- |
| Applicable Roles | `Identity Domain Administrator`, `User Administrator` |
| Summary | Role assignee can place themselves into eligible identity-domain groups  |

**Abuse Paths**
1. Add self into a privileged group in-domain to inherit that group’s app-role capability path.
2. Chain group placement with user-management edges for broader control.

![alt text](_images/add-self-to-group.png)

**Defensive Controls**
1. Restrict the role to a minimal admin group.
2. Use strong approvals for role grants.
3. Monitor identity domain admin actions, credential generation events, and group membership changes.

### Specific Role Edges

#### IDD_IDENTITY_ADMIN_USER

**Quick Summary**

| Field | Value |
| --- | --- |
| Applicable Roles | `Identity Domain Administrator` |
| Summary | High-impact administrative control over users in the same identity domain. |
| Collapsed Capabilities | Includes `IDD_CREATE_USER_API_KEY` -- the identity-domain analog of `OCI_CREATE_USER_API_KEY`. The difference is the **authorization source**: `OCI_CREATE_USER_API_KEY` is granted by an **OCI IAM policy** (`USER_UPDATE` + `USER_APIKEY_ADD`), whereas `IDD_CREATE_USER_API_KEY` is granted by this **identity-domain admin app-role** and executed against the domain's SCIM admin API (`/admin/v1/ApiKeys`). It is not emitted as its own edge for admin roles -- it is listed in this edge's `includes_other_edges` and named here. |

**Abuse Paths**
1. Account takeovers via email change/password reset
2. **Create an API signing key for the user** (collapsed `IDD_CREATE_USER_API_KEY`) → non-interactive API access as that user. Exploit: `modules run exploit_add_user_api_key --user-ocid <TARGET_USER_OCID> --idd --domain-url <DOMAIN_URL> --yes` (the edge's `example_command` is pre-filled from the graph). Requires holding this admin app-role -- a principal with only OCI policy permissions would use `OCI_CREATE_USER_API_KEY` instead.

![alt text](_images/idd-domain-admin.png)

#### IDD_USER_ADMIN

**Quick Summary**

| Field | Value |
| --- | --- |
| Applicable Roles | `User Administrator` |
| Summary | High-impact administrative control over users in the same identity domain. |
| Collapsed Capabilities | Includes `IDD_CREATE_USER_API_KEY` (see `IDD_IDENTITY_ADMIN_USER` above for the full policy-vs-identity-domain-authz explanation). Authorization here comes from the `User Administrator` app-role, not an OCI policy. |

**Abuse Paths**
1. Account takeovers via email change/password reset
2. **Create an API signing key for the user** (collapsed `IDD_CREATE_USER_API_KEY`) → non-interactive API access as that user. Exploit: `modules run exploit_add_user_api_key --user-ocid <TARGET_USER_OCID> --idd --domain-url <DOMAIN_URL> --yes`.

![alt text](_images/idd-user-admin.png)

#### IDD_USER_MANAGER

**Quick Summary**

| Field | Value |
| --- | --- |
| Applicable Roles | `User Manager` |
| Summary | High-impact administrative control over users in the same identity domain. |

**Abuse Paths**
1. Account takeovers via email change/password reset

![alt text](_images/idd-user-manager.png)


## Custom Allowlist Authoring

Use this when you want to add a new default IAM edge to the OpenGraph output.

Source of truth:
- `modules/opengraph/utilities/helpers/data/static_constants.json`
- Key: `ALLOW_RULE_DEFS`
- Normalization/runtime mapping: `modules/opengraph/utilities/helpers/constants.py` (`_normalize_allow_rule_def`, `DEFAULT_ALLOW_EDGE_RULES`)

### Single Permission Edge

Template: use one rule when one permission is enough to emit the edge.

```json
{
  "principal_group_key": "principals-non-service",
  "match": {
    "permissions_all": ["<PERMISSION_NAME>"],
    "resource_tokens": ["<resource-token>"]
  },
  "destination": {
    "token": "<destination-scope-token>",
    "node_type": "OCIResourceGroup",
    "allow_specific": true
  },
  "edge": {
    "label": "<EDGE_NAME>",
    "description": "<what this edge means>",
    "status": "ACTIVE"
  }
}
```

Notes:
1. `permissions_all` means all listed permissions are required for this rule.
2. Matching also supports `permissions_any`, `verbs_all`, and `verbs_any` in the `match` object.
3. `allow_specific=true` enables `<scope>@<loc> -> <specific_resource_ocid>` expansion when resources exist.
4. Keep edge labels unique and consistent with playbook headers.
5. Do not hand-author `POLICY_BUNDLE`; that edge is auto-generated only as an `--include-all` fallback when no allowlist rule matches.

Example (`OCI_READ_OBJECT_STORAGE_BUCKET`):

```json
{
  "principal_group_key": "principals-non-service",
  "match": {
    "permissions_all": ["BUCKET_READ"],
    "resource_tokens": ["buckets"]
  },
  "destination": {
    "token": "buckets",
    "node_type": "OCIResourceGroup",
    "allow_specific": true
  },
  "edge": {
    "label": "OCI_READ_OBJECT_STORAGE_BUCKET",
    "description": "Read bucket metadata and enumerate bucket-specific targets.",
    "status": "ACTIVE"
  }
}
```

### Multiple Permission Edge

Template: use multiple rule rows with the same edge label when a capability is composed of related prerequisites across resource tokens.

```json
[
  {
    "principal_group_key": "principals-non-service",
    "match": {
      "permissions_all": ["PERM_A"],
      "resource_tokens": ["resource-a"]
    },
    "destination": {
      "token": "target-scope",
      "node_type": "OCIResourceGroup",
      "allow_specific": false
    },
    "edge": {
      "label": "EDGE_COMPOSITE",
      "description": "Composite edge part A",
      "status": "ACTIVE"
    }
  },
  {
    "principal_group_key": "principals-non-service",
    "match": {
      "permissions_all": ["PERM_B", "PERM_C"],
      "resource_tokens": ["resource-b"]
    },
    "destination": {
      "token": "target-scope",
      "node_type": "OCIResourceGroup",
      "allow_specific": false
    },
    "edge": {
      "label": "EDGE_COMPOSITE",
      "description": "Composite edge part B",
      "status": "ACTIVE"
    }
  }
]
```

Notes:
1. Keep the same `edge.label` across all required rule rows.
2. Raw allowlist matching is OR across matching rows (a row match can emit the raw edge).
3. Advanced derived builders enforce full-bundle/AND logic before emitting downstream consequence edges.
4. If an edge should only appear after full-bundle validation, keep the raw edge narrow and emit consequences in `iam_policy_advanced_relation_graph_builder.py`.

Example (`OCI_CREATE_INSTANCE` prerequisite shape in current defaults):

```json
[
  {
    "principal_group_key": "principals-non-service",
    "match": {
      "permissions_all": ["INSTANCE_CREATE"],
      "resource_tokens": ["instances"]
    },
    "destination": {
      "token": "new-compute-instance",
      "node_type": "OCIResourceGroup",
      "allow_specific": false
    },
    "edge": {
      "label": "OCI_CREATE_INSTANCE",
      "description": "Can create compute instances (part 1).",
      "status": "ACTIVE"
    }
  },
  {
    "principal_group_key": "principals-non-service",
    "match": {
      "permissions_all": ["VNIC_CREATE", "VNIC_ATTACH"],
      "resource_tokens": ["vnics"]
    },
    "destination": {
      "token": "new-compute-instance",
      "node_type": "OCIResourceGroup",
      "allow_specific": false
    },
    "edge": {
      "label": "OCI_CREATE_INSTANCE",
      "description": "Can create compute instances (VNIC prerequisites).",
      "status": "ACTIVE"
    }
  },
  {
    "principal_group_key": "principals-non-service",
    "match": {
      "permissions_all": ["SUBNET_READ", "SUBNET_ATTACH"],
      "resource_tokens": ["subnets"]
    },
    "destination": {
      "token": "new-compute-instance",
      "node_type": "OCIResourceGroup",
      "allow_specific": false
    },
    "edge": {
      "label": "OCI_CREATE_INSTANCE",
      "description": "Can create compute instances (subnet prerequisites).",
      "status": "ACTIVE"
    }
  }
]
```

### Validation Workflow

1. Rebuild graph output:
```bash
modules run process_oracle_cloud_hound_data --reset --out test_allowlist.json --debug --debug-report
```
2. Confirm raw edge exists in `test_allowlist.json` with expected source/destination.
3. If the edge should resolve to specific resources, verify `OCI_SPECIFIC_RESOURCE` expansion is present.
4. If the edge has derived consequences, verify those are emitted only when prerequisites are satisfied (for example full launch-prereq checks in derived builders).
5. If validating `--include-all`, expect `POLICY_BUNDLE` fallback edges only when no allowlist rule matched.
6. Add/update integration tests under `tests/integration` for the new edge behavior.
