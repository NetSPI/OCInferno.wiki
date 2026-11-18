# Enumeration Module Reference

If you are new to OCI or OCInferno, read [Getting Started](Getting-Started) first.

This reference documents per-service **Enumeration** modules. OCInferno ships over 80
enumeration modules across all OCI services — all are documented here, starting with the
most-used and download-capable modules, then continuing in the [Additional Modules](#user-content-additional-modules)
section. For the cross-service `enum_all` orchestrator and the `process_config_check`/
`process_oracle_cloud_hound_data` once-per-run modules, see
[Orchestration-Module-Reference](Orchestration-Module-Reference). For offensive (write)
modules see [Exploit-Module-Reference](Exploit-Module-Reference).

## Table of Contents

**Sections**
- [Downloads Possible](#user-content-downloads-possible)
- [Additional Modules](#user-content-additional-modules)

**Modules**
- [enum_ai_language](#user-content-enum_ai_language) — AI Language
- [enum_analytics](#user-content-enum_analytics) — Analytics Cloud
- [enum_apiaccesscontrol](#user-content-enum_apiaccesscontrol) — Privileged API Access Control
- [enum_apigateway](#user-content-enum_apigateway) — API Gateway
- [enum_artifactregistry](#user-content-enum_artifactregistry) — Artifact Registry
- [enum_audit](#user-content-enum_audit) — Audit
- [enum_autoscaling](#user-content-enum_autoscaling) — Autoscaling
- [enum_bastion](#user-content-enum_bastion) — Bastion
- [enum_batch](#user-content-enum_batch) — OCI Batch (jobs/tasks env vars + command + args)
- [enum_bds](#user-content-enum_bds) — Big Data Service
- [enum_blockchain](#user-content-enum_blockchain) — Blockchain Platform
- [enum_certificates](#user-content-enum_certificates) — Certificates
- [enum_cloud_bridge](#user-content-enum_cloud_bridge) — Cloud Bridge
- [enum_cloud_migrations](#user-content-enum_cloud_migrations) — Cloud Migrations
- [enum_cloudguard](#user-content-enum_cloudguard) — Cloud Guard
- [enum_comp](#user-content-enum_comp) — Compartments
- [enum_container_instances](#user-content-enum_container_instances) — Container Instances
- [enum_containerregistry](#user-content-enum_containerregistry) — Container Registry (OCIR)
- [enum_core_block_storage](#user-content-enum_core_block_storage) — Block Storage
- [enum_core_compute](#user-content-enum_core_compute) — Compute
- [enum_core_network](#user-content-enum_core_network) — Core Networking (VCN/Subnet/NSG)
- [enum_data_catalog](#user-content-enum_data_catalog) — Data Catalog
- [enum_data_safe](#user-content-enum_data_safe) — Data Safe
- [enum_database_management](#user-content-enum_database_management) — Database Management
- [enum_database_migration](#user-content-enum_database_migration) — Database Migration
- [enum_database_tools](#user-content-enum_database_tools) — Database Tools
- [enum_databases](#user-content-enum_databases) — Databases (Autonomous DB / DB Systems)
- [enum_dataflow](#user-content-enum_dataflow) — Data Flow
- [enum_dataintegration](#user-content-enum_dataintegration) — Data Integration
- [enum_datascience](#user-content-enum_datascience) — Data Science
- [enum_dbmulticloud](#user-content-enum_dbmulticloud) — DB Multicloud
- [enum_delegate_access_control](#user-content-enum_delegate_access_control) — Delegate Access Control
- [enum_desktops](#user-content-enum_desktops) — Desktops (Secure Desktops)
- [enum_devops](#user-content-enum_devops) — DevOps
- [enum_dns](#user-content-enum_dns) — DNS
- [enum_email](#user-content-enum_email) — Email Delivery
- [enum_events](#user-content-enum_events) — Events
- [enum_filestorage](#user-content-enum_filestorage) — File Storage
- [enum_functions](#user-content-enum_functions) — Functions
- [enum_fusion_apps](#user-content-enum_fusion_apps) — Fusion Applications
- [enum_generative_ai](#user-content-enum_generative_ai) — Generative AI
- [enum_generative_ai_agent](#user-content-enum_generative_ai_agent) — Generative AI Agents
- [enum_goldengate](#user-content-enum_goldengate) — GoldenGate
- [enum_governance_rules](#user-content-enum_governance_rules) — Governance Rules
- [enum_healthchecks](#user-content-enum_healthchecks) — Health Checks
- [enum_identity](#user-content-enum_identity) — Identity & IAM (users/groups/dynamic groups/domains)
- [enum_integration](#user-content-enum_integration) — Integration Cloud (OIC)
- [enum_iot](#user-content-enum_iot) — IoT
- [enum_kubernetes](#user-content-enum_kubernetes) — Kubernetes (OKE)
- [enum_loadbalancer](#user-content-enum_loadbalancer) — Load Balancer
- [enum_lockbox](#user-content-enum_lockbox) — Lockbox
- [enum_logs](#user-content-enum_logs) — Logging
- [enum_managedkafka](#user-content-enum_managedkafka) — Managed Kafka (Streaming Kafka)
- [enum_management_agent](#user-content-enum_management_agent) — Management Agent
- [enum_monitoring](#user-content-enum_monitoring) — Monitoring
- [enum_mysql](#user-content-enum_mysql) — MySQL HeatWave
- [enum_network_load_balancers](#user-content-enum_network_load_balancers) — Network Load Balancers
- [enum_networkfirewall](#user-content-enum_networkfirewall) — Network Firewall
- [enum_nosql](#user-content-enum_nosql) — NoSQL Database
- [enum_notifications](#user-content-enum_notifications) — Notifications
- [enum_objectstorage](#user-content-enum_objectstorage) — Object Storage
- [enum_ocvp](#user-content-enum_ocvp) — VMware Solution (OCVP)
- [enum_oda](#user-content-enum_oda) — Digital Assistant
- [enum_opensearch](#user-content-enum_opensearch) — OpenSearch
- [enum_operator_access_control](#user-content-enum_operator_access_control) — Operator Access Control
- [enum_os_management_hub](#user-content-enum_os_management_hub) — OS Management Hub
- [enum_postgresql](#user-content-enum_postgresql) — PostgreSQL
- [enum_queue](#user-content-enum_queue) — Queue
- [enum_redis](#user-content-enum_redis) — Cache (Redis)
- [enum_regions](#user-content-enum_regions) — Region Subscriptions
- [enum_resource_schedules](#user-content-enum_resource_schedules) — Resource Scheduler
- [enum_resource_search](#user-content-enum_resource_search) — Resource Search
- [enum_resourcemanager](#user-content-enum_resourcemanager) — Resource Manager (Terraform stacks)
- [enum_service_connector](#user-content-enum_service_connector) — Service Connector Hub
- [enum_streaming](#user-content-enum_streaming) — Streaming
- [enum_tagging](#user-content-enum_tagging) — Tagging
- [enum_tenant_manager](#user-content-enum_tenant_manager) — Tenant Manager
- [enum_vault](#user-content-enum_vault) — Vault (KMS / Secrets)
- [enum_visual_builder](#user-content-enum_visual_builder) — Visual Builder
- [enum_vulnerability_scanning](#user-content-enum_vulnerability_scanning) — Vulnerability Scanning
- [enum_waas](#user-content-enum_waas) — WAAS (legacy WAF/edge)
- [enum_waf](#user-content-enum_waf) — WAF
- [enum_wlms](#user-content-enum_wlms) — WebLogic Management

---

## Additional Modules

The following sections document each additional enumeration module. Every module also accepts the [Shared Flags](#user-content-shared-flags-all-enum-modules) (`--regions`, `--wide`).

---

<a id="enum-ai-language"></a>
### `enum_ai_language`

- **Service Group:** `AI Language`
- **Example Resources:** AI Language projects, custom NLP models, inference endpoints.
- **Category:** `Enumeration`
- **Module Path:** `modules.ai_language.enumeration.enum_ai_language`
- **Author:** OCInferno
- **What It Does:** Enumerate AI Language projects, custom models, and inference endpoints. Custom models expose training-data lineage; endpoints are hijackable inference surface.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--projects` | Enumerate projects | action=store_true |
| `--models` | Enumerate models | action=store_true |
| `--endpoints` | Enumerate endpoints | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_ai_language
# TLDR: Enumerate all AI Language resource types.
modules run enum_ai_language --projects --models --endpoints
# TLDR: Run targeted enumeration against explicit compartments.
modules run enum_ai_language --cids COMPARTMENT_OCID --projects --endpoints
```

<a id="enum-analytics"></a>
### `enum_analytics`

- **Service Group:** `Analytics Cloud`
- **Example Resources:** Analytics Cloud instances (OAC), public/private endpoint exposure, KMS key usage.
- **Category:** `Enumeration`
- **Module Path:** `modules.analytics.enumeration.enum_analytics`
- **Author:** OCInferno
- **What It Does:** Enumerate Analytics Cloud instances, exposing service URLs, network endpoint exposure (public vs private), and KMS key usage.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--instances` | Enumerate analytics instances | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_analytics
# TLDR: Enumerate analytics instances with wide output.
modules run enum_analytics --instances --wide
```

<a id="enum-apiaccesscontrol"></a>
### `enum_apiaccesscontrol`

- **Service Group:** `Privileged API Access Control`
- **Example Resources:** Privileged API controls, privilege-elevation requests.
- **Category:** `Enumeration`
- **Module Path:** `modules.apiaccesscontrol.enumeration.enum_apiaccesscontrol`
- **Author:** OCInferno
- **What It Does:** Enumerate Privileged API Access Control resources — reveals which sensitive API operations are gated, who can invoke them, and pending privilege-elevation requests ripe for abuse.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--controls` | Enumerate privileged API controls | action=store_true |
| `--requests` | Enumerate privileged API requests | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_apiaccesscontrol
# TLDR: Enumerate controls and pending privilege-elevation requests.
modules run enum_apiaccesscontrol --controls --requests
```

<a id="enum-audit"></a>
### `enum_audit`

- **Service Group:** `Audit`
- **Example Resources:** OCI audit events (API calls, identity events, resource changes) over a configurable time window.
- **Category:** `Enumeration`
- **Module Path:** `modules.audit.enumeration.enum_audit`
- **Author:** OCInferno
- **What It Does:** Enumerate OCI Audit events over a configurable time window (default last 24 hours), flattening API-call records to per-event rows. Useful for detecting attacker activity and mapping recent API usage patterns.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--events` | Enumerate audit events | action=store_true |
| `--hours` | Look back this many hours (default 24) | type=int; default=24 |
| `--start-time` | Window start (RFC3339 format); overrides `--hours` |  |
| `--end-time` | Window end (RFC3339 format); defaults to now |  |

**Example Module Commands**

```bash
# TLDR: Run module with default scope (last 24 hours).
modules run enum_audit
# TLDR: Enumerate audit events over the last 7 days.
modules run enum_audit --events --hours 168
# TLDR: Enumerate audit events over a specific time window.
modules run enum_audit --events --start-time 2025-01-01T00:00:00Z --end-time 2025-01-02T00:00:00Z
```

<a id="enum-autoscaling"></a>
### `enum_autoscaling`

- **Service Group:** `Autoscaling`
- **Example Resources:** Auto-scaling configurations (instance-pool launch templates and scaling policies).
- **Category:** `Enumeration`
- **Module Path:** `modules.autoscaling.enumeration.enum_autoscaling`
- **Author:** OCInferno
- **What It Does:** Enumerate auto-scaling configurations — reveals instance-pool launch templates that may embed cloud-init/user-data secrets, and enables mapping of stealthy compute-spawn persistence mechanisms.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--autoscaling-configurations` | Enumerate auto-scaling configurations | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_autoscaling
# TLDR: Enumerate autoscaling configurations explicitly.
modules run enum_autoscaling --autoscaling-configurations
```

<a id="enum-bastion"></a>
### `enum_bastion`

- **Service Group:** `Bastion`
- **Example Resources:** Bastion jump hosts, active bastion sessions (private-host access paths).
- **Category:** `Enumeration`
- **Module Path:** `modules.bastion.enumeration.enum_bastion`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate Bastion jump hosts and their active sessions. Active sessions reveal current private-host access paths and can indicate ongoing lateral movement via managed SSH tunneling.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--bastions` | Enumerate bastions | action=store_true |
| `--sessions` | Enumerate bastion sessions (nested under each bastion) | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_bastion
# TLDR: Enumerate bastions and all active sessions.
modules run enum_bastion --bastions --sessions
```

<a id="enum-batch"></a>
### `enum_batch`

- **Service Group:** `Batch`
- **Example Resources:** OCI Batch jobs, tasks, task environments, and job pools.
- **Category:** `Enumeration`
- **Module Path:** `modules.batch.enumeration.enum_batch`
- **Author:** OCInferno
- **What It Does:** Enumerate OCI Batch. Tasks and jobs carry user-supplied container config — `environment_variables`, `command`, and `arguments` — returned in plaintext (the same credential-bearing surface as Functions and Container Instances). Task environments carry the container `image_url` / `working_directory`.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--jobs` | Enumerate batch jobs (env vars populated on `--get`) | component |
| `--tasks` | Enumerate batch tasks (env vars + command + arguments) | component |
| `--task-environments` | Enumerate batch task environments | component |
| `--job-pools` | Enumerate batch job pools | component |

**Example Module Commands**

```bash
# TLDR: Enumerate all Batch components.
modules run enum_batch
# TLDR: Tasks with full container spec (env/command/args).
modules run enum_batch --tasks
# TLDR: Jobs with environment_variables enriched via GET.
modules run enum_batch --jobs --get
```

<a id="enum-bds"></a>
### `enum_bds`

- **Service Group:** `Big Data`
- **Example Resources:** Big Data Service (BDS) instances — managed Hadoop/Spark clusters.
- **Category:** `Enumeration`
- **Module Path:** `modules.bds.enumeration.enum_bds`
- **Author:** OCInferno
- **What It Does:** Enumerate Big Data Service (BDS) instances. Managed Hadoop/Spark clusters run jobs as the cluster identity, so a compromised cluster is code-exec-as-cluster-identity.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--bds-instances` | Enumerate BDS (Hadoop/Spark) instances | action=store_true |
| `--download` | Download each cluster's bootstrap script content from its `bootstrap_script_url` (populated on `--get`) | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_bds
# TLDR: Enumerate BDS instances explicitly.
modules run enum_bds --bds-instances
# TLDR: Enrich via GET and download bootstrap scripts.
modules run enum_bds --get --download
```

<a id="enum-cloud-bridge"></a>
### `enum_cloud_bridge`

- **Service Group:** `Cloud Bridge`
- **Example Resources:** Cloud Bridge inventories, asset-sources, discovery agents.
- **Category:** `Enumeration`
- **Module Path:** `modules.cloud_bridge.enumeration.enum_cloud_bridge`
- **Author:** OCInferno
- **What It Does:** Enumerate Cloud Bridge inventories, asset-sources, and agents — maps discovered on-premises and other-cloud assets plus the discovery agents that can pivot into them.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--inventories` | Enumerate inventories | action=store_true |
| `--asset-sources` | Enumerate asset-sources | action=store_true |
| `--agents` | Enumerate agents | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_cloud_bridge
# TLDR: Enumerate all Cloud Bridge resource types.
modules run enum_cloud_bridge --inventories --asset-sources --agents
```

<a id="enum-cloud-migrations"></a>
### `enum_cloud_migrations`

- **Service Group:** `Cloud Migrations`
- **Example Resources:** Cloud Migrations migration projects, replication schedules, workload inventory.
- **Category:** `Enumeration`
- **Module Path:** `modules.cloud_migrations.enumeration.enum_cloud_migrations`
- **Author:** OCInferno
- **What It Does:** Enumerate Cloud Migrations migration projects, exposing their replication schedules and revealing source/target workload inventory and migration configuration.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--migrations` | Enumerate migrations | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_cloud_migrations
# TLDR: Enumerate migration projects explicitly.
modules run enum_cloud_migrations --migrations
```

<a id="enum-database-management"></a>
### `enum_database_management`

- **Service Group:** `Database Management`
- **Example Resources:** Named credentials (stored DB credential references), managed databases, cloud DB systems, private endpoints.
- **Category:** `Enumeration`
- **Module Path:** `modules.database_management.enumeration.enum_database_management`
- **Author:** OCInferno
- **What It Does:** Enumerate Database Management resources — named credentials are stored DB credential references and managed DB systems expose the database attack surface.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--named-credentials` | Enumerate named credentials (stored DB credential references) | action=store_true |
| `--managed-databases` | Enumerate managed databases | action=store_true |
| `--cloud-db-systems` | Enumerate cloud DB systems | action=store_true |
| `--private-endpoints` | Enumerate DB management private endpoints | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_database_management
# TLDR: Enumerate named credentials and managed databases (high-value targets).
modules run enum_database_management --named-credentials --managed-databases
# TLDR: Enumerate all Database Management resource types.
modules run enum_database_management --named-credentials --managed-databases --cloud-db-systems --private-endpoints
```

<a id="enum-database-migration"></a>
### `enum_database_migration`

- **Service Group:** `Database Migration`
- **Example Resources:** Database Migration connections, migration jobs.
- **Category:** `Enumeration`
- **Module Path:** `modules.database_migration.enumeration.enum_database_migration`
- **Author:** OCInferno
- **What It Does:** Enumerate Database Migration connections and migrations — exposes source/target DB credential references (Vault/KMS OCIDs) and migration topology.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--connections` | Enumerate connections | action=store_true |
| `--migrations` | Enumerate migrations | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_database_migration
# TLDR: Enumerate connections and migrations.
modules run enum_database_migration --connections --migrations
```

<a id="enum-database-tools"></a>
### `enum_database_tools`

- **Service Group:** `Database Tools`
- **Example Resources:** Database Tools connections (DB usernames, connection strings, Vault secret references), private endpoints.
- **Category:** `Enumeration`
- **Module Path:** `modules.database_tools.enumeration.enum_database_tools`
- **Author:** OCInferno
- **What It Does:** Enumerate Database Tools connections and private endpoints. Connections hold DB usernames, connection strings, and Vault secret references (`user_password_secret_id`) usable to pivot into backend databases.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--connections` | Enumerate Database Tools connections | action=store_true |
| `--private-endpoints` | Enumerate Database Tools private endpoints | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_database_tools
# TLDR: Enumerate connections (contains credential references).
modules run enum_database_tools --connections
# TLDR: Enumerate connections and private endpoints.
modules run enum_database_tools --connections --private-endpoints
```

<a id="enum-data-catalog"></a>
### `enum_data_catalog`

- **Service Group:** `Data Catalog`
- **Example Resources:** Data Catalog catalogs, private endpoints, metastores.
- **Category:** `Enumeration`
- **Module Path:** `modules.data_catalog.enumeration.enum_data_catalog`
- **Author:** OCInferno
- **What It Does:** Enumerate Data Catalog catalogs, private endpoints, and metastores — maps where sensitive data lives plus the network endpoints and object-storage table locations backing it.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--catalogs` | Enumerate catalogs | action=store_true |
| `--private-endpoints` | Enumerate catalog private endpoints | action=store_true |
| `--metastores` | Enumerate metastores | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_data_catalog
# TLDR: Enumerate catalogs and metastores.
modules run enum_data_catalog --catalogs --metastores
# TLDR: Enumerate all Data Catalog resource types.
modules run enum_data_catalog --catalogs --private-endpoints --metastores
```

<a id="enum-dataintegration"></a>
### `enum_dataintegration`

- **Service Group:** `DataIntegration`
- **Example Resources:** Data Integration workspaces (VCN/subnet, private-network, DNS endpoint details).
- **Category:** `Enumeration`
- **Module Path:** `modules.dataintegration.enumeration.enum_dataintegration`
- **Author:** OCInferno
- **What It Does:** Enumerate OCI Data Integration workspaces, exposing VCN/subnet bindings, private-network configuration, and DNS endpoint details.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--workspaces` | Enumerate workspaces | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_dataintegration
# TLDR: Enumerate workspaces explicitly.
modules run enum_dataintegration --workspaces
```

<a id="enum-data-safe"></a>
### `enum_data_safe`

- **Service Group:** `Data Safe`
- **Example Resources:** Data Safe target databases, security/user assessments, sensitive data models.
- **Category:** `Enumeration`
- **Module Path:** `modules.data_safe.enumeration.enum_data_safe`
- **Author:** OCInferno
- **What It Does:** Enumerate Data Safe target databases, security/user assessments, and sensitive data models — reveals where sensitive data lives, which databases are monitored, and risky DB users.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--target-databases` | Enumerate target databases | action=store_true |
| `--security-assessments` | Enumerate security assessments | action=store_true |
| `--user-assessments` | Enumerate user assessments | action=store_true |
| `--sensitive-data-models` | Enumerate sensitive data models | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_data_safe
# TLDR: Enumerate target databases and assessments (maps the monitored DB surface).
modules run enum_data_safe --target-databases --security-assessments --user-assessments
# TLDR: Enumerate all Data Safe resource types.
modules run enum_data_safe --target-databases --security-assessments --user-assessments --sensitive-data-models
```

<a id="enum-dbmulticloud"></a>
### `enum_dbmulticloud`

- **Service Group:** `DB Multicloud`
- **Example Resources:** AWS/GCP/Azure identity connectors, Azure vaults (cross-cloud IAM+KMS trust links).
- **Category:** `Enumeration`
- **Module Path:** `modules.dbmulticloud.enumeration.enum_dbmulticloud`
- **Author:** OCInferno
- **What It Does:** Enumerate DB Multicloud identity connectors — cross-cloud AWS/GCP/Azure IAM+KMS trust links that can be pivoted to move laterally into other cloud environments.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--aws-identity-connectors` | Enumerate AWS identity connectors | action=store_true |
| `--gcp-identity-connectors` | Enumerate GCP identity connectors | action=store_true |
| `--azure-connectors` | Enumerate Azure connectors | action=store_true |
| `--azure-vaults` | Enumerate Azure vaults | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_dbmulticloud
# TLDR: Enumerate all cross-cloud identity connectors.
modules run enum_dbmulticloud --aws-identity-connectors --gcp-identity-connectors --azure-connectors --azure-vaults
```

<a id="enum-delegate-access-control"></a>
### `enum_delegate_access_control`

- **Service Group:** `Delegate Access Control`
- **Example Resources:** Delegated resource access requests, delegation controls, service providers.
- **Category:** `Enumeration`
- **Module Path:** `modules.delegate_access_control.enumeration.enum_delegate_access_control`
- **Author:** OCInferno
- **What It Does:** Enumerate Delegate Access Control resources — reveals which Oracle/third-party operators can break-glass into your resources and any pending/active delegated access requests.

> **Note:** `--service-providers` runs at tenancy root scope regardless of the current compartment.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--access-requests` | Enumerate delegated resource access requests | action=store_true |
| `--delegation-controls` | Enumerate delegation controls | action=store_true |
| `--service-providers` | Enumerate service providers (tenancy-root scope) | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_delegate_access_control
# TLDR: Enumerate pending break-glass access requests and controls.
modules run enum_delegate_access_control --access-requests --delegation-controls
# TLDR: Enumerate service providers available to the tenancy.
modules run enum_delegate_access_control --service-providers
```

<a id="enum-events"></a>
### `enum_events`

- **Service Group:** `Events`
- **Example Resources:** OCI Events service rules (event-pattern conditions and action targets).
- **Category:** `Enumeration`
- **Module Path:** `modules.events.enumeration.enum_events`
- **Author:** OCInferno
- **What It Does:** Enumerate OCI Events service rules, which define event-pattern conditions and action targets (Functions, Streams, Notifications). Rules are a persistence surface — an attacker can add or hijack rules to trigger actions on resource changes.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--rules` | Enumerate rules | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_events
# TLDR: Enumerate event rules explicitly.
modules run enum_events --rules
```

<a id="enum-fusion-apps"></a>
### `enum_fusion_apps`

- **Service Group:** `Fusion Applications`
- **Example Resources:** Fusion Applications environments (ERP/HCM/SCM), environment families.
- **Category:** `Enumeration`
- **Module Path:** `modules.fusion_apps.enumeration.enum_fusion_apps`
- **Author:** OCInferno
- **What It Does:** Enumerate Fusion Applications environments and families — exposes public SaaS ERP/HCM/SCM endpoints, DNS prefixes, and break-glass/lockbox access controls.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--fusion-environments` | Enumerate Fusion (ERP/HCM/SCM) environments | action=store_true |
| `--fusion-environment-families` | Enumerate Fusion environment families | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_fusion_apps
# TLDR: Enumerate Fusion environments and families.
modules run enum_fusion_apps --fusion-environments --fusion-environment-families
```

<a id="enum-generative-ai"></a>
### `enum_generative_ai`

- **Service Group:** `Generative AI`
- **Example Resources:** Generative AI projects, inference endpoints, dedicated AI clusters, API keys.
- **Category:** `Enumeration`
- **Module Path:** `modules.generative_ai.enumeration.enum_generative_ai`
- **Author:** OCInferno
- **What It Does:** Enumerate Generative AI projects, endpoints, dedicated AI clusters, and API keys. Dedicated endpoints/clusters are hijackable inference surface; API keys expose the credential surface.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--projects` | Enumerate Generative AI projects | action=store_true |
| `--endpoints` | Enumerate Generative AI endpoints | action=store_true |
| `--dedicated-ai-clusters` | Enumerate dedicated AI clusters | action=store_true |
| `--api-keys` | Enumerate Generative AI API keys | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_generative_ai
# TLDR: Enumerate endpoints and API keys (credential and inference surface).
modules run enum_generative_ai --endpoints --api-keys
# TLDR: Enumerate all Generative AI resource types.
modules run enum_generative_ai --projects --endpoints --dedicated-ai-clusters --api-keys
```

<a id="enum-generative-ai-agent"></a>
### `enum_generative_ai_agent`

- **Service Group:** `Generative AI Agents`
- **Example Resources:** AI Agents, agent endpoints, knowledge bases (RAG corpora), function-calling tools.
- **Category:** `Enumeration`
- **Module Path:** `modules.generative_ai_agent.enumeration.enum_generative_ai_agent`
- **Author:** OCInferno
- **What It Does:** Enumerate Generative AI Agents including agents, endpoints, knowledge bases, and tools — reveals sensitive RAG corpora, hijackable inference endpoints, and function-calling exec surface.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--agents` | Enumerate agents | action=store_true |
| `--agent-endpoints` | Enumerate agent-endpoints | action=store_true |
| `--knowledge-bases` | Enumerate knowledge-bases | action=store_true |
| `--tools` | Enumerate tools (nested under each agent; scope with `--agent-id`) | action=store_true |
| `--agent-id` | Only enumerate tools for this agent OCID |  |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_generative_ai_agent
# TLDR: Enumerate agents, endpoints, and knowledge bases.
modules run enum_generative_ai_agent --agents --agent-endpoints --knowledge-bases
# TLDR: Enumerate tools for a specific agent.
modules run enum_generative_ai_agent --tools --agent-id COMPARTMENT_OCID
```

<a id="enum-goldengate"></a>
### `enum_goldengate`

- **Service Group:** `GoldenGate`
- **Example Resources:** GoldenGate deployments, connections (DB credentials / vault+key secret references).
- **Category:** `Enumeration`
- **Module Path:** `modules.goldengate.enumeration.enum_goldengate`
- **Author:** OCInferno
- **What It Does:** Enumerate OCI GoldenGate deployments and connections. Connections carry DB credentials and vault/key secret references that can be used to pivot into backend databases.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--deployments` | Enumerate deployments | action=store_true |
| `--connections` | Enumerate connections | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_goldengate
# TLDR: Enumerate deployments and connections (connection objects hold credential references).
modules run enum_goldengate --deployments --connections
```

<a id="enum-governance-rules"></a>
### `enum_governance_rules`

- **Service Group:** `Governance Rules`
- **Example Resources:** Governance rules, tenancy attachments.
- **Category:** `Enumeration`
- **Module Path:** `modules.governance_rules.enumeration.enum_governance_rules`
- **Author:** OCInferno
- **What It Does:** Enumerate Governance Rules and their tenancy attachments — reveals org-wide policy/quota/tag rules pushed down onto child tenancies (a privileged control structure worth mapping).

> **Note:** Both components run at tenancy root scope.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--rules` | Enumerate governance rules (tenancy-root scope) | action=store_true |
| `--tenancy-attachments` | Enumerate tenancy attachments (tenancy-root scope) | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_governance_rules
# TLDR: Enumerate rules and their tenancy attachments.
modules run enum_governance_rules --rules --tenancy-attachments
```

<a id="enum-healthchecks"></a>
### `enum_healthchecks`

- **Service Group:** `Health Checks`
- **Example Resources:** HTTP and ping health-check monitors.
- **Category:** `Enumeration`
- **Module Path:** `modules.healthchecks.enumeration.enum_healthchecks`
- **Author:** OCInferno
- **What It Does:** Enumerate Health Checks HTTP/ping monitors — reveals the exact public and internal endpoints, ports, paths, and headers the org probes (attack-surface recon).

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--http-monitors` | Enumerate HTTP monitors | action=store_true |
| `--ping-monitors` | Enumerate ping monitors | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_healthchecks
# TLDR: Enumerate HTTP and ping monitors (maps endpoint attack surface).
modules run enum_healthchecks --http-monitors --ping-monitors
```

<a id="enum-integration"></a>
### `enum_integration`

- **Service Group:** `IntegrationCloud`
- **Example Resources:** Integration Cloud (OIC) integration instances (URLs, message packs, shape, network endpoints).
- **Category:** `Enumeration`
- **Module Path:** `modules.integration.enumeration.enum_integration`
- **Author:** OCInferno
- **What It Does:** Enumerate OCI Integration Cloud (OIC) integration instances, exposing service URLs, message packs, shape configuration, and network endpoint details.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--integration-instances` | Enumerate integration-instances | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_integration
# TLDR: Enumerate integration instances explicitly.
modules run enum_integration --integration-instances
```

<a id="enum-loadbalancer"></a>
### `enum_loadbalancer`

- **Service Group:** `LoadBalancer`
- **Example Resources:** OCI classic L7 Load Balancers (LBaaS) including listeners, backend sets, certificates, NSGs, subnets, and ingress IPs.
- **Category:** `Enumeration`
- **Module Path:** `modules.loadbalancer.enumeration.enum_loadbalancer`
- **Author:** OCInferno
- **What It Does:** Enumerate OCI classic L7 Load Balancers, including listeners, backend sets, certificates, NSG/subnet bindings, and public ingress IPs.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--load-balancers` | Enumerate load balancers | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_loadbalancer
# TLDR: Enumerate load balancers explicitly.
modules run enum_loadbalancer --load-balancers
```

<a id="enum-lockbox"></a>
### `enum_lockbox`

- **Service Group:** `Lockbox`
- **Example Resources:** Lockbox managed-access resources, approval templates.
- **Category:** `Enumeration`
- **Module Path:** `modules.lockbox.enumeration.enum_lockbox`
- **Author:** OCInferno
- **What It Does:** Enumerate Lockbox managed-access break-glass resources — reveals which sensitive resources have Oracle/partner break-glass access, the approval templates gating it, and maximum access durations.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--lockboxes` | Enumerate lockboxes | action=store_true |
| `--approval-templates` | Enumerate approval-templates | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_lockbox
# TLDR: Enumerate lockboxes and their approval templates.
modules run enum_lockbox --lockboxes --approval-templates
```

<a id="enum-management-agent"></a>
### `enum_management_agent`

- **Service Group:** `Management Agent`
- **Example Resources:** Management Agents, install keys.
- **Category:** `Enumeration`
- **Module Path:** `modules.management_agent.enumeration.enum_management_agent`
- **Author:** OCInferno
- **What It Does:** Enumerate Management Agents and install keys. Install keys are a lateral-movement primitive — an attacker who obtains one can enroll new agents to run commands on hosts under that key.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--agents` | Enumerate management agents | action=store_true |
| `--install-keys` | Enumerate management agent install keys | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_management_agent
# TLDR: Enumerate agents and install keys (install keys are lateral-movement primitives).
modules run enum_management_agent --agents --install-keys
```

<a id="enum-monitoring"></a>
### `enum_monitoring`

- **Service Group:** `Monitoring`
- **Example Resources:** OCI Monitoring alarms (metric queries, notification destinations, severity levels).
- **Category:** `Enumeration`
- **Module Path:** `modules.monitoring.enumeration.enum_monitoring`
- **Author:** OCInferno
- **What It Does:** Enumerate OCI Monitoring alarms including metric queries, notification destinations, and severity — maps blue-team detection coverage per compartment.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--alarms` | Enumerate alarms | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_monitoring
# TLDR: Enumerate alarms explicitly.
modules run enum_monitoring --alarms
```

<a id="enum-mysql"></a>
### `enum_mysql`

- **Service Group:** `MySQL`
- **Example Resources:** MySQL HeatWave DB systems.
- **Category:** `Enumeration`
- **Module Path:** `modules.mysql.enumeration.enum_mysql`
- **Author:** OCInferno
- **What It Does:** Enumerate MySQL HeatWave DB systems in a compartment, exposing endpoint hostnames, port configuration, and encryption/backup settings.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--db-systems` | Enumerate MySQL HeatWave DB systems | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_mysql
# TLDR: Enumerate MySQL DB systems explicitly.
modules run enum_mysql --db-systems
```

<a id="enum-network-load-balancers"></a>
### `enum_network_load_balancers`

- **Service Group:** `NetworkLoadBalancer`
- **Example Resources:** OCI Network Load Balancers (L3/L4 NLBs), listener configuration, backend sets.
- **Category:** `Enumeration`
- **Module Path:** `modules.networkloadbalancer.enumeration.enum_network_load_balancers`
- **Author:** OCInferno
- **What It Does:** Enumerate OCI Network Load Balancers (L3/L4). Use `--nlb-id` to scope to a single NLB by OCID instead of listing all in the compartment.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--network-load-balancers` | Enumerate network load balancers | action=store_true |
| `--nlb-id` | Get a specific NLB by OCID (instead of listing all in the compartment) |  |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_network_load_balancers
# TLDR: Enumerate all NLBs in the current compartment.
modules run enum_network_load_balancers --network-load-balancers
# TLDR: Get a specific NLB by OCID.
modules run enum_network_load_balancers --nlb-id COMPARTMENT_OCID
```

<a id="enum-nosql"></a>
### `enum_nosql`

- **Service Group:** `NoSQL`
- **Example Resources:** NoSQL Database tables (including DDL schema).
- **Category:** `Enumeration`
- **Module Path:** `modules.nosql.enumeration.enum_nosql`
- **Author:** OCInferno
- **What It Does:** Enumerate NoSQL Database tables including DDL schema in a compartment. Schema exposure reveals data structure useful for crafting targeted queries.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--tables` | Enumerate NoSQL tables | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_nosql
# TLDR: Enumerate NoSQL tables explicitly.
modules run enum_nosql --tables
```

<a id="enum-ocvp"></a>
### `enum_ocvp`

- **Service Group:** `VMware Solution`
- **Example Resources:** VMware Solution SDDCs, datastores, clusters (vCenter/NSX/ESXi FQDNs and versions).
- **Category:** `Enumeration`
- **Module Path:** `modules.ocvp.enumeration.enum_ocvp`
- **Author:** OCInferno
- **What It Does:** Enumerate VMware Solution SDDCs, datastores, and clusters — exposes self-managed vCenter/NSX/ESXi endpoints (FQDNs, software versions) that present a large lateral-movement surface.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--sddcs` | Enumerate SDDCs | action=store_true |
| `--datastores` | Enumerate datastores | action=store_true |
| `--clusters` | Enumerate clusters | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_ocvp
# TLDR: Enumerate all VMware Solution resource types.
modules run enum_ocvp --sddcs --datastores --clusters
```

<a id="enum-oda"></a>
### `enum_oda`

- **Service Group:** `Digital Assistant`
- **Example Resources:** Digital Assistant (ODA) instances, web-app/connector endpoints, identity-domain bindings.
- **Category:** `Enumeration`
- **Module Path:** `modules.oda.enumeration.enum_oda`
- **Author:** OCInferno
- **What It Does:** Enumerate Digital Assistant (ODA) instances — exposes web-app/connector endpoints and identity-domain bindings that front conversational AI channels.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--oda-instances` | Enumerate Digital Assistant instances | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_oda
# TLDR: Enumerate ODA instances explicitly.
modules run enum_oda --oda-instances
```

<a id="enum-opensearch"></a>
### `enum_opensearch`

- **Service Group:** `OpenSearch`
- **Example Resources:** OpenSearch clusters (OpenSearch/Dashboard FQDNs, private IPs, security mode, VCN/subnet, node sizing).
- **Category:** `Enumeration`
- **Module Path:** `modules.opensearch.enumeration.enum_opensearch`
- **Author:** OCInferno
- **What It Does:** Enumerate OpenSearch clusters including OpenSearch/Dashboard FQDNs, private IPs, security mode, subnet/VCN, and node/storage sizing. Clusters aggregate logs and application data and often have weak internal auth.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--opensearch-clusters` | Enumerate OpenSearch clusters | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_opensearch
# TLDR: Enumerate OpenSearch clusters explicitly.
modules run enum_opensearch --opensearch-clusters
```

<a id="enum-operator-access-control"></a>
### `enum_operator_access_control`

- **Service Group:** `Operator Access Control`
- **Example Resources:** Operator controls, operator control assignments, access requests (Oracle break-glass sessions into Exadata/DBaaS).
- **Category:** `Enumeration`
- **Module Path:** `modules.operator_access_control.enumeration.enum_operator_access_control`
- **Author:** OCInferno
- **What It Does:** Enumerate Operator Access Control resources — reveals Oracle break-glass policies, where they're applied, and active/pending operator sessions into Exadata/DBaaS.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--operator-controls` | Enumerate operator controls | action=store_true |
| `--assignments` | Enumerate operator control assignments | action=store_true |
| `--access-requests` | Enumerate access requests | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_operator_access_control
# TLDR: Enumerate operator controls and active access requests.
modules run enum_operator_access_control --operator-controls --access-requests
# TLDR: Enumerate all Operator Access Control resource types.
modules run enum_operator_access_control --operator-controls --assignments --access-requests
```

<a id="enum-os-management-hub"></a>
### `enum_os_management_hub`

- **Service Group:** `OS Management Hub`
- **Example Resources:** Managed instances (fleet of hosts), managed instance groups, scheduled jobs.
- **Category:** `Enumeration`
- **Module Path:** `modules.os_management_hub.enumeration.enum_os_management_hub`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate OS Management Hub managed instances, groups, and scheduled jobs — reveals a command-exec-at-scale surface where scheduled jobs can run commands across the managed fleet.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--managed-instances` | Enumerate managed instances (fleet of hosts you can run commands on) | action=store_true |
| `--managed-instance-groups` | Enumerate managed instance groups (fleet handles) | action=store_true |
| `--scheduled-jobs` | Enumerate scheduled jobs (command-exec-at-scale surface) | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_os_management_hub
# TLDR: Enumerate managed instances and scheduled jobs.
modules run enum_os_management_hub --managed-instances --scheduled-jobs
# TLDR: Enumerate all OS Management Hub resource types.
modules run enum_os_management_hub --managed-instances --managed-instance-groups --scheduled-jobs
```

<a id="enum-postgresql"></a>
### `enum_postgresql`

- **Service Group:** `PostgreSQL`
- **Example Resources:** PostgreSQL DB systems.
- **Category:** `Enumeration`
- **Module Path:** `modules.postgresql.enumeration.enum_postgresql`
- **Author:** OCInferno
- **What It Does:** Enumerate PostgreSQL DB systems in a compartment, exposing connection endpoint details, shape, and storage configuration.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--db-systems` | Enumerate PostgreSQL DB systems | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_postgresql
# TLDR: Enumerate PostgreSQL DB systems explicitly.
modules run enum_postgresql --db-systems
```

<a id="enum-queue"></a>
### `enum_queue`

- **Service Group:** `Queue`
- **Example Resources:** OCI Queue queues (data-plane message endpoints, retention/visibility settings, DLQ, encryption keys).
- **Category:** `Enumeration`
- **Module Path:** `modules.queue.enumeration.enum_queue`
- **Author:** OCInferno
- **What It Does:** Enumerate OCI Queue queues including data-plane message endpoints, retention/visibility settings, dead-letter queue (DLQ) configuration, and encryption key references — a read/inject message surface.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--queues` | Enumerate queues | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_queue
# TLDR: Enumerate queues explicitly.
modules run enum_queue --queues
```

<a id="enum-redis"></a>
### `enum_redis`

- **Service Group:** `Redis`
- **Example Resources:** OCI Cache (Redis) clusters (endpoints/FQDNs, node sizing, subnet, cluster mode).
- **Category:** `Enumeration`
- **Module Path:** `modules.redis.enumeration.enum_redis`
- **Author:** OCInferno
- **What It Does:** Enumerate OCI Cache (Redis) clusters including endpoints/FQDNs, node sizing, subnet, and cluster mode. Caches frequently hold session tokens, credentials, and PII — a high-value data-exfiltration surface.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--redis-clusters` | Enumerate Redis clusters | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_redis
# TLDR: Enumerate Redis clusters explicitly.
modules run enum_redis --redis-clusters
```

<a id="enum-regions"></a>
### `enum_regions`

- **Service Group:** `Identity`
- **Example Resources:** OCI region subscriptions (subscribed regions, home region flag).
- **Category:** `Enumeration`
- **Module Path:** `modules.identityclient.enumeration.enum_regions`
- **Author:** OCInferno
- **What It Does:** Enumerate and persist the tenancy's subscribed regions via `list_region_subscriptions`. Results are stored in the workspace-scoped `region_subscriptions` table and drive `enum_all --find-regions`/`--regions` for multi-region scans.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--cached` | Skip live discovery; reuse already-stored region list | flag |

**Example Module Commands**

```bash
# TLDR: Discover and persist subscribed regions (default behavior).
modules run enum_regions
# TLDR: Print stored regions without re-querying the API.
modules run enum_regions --cached
```

<a id="enum-resource-search"></a>
### `enum_resource_search`

- **Service Group:** `Resource Search`
- **Example Resources:** Tenancy-wide resource inventory (all resource types via OCI Search).
- **Category:** `Enumeration`
- **Module Path:** `modules.resource_search.enumeration.enum_resource_search`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate a tenancy-wide resource inventory via OCI Search. The result feeds `process_oracle_cloud_hound_data --from-inventory` for OpenGraph offline ingestion. Use `--out` to export the inventory as a JSON file.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--inventory` | Search ALL resources tenancy-wide (asset inventory) | action=store_true |
| `--query` | OCI structured search query (default: `query all resources`) |  |
| `--out` | Also export the inventory to a JSON file (consumable by `process_oracle_cloud_hound_data --from-inventory`) |  |

**Example Module Commands**

```bash
# TLDR: Run a full tenancy-wide resource inventory.
modules run enum_resource_search --inventory
# TLDR: Search with a custom query and export to a JSON file.
modules run enum_resource_search --inventory --query "query compute resources" --out /tmp/inventory.json
# TLDR: Export inventory for offline OpenGraph ingestion.
modules run enum_resource_search --inventory --out ./ocinferno_output/WORKSPACE_NAME/inventory.json
```

<a id="enum-service-connector"></a>
### `enum_service_connector`

- **Service Group:** `Service Connector Hub`
- **Example Resources:** Service Connector Hub connectors (source → task → target data pipelines).
- **Category:** `Enumeration`
- **Module Path:** `modules.service_connector.enumeration.enum_service_connector`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate Service Connector Hub connectors — source→task→target data pipelines that can exfiltrate data across services or trigger automated actions. Connector topology maps data flows and potential exfil paths.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--service-connectors` | Enumerate service connectors (source→task→target data pipelines) | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_service_connector
# TLDR: Enumerate service connectors explicitly.
modules run enum_service_connector --service-connectors
```

<a id="enum-streaming"></a>
### `enum_streaming`

- **Service Group:** `Streaming`
- **Example Resources:** OCI Streaming streams, stream pools (Kafka-compatible endpoints, encryption keys).
- **Category:** `Enumeration`
- **Module Path:** `modules.streaming.enumeration.enum_streaming`
- **Author:** OCInferno
- **What It Does:** Enumerate OCI Streaming streams and stream pools — exposes data-plane message endpoints, Kafka settings, and encryption key references. Streams are an interception/exfil surface.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--streams` | Enumerate streams | action=store_true |
| `--stream-pools` | Enumerate stream-pools | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_streaming
# TLDR: Enumerate streams and stream pools.
modules run enum_streaming --streams --stream-pools
```

<a id="enum-tenant-manager"></a>
### `enum_tenant_manager`

- **Service Group:** `Tenant Manager`
- **Example Resources:** Tenant Manager organizations, domains, sender/recipient invitations.
- **Category:** `Enumeration`
- **Module Path:** `modules.tenant_manager.enumeration.enum_tenant_manager`
- **Author:** OCInferno
- **What It Does:** Enumerate Tenant Manager organizations, domains, and cross-tenancy invitations — reveals linked tenancies and pending join invites for cross-tenancy trust-establishment footholds.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--organizations` | Enumerate organizations | action=store_true |
| `--domains` | Enumerate domains | action=store_true |
| `--sender-invitations` | Enumerate sender-invitations | action=store_true |
| `--recipient-invitations` | Enumerate recipient-invitations | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_tenant_manager
# TLDR: Enumerate organizations and cross-tenancy invitations.
modules run enum_tenant_manager --organizations --sender-invitations --recipient-invitations
# TLDR: Enumerate all Tenant Manager resource types.
modules run enum_tenant_manager --organizations --domains --sender-invitations --recipient-invitations
```

<a id="enum-visual-builder"></a>
### `enum_visual_builder`

- **Service Group:** `Visual Builder`
- **Example Resources:** Visual Builder instances (low-code app-hosting VMs, instance URLs, network endpoints).
- **Category:** `Enumeration`
- **Module Path:** `modules.visual_builder.enumeration.enum_visual_builder`
- **Author:** OCInferno
- **What It Does:** Enumerate Visual Builder instances — low-code app-hosting VMs exposing instance URLs and public/private network endpoints.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--vb-instances` | Enumerate Visual Builder instances | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_visual_builder
# TLDR: Enumerate Visual Builder instances explicitly.
modules run enum_visual_builder --vb-instances
```

<a id="enum-vulnerability-scanning"></a>
### `enum_vulnerability_scanning`

- **Service Group:** `Vulnerability Scanning`
- **Example Resources:** Host/container scan targets, host vulnerabilities, detected CVEs.
- **Category:** `Enumeration`
- **Module Path:** `modules.vulnerability_scanning.enumeration.enum_vulnerability_scanning`
- **Author:** OCInferno
- **What It Does:** Enumerate Vulnerability Scanning scan targets and detected vulnerabilities — reveals exploitable CVEs and exactly which hosts/container images are affected.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--host-scan-targets` | Enumerate host scan targets | action=store_true |
| `--container-scan-targets` | Enumerate container scan targets | action=store_true |
| `--host-vulnerabilities` | Enumerate host vulnerabilities | action=store_true |
| `--vulnerabilities` | Enumerate vulnerabilities | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_vulnerability_scanning
# TLDR: Enumerate scan targets and discovered vulnerabilities.
modules run enum_vulnerability_scanning --host-scan-targets --host-vulnerabilities
# TLDR: Enumerate all Vulnerability Scanning resource types.
modules run enum_vulnerability_scanning --host-scan-targets --container-scan-targets --host-vulnerabilities --vulnerabilities
```

<a id="enum-waas"></a>
### `enum_waas`

- **Service Group:** `WAAS`
- **Example Resources:** WAAS (legacy WAF/edge) policies, certificates, custom protection rules, HTTP redirects.
- **Category:** `Enumeration`
- **Module Path:** `modules.waas.enumeration.enum_waas`
- **Author:** OCInferno
- **What It Does:** Enumerate WAAS (legacy WAF/edge) policies, certificates, custom protection rules, and HTTP redirects. Policy origins reveal backend server addresses that can be hit directly to bypass the WAF.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--waas-policies` | Enumerate WAAS policies (exposes origin server addresses) | action=store_true |
| `--certificates` | Enumerate WAAS certificates | action=store_true |
| `--custom-protection-rules` | Enumerate WAAS custom protection rules | action=store_true |
| `--http-redirects` | Enumerate WAAS HTTP redirects | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_waas
# TLDR: Enumerate WAAS policies (reveals backend origin server addresses).
modules run enum_waas --waas-policies
# TLDR: Enumerate all WAAS resource types.
modules run enum_waas --waas-policies --certificates --custom-protection-rules --http-redirects
```

<a id="enum-waf"></a>
### `enum_waf`

- **Service Group:** `WAF`
- **Example Resources:** WAF web application firewalls, firewall policies (access-control and rate-limiting rules).
- **Category:** `Enumeration`
- **Module Path:** `modules.waf.enumeration.enum_waf`
- **Author:** OCInferno
- **What It Does:** Enumerate WAF web application firewalls and firewall policies including backend/LB bindings, actions, access-control, and rate-limiting rules. Policy rules reveal bypass conditions of value to both blue and red teams.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--web-app-firewalls` | Enumerate web-app-firewalls | action=store_true |
| `--firewall-policies` | Enumerate firewall-policies | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_waf
# TLDR: Enumerate WAF firewalls and their policies.
modules run enum_waf --web-app-firewalls --firewall-policies
```

<a id="enum-wlms"></a>
### `enum_wlms`

- **Service Group:** `WebLogic Management`
- **Example Resources:** WebLogic Management domains, managed instances.
- **Category:** `Enumeration`
- **Module Path:** `modules.wlms.enumeration.enum_wlms`
- **Author:** OCInferno
- **What It Does:** Enumerate WebLogic Management domains and managed instances. WebLogic middleware exposes admin consoles historically prone to remote code execution vulnerabilities.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--wls-domains` | Enumerate WebLogic domains | action=store_true |
| `--managed-instances` | Enumerate managed instances | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_wlms
# TLDR: Enumerate WebLogic domains and managed instances.
modules run enum_wlms --wls-domains --managed-instances
```

---

## Shared Flags (all enum modules)

Every enumeration module built on the `run_components` framework accepts these flags in addition to its own service-specific ones:

| Flag | Description |
| --- | --- |
| `--regions REGION [REGION ...]` | Override the OCI region for this module run. Pass one or more region identifiers (e.g. `--regions us-ashburn-1` or `--regions us-ashburn-1 eu-frankfurt-1`). When multiple regions are given, the module runs once per region. Defaults to the workspace's configured default region. |
| `--wide` | Print all columns in stdout tables (default shows a concise subset; full data is always saved to the database). |

> `--regions` on an individual enum module is independent of `enum_all --regions`. Use it to target a specific region for a single module run without changing the workspace default.

---

## Downloads Possible

Thirteen enumeration modules support `--download` (pass the flag directly, or trigger via
`enum_all --download <token>`). The table below lists what each module writes to disk.
See [Downloads to Disk](Downloads-to-Disk) for output-path layout and size-limiting options.

> **DevOps repositories (git clones) are not downloadable through `enum_devops`.**
> Pipeline parameter configs are, but actual source code requires the separate exploit
> module [`exploit_devops_repositories_download`](Exploit-Module-Reference#exploit-devops-repositories-download).

| Module | `enum_all` Token(s) | What's Downloaded |
| --- | --- | --- |
| [`enum_apigateway`](#user-content-enum-apigateway) | `api_content`, `api_specs`, `sdks` | **metadata**<br>• API content blobs<br>• Deployment specs<br>**content**<br>• SDK artifact archives (zip/tar) |
| [`enum_artifactregistry`](#user-content-enum-artifactregistry) | `artifacts` | **content**<br>• Generic artifact binaries (latest-per-path by default; `--all` for all versions) |
| [`enum_certificates`](#user-content-enum-certificates) | `certificate_bundles` | **content**<br>• PEM bundle: leaf cert + chain + private key (where export is permitted) |
| [`enum_container_instances`](#user-content-enum-container-instances) | `container_env` | **metadata**<br>• Env vars + command/args for every container in each instance |
| [`enum_core_compute`](#user-content-enum-core-compute) | `compute` | **metadata**<br>• Instance user-data / cloud-init<br>• Additional instance metadata<br>• Run-command history + per-execution output |
| [`enum_dataflow`](#user-content-enum-dataflow) | `dataflow_scripts` | **content**<br>• Application driver script<br>• Dependency bundle archive (resolves `oci://` URIs) |
| [`enum_datascience`](#user-content-enum-datascience) | `datascience_artifacts` | **content**<br>• Model artifact ZIPs<br>• Job artifact ZIPs |
| [`enum_devops`](#user-content-enum-devops) | `devops_pipeline_config` | **metadata**<br>• Build pipeline parameter configs<br>• Deploy pipeline parameter configs<br>• **Not** code repositories (see note above) |
| [`enum_functions`](#user-content-enum-functions) | `function_config` | **metadata**<br>• Application config JSON<br>• Per-function config JSON (developer-set env vars/settings) |
| [`enum_iot`](#user-content-enum-iot) | `iot_models`, `iot_instances` | **content**<br>• Digital twin model specs<br>• Digital twin instance content |
| [`enum_objectstorage`](#user-content-enum-objectstorage) | `buckets`, `objects`, `blobs`, `object_storage` | **content**<br>• Raw bytes of all enumerated objects (mirrors original bucket path hierarchy) |
| [`enum_resourcemanager`](#user-content-enum-resourcemanager) | `orm_jobs`, `orm_templates`, `orm_variables` | **metadata**<br>• Job logs + config ZIP + state<br>**content**<br>• Stack Terraform config ZIP + state JSON<br>• Template config ZIP + logo |
| [`enum_vault`](#user-content-enum-vault) | `vault_secrets` | **content**<br>• Plaintext secret values (requires permission to read secret bundles; equivalent to `--dump`) |

---

<a id="enum-apigateway"></a>
### `enum_apigateway`

- **Service Group:** `ApiGateway`
- **Example Resources:** Gateways, APIs, deployments, SDK artifacts.
- **Category:** `Enumeration`
- **Module Path:** `modules.apigateway.enumeration.enum_apigateway`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate API Gateway resources

**Get/Download Notes**

- `--download` is supported and downloads API content and deployment specifications.
- With `--curl-from-openapi`, downloaded OpenAPI content is used to generate curl templates.
- Default paths:
  - API content: `./ocinferno_output/<workspace>/downloads/api-gateway/<compartment_id>/api-content/<api_id>/api_content.<ext>`
  - Deployment spec: `./ocinferno_output/<workspace>/downloads/api-gateway/<compartment_id>/api-spec/<api_id>/deployment_spec.<ext>`
  - Curl templates (`--curl-from-openapi`): `./ocinferno_output/<workspace>/downloads/api-gateway/<compartment_id>/api-content/<api_id>/curl_requests.sh`

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--api-ids` | API OCID scope for SDK filtering (repeatable, CSV supported) | action=append |
| `--apis` | Enumerate APIs | action=store_true |
| `--base-url` | Optional base URL for generated curl templates |  |
| `--curl-from-openapi` | Generate curl templates from downloaded OpenAPI | action=store_true |
| `--deployments` | Enumerate deployments | action=store_true |
| `--gateway-ids` | Gateway OCID scope (repeatable, CSV supported) | action=append |
| `--gateways` | Enumerate gateways | action=store_true |
| `--sdk-id` | SDK OCID scope |  |
| `--sdks` | Enumerate SDKs | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_apigateway
# TLDR: Enumerate and download supported artifacts/content for this module.
modules run enum_apigateway --download
# TLDR: Enumerate and download supported artifacts/content for this module.
modules run enum_apigateway --gateway-ids <gateway_ocid> --download
# TLDR: Download artifacts and generate curl templates from OpenAPI content.
modules run enum_apigateway --download --curl-from-openapi --base-url https://example.org
```

<a id="enum-artifactregistry"></a>
### `enum_artifactregistry`

- **Service Group:** `ArtifactRegistry`
- **Example Resources:** Artifact repositories, generic artifacts (paths/versions), downloadable artifact payloads.
- **Category:** `Enumeration`
- **Module Path:** `modules.artifactregistry.enumeration.enum_artifactregistry`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate Artifact Registry resources

**Get/Download Notes**

- `--get` is supported for repository detail enrichment.
- `--download` is supported for generic artifact content retrieval.
- Default download paths:
  - `./ocinferno_output/<workspace>/downloads/artifactregistry/<compartment_id>/...`

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--all` | Download all versions | action=store_true |
| `--artifacts` | Enumerate artifacts | action=store_true |
| `--latest` | Download latest version per artifact path | action=store_true |
| `--out-dir` | Override download output directory |  |
| `--path` | Only include artifacts matching this artifact_path |  |
| `--repo-id` | Only enumerate artifacts in this repository OCID |  |
| `--repositories` | Enumerate repositories | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_artifactregistry
# TLDR: Enumerate and download supported artifacts/content for this module.
modules run enum_artifactregistry --repo-id <repo_ocid> --download --latest
# TLDR: Enumerate and download supported artifacts/content for this module.
modules run enum_artifactregistry --repo-id <repo_ocid> --download --all
```

<a id="enum-blockchain"></a>
### `enum_blockchain`

- **Service Group:** `Blockchain`
- **Example Resources:** Blockchain platforms, blockchain instances/related platform metadata.
- **Category:** `Enumeration`
- **Module Path:** `modules.blockchain.enumeration.enum_blockchain`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate OCI Blockchain resources

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--osns` | Enumerate blockchain orderer service nodes | action=store_true |
| `--patches` | Enumerate blockchain platform patches | action=store_true |
| `--peers` | Enumerate blockchain peers | action=store_true |
| `--platform-ids` | Blockchain platform OCID scope (repeatable, CSV supported) | action=append |
| `--platforms` | Enumerate blockchain platforms | action=store_true |
| `--work-requests` | Enumerate blockchain work requests | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_blockchain
# TLDR: Run a targeted scenario using the provided filters/options.
modules run enum_blockchain --platform-ids <platform_ocid_1>,<platform_ocid_2>
```

<a id="enum-certificates"></a>
### `enum_certificates`

- **Service Group:** `Certificates`
- **Example Resources:** Certificates, certificate authorities, CA bundles, certificate PEM material.
- **Category:** `Enumeration`
- **Module Path:** `modules.certificates.enumeration.enum_certificates`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate Certificates resources (certificates, certificate authorities, CA bundles)

**Get/Download Notes**

- `--download` is supported and exports PEM bundles (leaf cert + chain + private key where the certificate association permits export).
- Default download path: `./ocinferno_output/<workspace>/downloads/certificates/<compartment_id>/certificate-bundles/<certificate_id>/bundle.pem`

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--certificates` | Enumerate certificates | action=store_true |
| `--certificate-authorities` | Enumerate certificate authorities | action=store_true |
| `--ca-bundles` | Enumerate CA bundles | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_certificates
# TLDR: Enumerate and download certificate PEM bundles.
modules run enum_certificates --certificates --download
```

<a id="enum-cloudguard"></a>
### `enum_cloudguard`

- **Service Group:** `CloudGuard`
- **Example Resources:** Cloud Guard targets, detector recipes, responder recipes, managed lists.
- **Category:** `Enumeration`
- **Module Path:** `modules.cloudguard.enumeration.enum_cloudguard`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate Cloud Guard resources

**Get/Download Notes**

- `--get` is supported for target detail enrichment.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--data-sources` | Enumerate data-sources | action=store_true |
| `--detector-recipes` | Enumerate detector-recipes | action=store_true |
| `--managed-lists` | Enumerate managed-lists | action=store_true |
| `--problems` | Enumerate problems | action=store_true |
| `--recommendations` | Enumerate recommendations | action=store_true |
| `--responder-recipes` | Enumerate responder-recipes | action=store_true |
| `--security-policies` | Enumerate security-policies | action=store_true |
| `--security-recipes` | Enumerate security-recipes | action=store_true |
| `--security-zones` | Enumerate security-zones | action=store_true |
| `--targets` | Enumerate targets | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_cloudguard
# TLDR: Enumerate with GET/detail enrichment where supported.
modules run enum_cloudguard --targets --get
```

<a id="enum-comp"></a>
### `enum_comp`

- **Service Group:** `IdentityClient`
- **Example Resources:** Tenancy root compartment, child compartments, compartment hierarchy metadata.
- **Category:** `Enumeration`
- **Module Path:** `modules.identityclient.enumeration.enum_comp`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate OCI compartments

**Get/Download Notes**

- Use explicit `--get-root`, `--get-root-only`, and `--get-all-comps` for GetCompartment behavior.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--get-all-comps` | Run GetCompartment on root and on every discovered compartment from list calls. Useful when you want full GetCompartment metadata across the discovered set. | action=store_true |
| `--get-root` | Run GetCompartment on root, then run list calls according to recursive mode. | action=store_true |
| `--get-root-only` | Only run GetCompartment on current/root compartment. Do not run ListCompartments. | action=store_true |
| `--lifecycle` | Compartment lifecycle state filter (default: ACTIVE). | choices=ACTIVE, INACTIVE, ALL; default=ACTIVE |
| `--recursive` | Recursively enumerate sub-compartments. - Tenancy root: uses ListCompartments(subtree=True) - Non-tenancy root: walks recursively via repeated ListCompartments(subtree=False) | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_comp
# TLDR: Run targeted enumeration.
modules run enum_comp --recursive
# TLDR: Enumerate with GET/detail enrichment where supported.
modules run enum_comp --get-root-only
# TLDR: Enumerate with GET/detail enrichment where supported.
modules run enum_comp --get-all-comps --recursive
```

<a id="enum-container-instances"></a>
### `enum_container_instances`

- **Service Group:** `ContainerInstances`
- **Example Resources:** Container instances, container instance shapes/config metadata.
- **Category:** `Enumeration`
- **Module Path:** `modules.containerinstances.enumeration.enum_container_instances`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate OCI Container Instances

**Get/Download Notes**

- `--get` is supported for container instance detail enrichment.

**Supported Flags**

- No module-specific flags discovered from parser definitions.

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_container_instances
# TLDR: Run targeted enumeration.
modules run enum_container_instances --cids <compartment_ocid>
```

<a id="enum-containerregistry"></a>
### `enum_containerregistry`

- **Service Group:** `ContainerRegistry`
- **Example Resources:** Container repositories, image/tag metadata (Container Registry).
- **Category:** `Enumeration`
- **Module Path:** `modules.containerregistry.enumeration.enum_containerregistry`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate Container Registry resources

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--images` | Enumerate container images | action=store_true |
| `--repo-id` | Only enumerate images in this container repository OCID |  |
| `--repositories` | Enumerate container repositories | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_containerregistry
# TLDR: Run module with default behavior and current scope.
modules run enum_containerregistry
```

<a id="enum-core-block-storage"></a>
### `enum_core_block_storage`

- **Service Group:** `Core`
- **Example Resources:** Block volumes, boot volumes, volume backups, boot volume backups.
- **Category:** `Enumeration`
- **Module Path:** `modules.core.enumeration.enum_core_block_storage`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate OCI Core Block Storage resources

**Get/Download Notes**

- `--get` is supported for block/boot volume detail enrichment.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--availability-domain` | Availability domain (used for boot volumes) |  |
| `--boot-volume-backups` | Enumerate boot volume backups | action=store_true |
| `--boot-volumes` | Enumerate boot volumes | action=store_true |
| `--volume-backups` | Enumerate volume backups | action=store_true |
| `--volumes` | Enumerate block volumes | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_core_block_storage
# TLDR: Enumerate with GET/detail enrichment where supported.
modules run enum_core_block_storage --volumes --volume-backups --get
# TLDR: Run a targeted scenario using the provided filters/options.
modules run enum_core_block_storage --boot-volumes --boot-volume-backups --availability-domain <ad_name>
```

<a id="enum-core-compute"></a>
### `enum_core_compute`

- **Service Group:** `Core`
- **Example Resources:** Compute instances, images, instance pools/configs, instance-agent commands/plugins.
- **Category:** `Enumeration`
- **Module Path:** `modules.core.enumeration.enum_core_compute`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate OCI Core Compute resources (instances/images/compute management + instance-agent plugins)

**Get/Download Notes**

- `--get` is supported for compute detail enrichment.
- `--download` is supported for instance metadata/cloud-init and instance-agent command artifacts.
- Default download paths:
  - `./ocinferno_output/<workspace>/downloads/compute/<compartment_id>/...`

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--cluster-networks` | Enumerate cluster networks | action=store_true |
| `--compute-clusters` | Enumerate compute clusters | action=store_true |
| `--images` | Enumerate compute images | action=store_true |
| `--instance-agent-command-executions` | Enumerate per-instance execution/status rows (use when you want execution-history artifacts) | action=store_true |
| `--instance-agent-commands` | Enumerate instance-agent commands; with --get/--download also pulls status/output and writes merged per-instance command files | action=store_true |
| `--instance-agent-plugins` | Enumerate compute instance-agent plugin status per instance | action=store_true |
| `--instance-configs` | Enumerate instance configurations | action=store_true |
| `--instance-pools` | Enumerate instance pools | action=store_true |
| `--instances` | Enumerate compute instances | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run targeted enumeration.
modules run enum_core_compute --instances --images
# TLDR: Enumerate and download supported artifacts/content for this module.
modules run enum_core_compute --instances --get --download
# TLDR: Enumerate and download supported artifacts/content for this module.
modules run enum_core_compute --instances --instance-agent-commands --instance-agent-command-executions --download
```

<a id="enum-core-network"></a>
### `enum_core_network`

- **Service Group:** `Core`
- **Example Resources:** VCNs, subnets, route tables/security lists, gateways (IGW/NAT/SGW), DRGs/attachments.
- **Category:** `Enumeration`
- **Module Path:** `modules.core.enumeration.enum_core_network`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate OCI Core Networking resources

**Get/Download Notes**

- `--get` is supported for network resource detail enrichment.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--dhcp-options` | Enumerate DHCP options | action=store_true |
| `--drg-attachments` | Enumerate DRG attachments | action=store_true |
| `--drg-id` | Filter by DRG OCID (used by DRG attachments) |  |
| `--drgs` | Enumerate DRGs | action=store_true |
| `--internet-gateways` | Enumerate internet gateways | action=store_true |
| `--nat-gateways` | Enumerate NAT gateways | action=store_true |
| `--nsgs` | Enumerate network security groups | action=store_true; dest=network_security_groups |
| `--route-tables` | Enumerate route tables | action=store_true |
| `--security-lists` | Enumerate security lists | action=store_true |
| `--service-gateways` | Enumerate service gateways | action=store_true |
| `--subnets` | Enumerate subnets | action=store_true |
| `--vcn-id` | Filter by VCN OCID (used by VCN-scoped resources) |  |
| `--vcns` | Enumerate VCNs | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run targeted enumeration.
modules run enum_core_network --vcns --subnets --route-tables
# TLDR: Run a targeted scenario using the provided filters/options.
modules run enum_core_network --nsgs --security-lists --internet-gateways --nat-gateways
# TLDR: Enumerate with GET/detail enrichment where supported.
modules run enum_core_network --drgs --drg-attachments --drg-id <drg_ocid> --get
```

<a id="enum-databases"></a>
### `enum_databases`

- **Service Group:** `Databases`
- **Example Resources:** Database systems/clusters (service-specific), nodes, attached users.
- **Category:** `Enumeration`
- **Module Path:** `modules.databases.enumeration.enum_databases`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate Database resources

**Get/Download Notes**

- `--get` is supported for database resource detail enrichment.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--autonomous-databases` | Enumerate Autonomous Databases (ADB) | action=store_true |
| `--db-systems` | Enumerate Base Database DB Systems (VM/BM/Exadata) | action=store_true |
| `--cache-clusters` | Enumerate cache-clusters | action=store_true |
| `--cache-users` | Enumerate cache-users | action=store_true |
| `--mysql` | Enumerate mysql | action=store_true |
| `--postgres` | Enumerate postgres | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_databases
# TLDR: Run targeted enumeration.
modules run enum_databases --autonomous-databases --db-systems
```

<a id="enum-dataflow"></a>
### `enum_dataflow`

- **Service Group:** `DataFlow`
- **Example Resources:** Data Flow applications, runs, logs/work requests (service metadata).
- **Category:** `Enumeration`
- **Module Path:** `modules.dataflow.enumeration.enum_dataflow`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate OCI Data Flow resources

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--applications` | Enumerate Data Flow applications | action=store_true |
| `--pools` | Enumerate Data Flow pools | action=store_true |
| `--private-endpoints` | Enumerate Data Flow private endpoints | action=store_true |
| `--runs` | Enumerate Data Flow runs | action=store_true |
| `--sql-endpoints` | Enumerate Data Flow SQL endpoints | action=store_true |
| `--work-requests` | Enumerate Data Flow work requests | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_dataflow
# TLDR: Run module with default behavior and current scope.
modules run enum_dataflow
```

<a id="enum-datascience"></a>
### `enum_datascience`

- **Service Group:** `DataScience`
- **Example Resources:** Data Science projects, notebook sessions, work requests/jobs.
- **Category:** `Enumeration`
- **Module Path:** `modules.datascience.enumeration.enum_datascience`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate OCI Data Science resources

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--job-runs` | Enumerate job runs | action=store_true |
| `--jobs` | Enumerate jobs | action=store_true |
| `--ml-applications` | Enumerate ML applications | action=store_true |
| `--model-deployments` | Enumerate model deployments | action=store_true |
| `--model-groups` | Enumerate model groups | action=store_true |
| `--model-version-sets` | Enumerate model version sets | action=store_true |
| `--models` | Enumerate models | action=store_true |
| `--notebook-sessions` | Enumerate notebook sessions | action=store_true |
| `--pipeline-runs` | Enumerate pipeline runs | action=store_true |
| `--pipelines` | Enumerate pipelines | action=store_true |
| `--private-endpoints` | Enumerate Data Science private endpoints | action=store_true |
| `--projects` | Enumerate projects | action=store_true |
| `--schedules` | Enumerate schedules | action=store_true |
| `--work-requests` | Enumerate work requests | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_datascience
# TLDR: Run module with default behavior and current scope.
modules run enum_datascience
```

<a id="enum-desktops"></a>
### `enum_desktops`

- **Service Group:** `Desktops`
- **Example Resources:** Desktop pools, desktop-related lifecycle metadata.
- **Category:** `Enumeration`
- **Module Path:** `modules.desktops.enumeration.enum_desktops`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate OCI Desktops resources

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--desktops` | Enumerate desktops | action=store_true |
| `--pool-desktops` | Enumerate desktops within pools | action=store_true |
| `--pool-ids` | Desktop pool OCID scope (repeatable, CSV supported) | action=append |
| `--pool-volumes` | Enumerate desktop pool volumes | action=store_true |
| `--pools` | Enumerate desktop pools | action=store_true |
| `--work-requests` | Enumerate desktop service work requests | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_desktops
# TLDR: Run a targeted scenario using the provided filters/options.
modules run enum_desktops --pool-ids <desktop_pool_ocid>
```

<a id="enum-devops"></a>
### `enum_devops`

- **Service Group:** `DevOps`
- **Example Resources:** DevOps projects, repositories/connections, build/deploy pipeline metadata.
- **Category:** `Enumeration`
- **Module Path:** `modules.devops.enumeration.enum_devops`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate DevOps resources

**Get/Download Notes**

- `--get` is supported for project detail enrichment.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--build-pipelines` | Enumerate build-pipelines | action=store_true |
| `--connections` | Enumerate connections | action=store_true |
| `--deploy-pipelines` | Enumerate deploy-pipelines | action=store_true |
| `--project-id` | Only enumerate deploy pipelines for this DevOps Project OCID |  |
| `--projects` | Enumerate projects | action=store_true |
| `--repositories` | Enumerate repositories | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_devops
# TLDR: Run targeted enumeration.
modules run enum_devops --project-id <project_ocid>
```

<a id="enum-dns"></a>
### `enum_dns`

- **Service Group:** `DNS`
- **Example Resources:** DNS zones, zone records, resolvers/endpoints.
- **Category:** `Enumeration`
- **Module Path:** `modules.dns.enumeration.enum_dns`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate DNS resources

**Get/Download Notes**

- `--get` is supported for zone detail enrichment.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--private-resolvers` | Enumerate private-resolvers | action=store_true |
| `--zone-records` | Enumerate zone-records | action=store_true |
| `--zones` | Enumerate zones | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_dns
# TLDR: Run targeted enumeration.
modules run enum_dns --zones --zone-records
# TLDR: Run targeted enumeration against explicit compartments.
modules run enum_dns --cids <compartment_ocid>
```

<a id="enum-email"></a>
### `enum_email`

- **Service Group:** `EmailDelivery`
- **Example Resources:** Email domains, approved senders, DKIM/SPF records, suppressions/return paths.
- **Category:** `Enumeration`
- **Module Path:** `modules.email.enumeration.enum_email`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate OCI Email Delivery resources (senders, domains, DKIM/SPF records, return paths, suppressions, submit-endpoint configuration)

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--dkims` | Enumerate DKIM records for domains | action=store_true |
| `--domains` | Enumerate email domains | action=store_true |
| `--email-configuration` | Fetch email configuration (submit endpoints) | action=store_true |
| `--return-paths` | Enumerate email return paths | action=store_true |
| `--senders` | Enumerate email senders | action=store_true |
| `--spfs` | Enumerate SPF records for domains | action=store_true |
| `--suppressions` | Enumerate suppressions | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run targeted enumeration.
modules run enum_email --domains --senders
# TLDR: Run a targeted scenario using the provided filters/options.
modules run enum_email --domains --dkims --spfs --return-paths
# TLDR: Run a targeted scenario using the provided filters/options.
modules run enum_email --suppressions
```

<a id="enum-filestorage"></a>
### `enum_filestorage`

- **Service Group:** `FileStorage`
- **Example Resources:** File systems, mount targets, export sets/exports, snapshots.
- **Category:** `Enumeration`
- **Module Path:** `modules.filestorage.enumeration.enum_filestorage`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate File Storage resources

**Get Notes**

- `--get` is supported as pass-through enrichment for selected components.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--debug` | Debug logging | action=store_true |
| `--export-set-id` | Only enumerate exports for this Export Set OCID |  |
| `--export-sets` | Enumerate export-sets | action=store_true |
| `--exports` | Enumerate exports | action=store_true |
| `--file-system-id` | Only enumerate snapshots for this File System OCID |  |
| `--file-systems` | Enumerate file-systems | action=store_true |
| `--limit` | Limit results (0 = no limit) |  |
| `--mount-targets` | Enumerate mount-targets | action=store_true |
| `--snapshots` | Enumerate snapshots | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run targeted enumeration.
modules run enum_filestorage --file-systems --mount-targets
# TLDR: Enumerate with GET/detail enrichment where supported.
modules run enum_filestorage --export-sets --exports --snapshots --get
```

<a id="enum-functions"></a>
### `enum_functions`

- **Service Group:** `Functions`
- **Example Resources:** Functions applications, functions, related invocation metadata.
- **Category:** `Enumeration`
- **Module Path:** `modules.functions.enumeration.enum_functions`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate Functions resources

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--app-ids` | Functions application OCIDs scope (repeatable, comma-separated supported). | action=append |
| `--apps` | Enumerate function applications | action=store_true |
| `--functions` | Enumerate functions | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_functions
# TLDR: Run module with default behavior and current scope.
modules run enum_functions
```

<a id="enum-identity"></a>
### `enum_identity`

- **Service Group:** `IdentityClient`
- **Example Resources:** Identity domains, users/groups/dynamic groups, IAM policies, app roles, grants, credentials, sign-on policies, policy rules, network perimeters.
- **Category:** `Enumeration`
- **Module Path:** `modules.identityclient.enumeration.enum_identity`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate Identity (IAM + IDD) resources

**Get/Download Notes**

- `--get` is not registered by this module (`parse_wrapper_args(..., include_get=False)`) --
  passing it is silently ignored, it has no effect.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--list-domains` | Enumerate identity domains | action=store_true |
| `--iam` | Enumerate classic IAM policies | action=store_true |
| `--principals` | Enumerate principals (users/groups/dynamic groups/memberships) | action=store_true |
| `--idd-apps` | Enumerate identity domain applications | action=store_true |
| `--idd-app-roles` | Enumerate identity domain app roles | action=store_true |
| `--idd-api-keys` | Enumerate identity domain API keys | action=store_true |
| `--idd-auth-tokens` | Enumerate identity domain auth tokens | action=store_true |
| `--idd-customer-secret-keys` | Enumerate identity domain Customer Secret Keys (S3-compatible, non-expiring access keys) | action=store_true |
| `--idd-db-credentials` | Enumerate identity domain per-user database credentials (database passwords) | action=store_true |
| `--idd-smtp-credentials` | Enumerate identity domain per-user SMTP credentials | action=store_true |
| `--idd-identity-providers` | Enumerate identity domain external Identity Providers (inbound SAML/OIDC user-SSO federation) | action=store_true |
| `--idd-identity-propagation-trusts` | Enumerate identity domain Identity Propagation Trusts (workload OIDC/JWT token exchange, e.g. GitHub Actions). Flags trusts with no `client_claim_values` restriction. | action=store_true |
| `--idd-grants` | Enumerate identity domain grants | action=store_true |
| `--idd-password-policies` | Enumerate identity domain password policies | action=store_true |
| `--idd-mfa-settings` | Enumerate identity domain MFA / authentication factor settings | action=store_true |
| `--idd-sign-on-policies` | Enumerate identity domain sign-on policies (which domains/users are required to MFA, session duration, network perimeter restrictions) | action=store_true |
| `--idd-rules` | Enumerate identity domain policy rules — the actual conditions and actions (effect, allowed factors, 2FA frequency) referenced by sign-on policies | action=store_true |
| `--idd-network-perimeters` | Enumerate identity domain network perimeters (named IP allowlists referenced by sign-on policy rules) | action=store_true |
| `--idd`, `--idd-only` | (principals) Enumerate IDD principals only | action=store_true |
| `--classic`, `--classic-only` | (principals) Enumerate classic principals only | action=store_true |
| `--users` / `--groups` / `--dynamic-groups` / `--memberships` | (principals) Include these principal kinds | action=store_true |
| `--domain-filter <substring>` | (principals) Filter IDD domains by substring | string |
| `--domain-urls <url> [url ...]` | One or more Identity Domain endpoint URLs to use when no domains are cached in the DB. | nargs=+ |
| `--save-domains` | Persist `--domain-urls` to the workspace DB so future runs find the domain(s) automatically without needing to pass `--domain-urls` again. | action=store_true |

**Example Module Commands**

```bash
# List identity domains
modules run enum_identity --list-domains

# Enumerate all principals (users, groups, dynamic groups, memberships)
modules run enum_identity --principals --users --groups --dynamic-groups --memberships

# IDD principals only, filtered to the Default domain
modules run enum_identity --principals --domain-filter Default --idd-only

# Classic IAM principals only
modules run enum_identity --principals --classic-only

# Supply IDD endpoints manually for this run only
modules run enum_identity --domain-urls https://idcs-xxxx.identity.oraclecloud.com

# Supply IDD endpoints and save them to the DB for future runs
modules run enum_identity --domain-urls https://idcs-xxxx.identity.oraclecloud.com --save-domains

# Enumerate sign-on policies, their rules, and network perimeters
modules run enum_identity --idd-sign-on-policies --idd-rules --idd-network-perimeters

# Full IDD credential/policy sweep
modules run enum_identity --idd-api-keys --idd-auth-tokens --idd-customer-secret-keys --idd-db-credentials --idd-smtp-credentials --idd-password-policies --idd-mfa-settings --idd-sign-on-policies --idd-rules --idd-network-perimeters
```

<a id="enum-iot"></a>
### `enum_iot`

- **Service Group:** `IoT`
- **Example Resources:** IoT domains, digital twin models, digital twin instances/content.
- **Category:** `Enumeration`
- **Module Path:** `modules.iot.enumeration.enum_iot`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate IoT resources

**Get/Download Notes**

- `--get` is supported for IoT domain detail enrichment.
- `--download` is supported for Digital Twin model/instance artifacts.
- Default download paths:
  - `./ocinferno_output/<workspace>/downloads/iot/<compartment_id>/...`

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--digital-twin-adapters` | Enumerate digital-twin-adapters | action=store_true |
| `--digital-twin-instances` | Enumerate digital-twin-instances | action=store_true |
| `--digital-twin-models` | Enumerate digital-twin-models | action=store_true |
| `--digital-twin-relationships` | Enumerate digital-twin-relationships | action=store_true |
| `--domain-groups` | Enumerate domain-groups | action=store_true |
| `--domain-id` | Domain ID filter for digital twin resources |  |
| `--domains` | Enumerate domains | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_iot
# TLDR: Enumerate and download supported artifacts/content for this module.
modules run enum_iot --domain-id <iot_domain_ocid> --download
# TLDR: Run targeted enumeration.
modules run enum_iot --domain-id <iot_domain_ocid>
```

<a id="enum-kubernetes"></a>
### `enum_kubernetes`

- **Service Group:** `Kubernetes`
- **Example Resources:** OKE clusters, node pools/virtual node pools, optional virtual nodes.
- **Category:** `Enumeration`
- **Module Path:** `modules.kubernetes.enumeration.enum_kubernetes`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate Kubernetes resources

**Get/Download Notes**

- `--get` is supported for cluster detail enrichment.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--clusters` | Enumerate clusters | action=store_true |
| `--debug` | Debug logging | action=store_true |
| `--list-nodes` | Also list virtual nodes for virtual node pools | action=store_true |
| `--node-pools` | Enumerate node-pools | action=store_true |
| `--save-nodes` | When used with --list-nodes, also save virtual nodes | action=store_true |
| `--virtual-node-pools` | Enumerate virtual-node-pools | action=store_true |
| `--vnp-ids` | Virtual node pool OCIDs (repeatable, comma-separated supported). | action=append |

**Example Module Commands**

```bash
# TLDR: Run targeted enumeration.
modules run enum_kubernetes --clusters
# TLDR: Enumerate with GET/detail enrichment where supported.
modules run enum_kubernetes --clusters --get
# TLDR: Run a targeted scenario using the provided filters/options.
modules run enum_kubernetes --virtual-node-pools --vnp-ids <vnp_ocid_1>,<vnp_ocid_2> --list-nodes
```

<a id="enum-logs"></a>
### `enum_logs`

- **Service Group:** `Logging`
- **Example Resources:** Log groups, logs, logging configuration metadata.
- **Category:** `Enumeration`
- **Module Path:** `modules.logging.enumeration.enum_logs`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate OCI Logging resources (log groups and logs)

**Get/Download Notes**

- `--get` is supported for log-group/log detail enrichment.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--logs` | List logs for each log group | action=store_true |
| `--download` | Download log content (entries/stdout) via the Logging Search API. Implies `--logs`. | action=store_true |
| `--hours N` | Lookback window for `--download` (default 24) | int |
| `--start-time`, `--end-time` | Absolute ISO8601 window (overrides `--hours`) | str |
| `--log-type TYPE` | Only download logs of this type (e.g. `CUSTOM` for app/workload stdout, `SERVICE` for OCI service logs) | str |
| `--log-group-name SUBSTR` | Only enumerate/download logs from groups whose name contains SUBSTR | str |
| `--search TEXT` | Only keep entries whose text contains TEXT (case-insensitive) | str |
| `--cred-hunt` | Preset `--search` for common credential keywords (password, secret, token, api_key, private_key, …) | action=store_true |
| `--download-timeout SECS` | Per-log wall-clock cap (0 = unlimited) | int |

**Example Module Commands**

```bash
# TLDR: Run targeted enumeration.
modules run enum_logs --logs
# TLDR: Download user-supplied (CUSTOM) log content from the last 72h.
modules run enum_logs --download --log-type CUSTOM --hours 72
# TLDR: Credential-hunt — keep only entries matching cred keywords.
modules run enum_logs --download --cred-hunt --hours 48
```

<a id="enum-managedkafka"></a>
### `enum_managedkafka`

- **Service Group:** `ManagedKafka`
- **Example Resources:** Managed Kafka clusters, topics/config metadata, service work requests.
- **Category:** `Enumeration`
- **Module Path:** `modules.managedkafka.enumeration.enum_managedkafka`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate Managed Kafka resources

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--cluster-config-ids` | Kafka Cluster Config OCIDs scope (repeatable, comma-separated supported). | action=append |
| `--cluster-config-versions` | Enumerate kafka cluster config versions | action=store_true |
| `--cluster-configs` | Enumerate kafka cluster configs | action=store_true |
| `--cluster-ids` | Kafka Cluster OCIDs (repeatable, comma-separated supported). | action=append |
| `--clusters` | Enumerate kafka clusters | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_managedkafka
# TLDR: Run module with default behavior and current scope.
modules run enum_managedkafka
```

<a id="enum-networkfirewall"></a>
### `enum_networkfirewall`

- **Service Group:** `NetworkFirewall`
- **Example Resources:** Network firewall resources, firewall policies/rule stacks, endpoints.
- **Category:** `Enumeration`
- **Module Path:** `modules.networkfirewall.enumeration.enum_networkfirewall`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate Network Firewall resources

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--firewall-id` | Get a specific Network Firewall by OCID |  |
| `--firewalls` | Enumerate network firewalls | action=store_true |
| `--policies` | Enumerate network firewall policies | action=store_true |
| `--policy-ids` | Network Firewall Policy OCIDs (repeatable, comma-separated supported). | action=append |
| `--security-rules` | Enumerate network firewall security rules | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_networkfirewall
# TLDR: Run module with default behavior and current scope.
modules run enum_networkfirewall
```

<a id="enum-notifications"></a>
### `enum_notifications`

- **Service Group:** `Notifications`
- **Example Resources:** Notification topics, subscriptions, protocol endpoint metadata.
- **Category:** `Enumeration`
- **Module Path:** `modules.notifications.enumeration.enum_notifications`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate Notifications resources

**Get Notes**

- `--get` is supported as pass-through enrichment for selected components.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--subscriptions` | Enumerate subscriptions | action=store_true |
| `--topic-id` | Filter subscriptions to a specific topic OCID |  |
| `--topics` | Enumerate topics | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run targeted enumeration.
modules run enum_notifications --topics --subscriptions
# TLDR: Enumerate with GET/detail enrichment where supported.
modules run enum_notifications --topics --get
```

<a id="enum-objectstorage"></a>
### `enum_objectstorage`

- **Service Group:** `ObjectStorage`
- **Example Resources:** Namespaces, buckets, objects/blobs, object metadata/content.
- **Category:** `Enumeration`
- **Module Path:** `modules.objectstorage.enumeration.enum_objectstorage`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate Object Storage resources

**Get/Download Notes**

- `--get` is supported for namespace metadata enrichment (`--get-meta` also available).
- `--download` is supported for matching object content retrieval.
- Default download paths:
  - `./ocinferno_output/<workspace>/downloads/objectstorage/<compartment_id>/<namespace>/<bucket>/<object_path...>`

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--buckets` | Enumerate buckets | action=store_true |
| `--pars` | Enumerate pre-authenticated requests (PARs) per bucket | action=store_true |
| `--download-timeout <seconds>` | Per-bucket download wall-clock cap (0 = unlimited) | type=int; default=0 |
| `--limit` | Limit matching objects per bucket (0 = no limit) |  |
| `--max-bytes` | Only include objects <= this size |  |
| `--min-bytes` | Only include objects >= this size |  |
| `--name-regex` | Only include objects whose name matches this regex |  |
| `--namespaces` | Enumerate namespaces | action=store_true |
| `--newer-than` | Only include objects created on/after this ISO datetime |  |
| `--object-buckets` | Bucket scope for objects (repeatable, CSV supported) | action=append |
| `--object-namespaces` | Namespace scope for buckets/objects (repeatable, CSV supported) | action=append |
| `--objects` | Enumerate objects | action=store_true |
| `--older-than` | Only include objects created on/before this ISO datetime |  |
| `--prefix` | Only include objects whose name starts with this prefix |  |
| `--sse-c-key-b64` | Base64-encoded AES-256 key for SSE-C objects |  |
| `--threads` | Download thread count (reserved) | default=8 |

**Example Module Commands**

```bash
# TLDR: Run targeted enumeration.
modules run enum_objectstorage --namespaces --buckets
# TLDR: Enumerate and download supported artifacts/content for this module.
modules run enum_objectstorage --namespaces --buckets --prefix logs/ --download --threads 8
# TLDR: Enumerate and download supported artifacts/content for this module.
modules run enum_objectstorage --name-regex '.*\\.zip$' --max-bytes 50000000 --download
```

<a id="enum-resource-schedules"></a>
### `enum_resource_schedules`

- **Service Group:** `ResourceScheduler`
- **Example Resources:** Resource Scheduler schedules, schedule state/details.
- **Category:** `Enumeration`
- **Module Path:** `modules.resourcescheduler.enumeration.enum_resource_schedules`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate OCI Resource Scheduler schedules

**Get/Download Notes**

- `--get` is supported for schedule detail enrichment.

**Supported Flags**

- No module-specific flags discovered from parser definitions.

**Example Module Commands**

```bash
# TLDR: Run module with default scope.
modules run enum_resource_schedules
# TLDR: Enumerate with GET/detail enrichment where supported.
modules run enum_resource_schedules --get
```

<a id="enum-resourcemanager"></a>
### `enum_resourcemanager`

- **Service Group:** `ResourceManager`
- **Example Resources:** Resource Manager stacks, jobs/runs, templates, job artifacts.
- **Category:** `Enumeration`
- **Module Path:** `modules.resourcemanager.enumeration.enum_resourcemanager`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate Resource Manager resources

**Get/Download Notes**

- `--get` is supported for stack detail enrichment.
- `--download` is supported for stack/job/template artifact retrieval.
- Default download paths:
  - `./ocinferno_output/<workspace>/downloads/resource-manager/<compartment_id>/...`

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--config-source-providers` | Enumerate config-source-providers | action=store_true |
| `--jobs` | Enumerate jobs | action=store_true |
| `--private-endpoints` | Enumerate private-endpoints | action=store_true |
| `--stacks` | Enumerate stacks | action=store_true |
| `--template-category-id` | Filter templates by template category |  |
| `--template-id` | Get a specific template by OCID |  |
| `--templates` | Enumerate templates | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run targeted enumeration.
modules run enum_resourcemanager --stacks
# TLDR: Enumerate and download supported artifacts/content for this module.
modules run enum_resourcemanager --stacks --get --download vars tfconfig
# TLDR: Enumerate and download supported artifacts/content for this module.
modules run enum_resourcemanager --jobs --stack-id <stack_ocid> --outputs --download outputs logs tf-plan
# TLDR: Enumerate and download supported artifacts/content for this module.
modules run enum_resourcemanager --templates --template-category-id 0 --download
```

<a id="enum-tagging"></a>
### `enum_tagging`

- **Service Group:** `Tagging`
- **Example Resources:** Tag namespaces, tag definitions, tag defaults.
- **Category:** `Enumeration`
- **Module Path:** `modules.tagging.enumeration.enum_tagging`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate Tagging resources

**Notes**

- `enum_tagging` does not expose `--get` or `--download`.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--defaults` | Enumerate defaults | action=store_true |
| `--definitions` | Enumerate tag definitions | action=store_true |
| `--include-subcompartments` | Include subcompartments | action=store_true |
| `--namespaces` | Enumerate namespaces | action=store_true |

**Example Module Commands**

```bash
# TLDR: Run targeted enumeration.
modules run enum_tagging --namespaces --definitions --defaults
# TLDR: Include subcompartments in tagging enumeration.
modules run enum_tagging --definitions --include-subcompartments
```

<a id="enum-vault"></a>
### `enum_vault`

- **Service Group:** `Vault`
- **Example Resources:** Vaults, keys/key versions, secrets/secret versions, dumped secret values.
- **Category:** `Enumeration`
- **Module Path:** `modules.vault.enumeration.enum_vault`
- **Author:** Scott (@WebbinRoot)
- **What It Does:** Enumerate Vault resources

**Get/Download Notes**

- `--download` triggers secret-value dumping behavior (same effect as `--dump`).
- Use `--get-requests` for secret-version GET calls.
- Default download paths:
  - `./ocinferno_output/<workspace>/downloads/vault/<vault_id>/...`

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--dump` | Dump secret plaintext to disk (never printed) | action=store_true |
| `--dump-all-versions` | Force dump of all versions | action=store_true |
| `--get-requests` | Also GET each secret version | action=store_true |
| `--key-id` | Key OCID scope (repeatable). | action=append |
| `--key-versions` | Enumerate key versions | action=store_true |
| `--keys` | Enumerate keys | action=store_true |
| `--persist-manual-ids` | Persist minimal manual IDs when provided | action=store_true |
| `--secret-id` | Secret OCID scope (repeatable). | action=append |
| `--secret-name` | Dump-by-name flow (requires exactly one vault_id) |  |
| `--secret-version-name` | Secret version name label for retrieval |  |
| `--secrets` | Enumerate secrets | action=store_true |
| `--stage` | Secret stage for retrieval (e.g., CURRENT) |  |
| `--vault-endpoint` | Vault management endpoint for manual --vault-id |  |
| `--vault-id` | Vault OCID scope (repeatable). | action=append |
| `--vaults` | Enumerate vaults | action=store_true |
| `--version-number` | Secret version number for retrieval (int) |  |
| `--version-range` | Version range list for retrieval, e.g. 1-5 or 1,3,5-7 |  |
| `--versions` | List secret versions | action=store_true |
