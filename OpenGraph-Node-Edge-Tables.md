# OpenGraph - Node/Edge Tables

Table-only reference for OpenGraph node and edge definitions.

## Edge Tables

| Edge Type | Meaning | Implies | Impact | Typical Source -> Destination | Emitted By |
| --- | --- | --- | --- | --- | --- |
| `APP_ROLE_GRANTED` | Principal has an IDD app role grant. | Principal is an app-role assignee and IDD escalation entrypoint. | Medium: prerequisite edge for follow-on IDD privilege paths. | `Principal -> OCIIDDAppRole` | `identity_domain_graph_builder` |
| `FAMILY_INCLUDES` | Resource family contains member resource scope token. | Family-level statements cover each member token scope. | Low: scope-model expansion context. | `OCIResourceFamily -> OCIResourceGroup` | `resource_scope_graph_builder` |
| `IDD_ADD_SELF_TO_GROUP` | Role assignee can place itself into eligible groups in-domain. | User can add themselves to a group within a given identity domain | High/Critical depending on target groups. | `OCIIDDAppRole -> OCIGroup` | `identity_domain_graph_builder` |
| `IDD_CREATE_USER` | IDD app role grants create-user capability in scoped location. | Role assignee can create users in the domain-scoped target location. | High: account-creation foothold inside identity domain scope. | `OCIIDDAppRole -> OCIResourceGroup(<domain>/new_user@<loc>)` | `identity_domain_graph_builder` |
| `IDD_IDENTITY_ADMIN_USER` | Identity Domain Administrator can administer users in-domain. | Account takeover primitives against users in same domain. | Critical: direct privileged account takeover path across the domain. | `OCIIDDAppRole -> OCIUser` | `identity_domain_graph_builder` |
| `IDD_USER_ADMIN` | User Administrator can administer eligible users in-domain. | Account takeover primitives against users in same domain. | High: broad takeover path against most users in domain. | `OCIIDDAppRole -> OCIUser` | `identity_domain_graph_builder` |
| `IDD_USER_MANAGER` | User Manager can administer eligible users in-domain. | Account takeover primitives against users in same domain. Can be scoped to a specific group within the domain. | High: takeover path against scoped user set. | `OCIIDDAppRole -> OCIUser` | `identity_domain_graph_builder` |
| `INSTANCE_CAN_JOIN_DG` | Candidate new instance matches dynamic-group permission+location requirements. | Newly launchable instance path can pivot into dynamic-group inherited permissions. | High: dynamic-group privilege inheritance pivot indicator. | `OCINewComputeInstance -> OCIDynamicGroup` | `iam_derived_graph_builder` |
| `OCI_ADD_SELF_TO_GROUP` | Derived self-group-placement capability for IAM users. | User can update self and update/manage groups in the same location, enabling self-placement into reachable groups. | High: privileged-group pivot path without policy edits. | `OCIUser -> OCIResourceGroup(groups@<loc>)` and/or `OCIUser -> OCIGroup` | `iam_derived_graph_builder` |
| `OCI_ANY_GROUP_MEMBER_OF` | Group/dynamic-group principal maps to wildcard `any-group` scope. | Any-group policy subject can include this principal. | Medium: wildcard-subject expansion broadens applicability. | `OCIGroup/OCIDynamicGroup -> OCIAnyGroup` | `resource_scope_graph_builder` |
| `OCI_ANY_USER_MEMBER_OF` | User/resource principal maps to wildcard `any-user` scope. | Any-user policy subject can include this principal. | Medium: wildcard-subject expansion broadens applicability. | `OCIUser/Resource node -> OCIAnyUser` | `resource_scope_graph_builder` |
| `OCI_BELONGS_TO` | Instance-agent command targets a specific compute instance. | Command artifact is linked to concrete compute target for command-path tracing. | Medium: command-to-instance linkage for blast-radius analysis. | `OCIInstanceAgentCommand -> OCIComputeInstance` | `iam_derived_graph_builder` |
| `OCI_CAN_CREATE_POLICY` | Derived creation capability on synthetic new-policy node. | Statement/principal can mint a new policy in scope. | High: policy-creation prerequisite edge for admin escalation paths. | `OCIPolicyStatement/OCIPrincipal -> OCINewPolicy(NEW_POLICY@<loc>)` | `iam_derived_graph_builder` |
| `OCI_CREATE_INSTANCE` | Launch-instance capability edge (raw statement scope and derived candidate-instance path). | Workload foothold creation can chain into dynamic-group inheritance if rules match. | High: principal pivot path via compute launch. | `OCIPolicyStatement/OCIPrincipal -> OCIResourceGroup(new-compute-instance@<loc>)` and/or `OCINewComputeInstance` | `iam_policy_graph_builder, iam_derived_graph_builder` |
| `OCI_CREATE_INSTANCE_AGENT_COMMAND` | Create/run compute instance-agent commands in scope. | Raw scope capability and derived candidate command-creation path are both represented. | High: supporting primitive for command execution/credential collection paths. | `OCIPolicyStatement/OCIPrincipal -> OCIResourceGroup(instance-agent-commands@<loc>)` and/or `OCINewInstanceAgentCommand(NEW_AGENT_COMMAND@<loc>)` | `iam_policy_graph_builder, iam_derived_graph_builder` |
| `OCI_CREATE_POLICY` | Create IAM policies in scope. | New policy statements can grant broad access including self-grants. | Critical: can mint new admin-equivalent permissions. | `OCIPolicyStatement -> OCIResourceGroup(new-policies@<loc>)` | `iam_policy_graph_builder` |
| `OCI_CREATE_USER` | Create IAM users in scope. | Persistence/pivot via principal creation; follow-on credential rights are still required for direct impersonation. | Medium: foothold expansion capability. | `OCIPolicyStatement -> OCIResourceGroup(new-users@<loc>)` | `iam_policy_graph_builder` |
| `OCI_CREATE_USER_API_KEY` | Create an API key for another user (composite requirement). | API impersonation as target user via uploaded public key when `USER_UPDATE` and `USER_APIKEY_ADD` are both present. | High: durable non-interactive credential pivot. | `OCIPolicyStatement -> OCIResourceGroup/SpecificResource` | `iam_policy_graph_builder` |
| `OCI_DUMP_SECRETS` | Read secret material from OCI Vault secrets. | Secret exfiltration can unlock downstream systems and identities. | High: credential theft and downstream compromise. | `OCIPolicyStatement -> OCIResourceGroup/SpecificResource` | `iam_policy_graph_builder` |
| `OCI_DYNAMIC_GROUP_MEMBER` | Resource matches a dynamic-group rule. | Resource can inherit permissions granted to that dynamic group. | High: resource-principal privilege inheritance path. | `OCIGenericResource/SpecificResource OR OCINewComputeInstance -> OCIDynamicGroup` | `dynamic_group_membership_graph_builder, iam_derived_graph_builder` |
| `OCI_GROUP_MEMBER` | User is a member of a group. | User inherits permissions granted to that group. | High: primary identity privilege inheritance edge. | `OCIUser -> OCIGroup` | `group_membership_graph_builder` |
| `OCI_INCLUDES` | Tag namespace includes tag definition resources. | Namespace scope expands to concrete tag-definition objects. | Low: supporting topology link for tag-resource traversal. | `OCITagNamespace -> OCITagDefinition` | `resource_scope_graph_builder` |
| `OCI_MANAGE` | Manage-level capability on high-impact tokens/resources. | Broad control over target resource class. | Critical: near-admin control over scoped resources. | `OCIPolicyStatement -> OCIResourceGroup/SpecificResource` | `iam_policy_graph_builder` |
| `OCI_POLICY_CAN_GRANT_ALL_RESOURCES` | Derived consequence of new-policy capability in scope. | A newly creatable policy can grant all-resources in same location. | Critical: policy-minting escalation to broad control. | `OCINewPolicy(NEW_POLICY@<loc>) -> OCIAllResources(all-resources@<loc>)` | `iam_derived_graph_builder` |
| `OCI_POLICY_SUBJECT` | Principal appears as a subject in an IAM allow statement. | Statement may grant capabilities to this principal. | Medium: evidentiary linkage for permission pathing. | `Principal -> OCIPolicyStatement` | `iam_policy_graph_builder` |
| `OCI_READ_RUN_INPUT` | Read Run Command input payloads in scope. | Exposes command text/arguments that can contain inline secrets or tokens. | High: supporting primitive for command-and-collect abuse paths. | `OCIPolicyStatement -> OCIResourceGroup(instance-agent-commands@<loc>)` | `iam_policy_graph_builder` |
| `OCI_READ_RUN_OUTPUT` | Read Run Command output payloads in scope. | Exposes command results, including potential credential material returned by instance-side commands. | High: supporting primitive for IMDS/token collection abuse paths. | `OCIPolicyStatement -> OCIResourceGroup(instance-agent-commands@<loc>)` | `iam_policy_graph_builder` |
| `OCI_RUN_COMMAND` | Derived run-command capability from a new command candidate. | Command execution edge is emitted only for eligible target instances after plugin-state checks. | High: operational foothold and command execution path indicator. | `OCINewInstanceAgentCommand(NEW_AGENT_COMMAND@<loc>) -> OCIComputeInstance` | `iam_derived_graph_builder` |
| `OCI_SCOPE_MEMBER_OF` | Synthetic scope subset relationship. | Child scope capability flows into parent wildcard scope context (for example created users qualify as `any-user` in same location). | Medium: enables realistic created-principal chaining. | `OCIResourceGroup -> OCIAnyUser/OCIAnyGroup` | `resource_scope_graph_builder, identity_domain_graph_builder` |
| `OCI_SPECIFIC_RESOURCE` | Scope expansion from token scope to concrete nodes. | Statement scope resolves to reachable concrete resources/principals. | Medium: enables concrete blast-radius graph traversal. | `OCIResourceGroup/OCIResourceFamily/OCIAny* -> Concrete node` | `resource_scope_graph_builder, iam_derived_graph_builder` |
| `OCI_UPDATED_ACCESS_TO_ALL_RESOURCES` | Derived policy-tampering consequence for in-scope policy-update rights. | Reachable policy can be modified to grant all-resources in same scope. | Critical: derived route to broad administrative control. | `OCIPolicy -> OCIAllResources(all-resources@<loc>)` | `iam_derived_graph_builder` |
| `OCI_UPDATE_DYNAMIC_GROUP_RULES` | Update dynamic-group rules. | Attacker resources can be pulled into privileged dynamic groups. | High: identity pivot through resource principals. | `OCIPolicyStatement -> OCIResourceGroup/SpecificResource` | `iam_policy_graph_builder` |
| `OCI_UPDATE_POLICY` | Update IAM policies in scope. | Existing policies can be rewritten to broaden access. | Critical: stealthy policy-tampering escalation path. | `OCIPolicyStatement -> OCIResourceGroup/SpecificResource` | `iam_policy_graph_builder` |
| `OCI_USE_TAG_NAMESPACE` | Use tag namespaces in scope (`TAG_NAMESPACE_USE`). | Enables satisfying tag-based create-time predicates in derived resource-placement paths. | Medium: supporting capability that strengthens resource-principal pivot paths. | `OCIPolicyStatement -> OCIResourceGroup/SpecificResource` | `iam_policy_graph_builder` |
| `ROLE_IN_APPLICATION` | IDD role belongs to a specific IDD application. | Role impact is bounded by application context. | Medium: topology edge for app-centric blast-radius queries. | `OCIIDDAppRole -> OCIIDDApplication` | `identity_domain_graph_builder` |
| `SMTP_AUTH_TO_EMAIL_SERVICE` | SMTP credential can authenticate to OCI Email service in scope. | Credential value is operationally usable against scoped email infrastructure. | Medium: direct service-usage capability from credential artifacts. | `OCIIdentityDomainUserSmtpCredential -> OCIEmailService` | `identity_domain_graph_builder` |
| `USER_API_KEY` | Identity-domain API key belongs to a user. | User has credential artifact that can be targeted/rotated/audited. | Medium: credential hygiene and takeover surface mapping. | `OCIIdentityDomainUserApiKey -> OCIUser` | `identity_domain_graph_builder` |
| `USER_SMTP_CRED` | Identity-domain SMTP credential belongs to a user. | User has SMTP credential usable for mail workflows or abuse. | Medium: credential exposure and abuse surface mapping. | `OCIIdentityDomainUserSmtpCredential -> OCIUser` | `identity_domain_graph_builder` |


## Node Tables

#### Node Types (Structural/Synthetic)

| Node Type | Meaning | Origin |
| --- | --- | --- |
| `OCIPolicyStatement` | Synthetic IAM statement node. | `iam_policy_graph_builder` |
| `OCIResourceGroup` | Synthetic scope node for a resource token at a compartment/tenant location. | `iam_policy_graph_builder/resource_scope_graph_builder` |
| `OCIResourceFamily` | Synthetic scope node for an OCI resource family token. | `iam_policy_graph_builder/resource_scope_graph_builder` |
| `OCIAllResources` | Synthetic scope node for all-resources statements. | `iam_policy_graph_builder/resource_scope_graph_builder` |
| `OCIAnyUser` | Synthetic wildcard principal scope node (`any-user@<loc>`). | `iam_policy_graph_builder/resource_scope_graph_builder` |
| `OCIAnyGroup` | Synthetic wildcard principal scope node (`any-group@<loc>`). | `iam_policy_graph_builder/resource_scope_graph_builder` |
| `OCIService` | Service principal node type used in IAM statement subjects. | `iam_policy_graph_builder` |
| `OCIPrincipal` | Generic principal fallback when precise subject type cannot be inferred. | `iam_policy_graph_builder` |
| `OCINewComputeInstance` | Synthetic principal-scoped candidate compute instance node for derived create-instance path analysis (`new-compute-instance-<short>@<loc>`). | `iam_derived_graph_builder` |
| `OCIEmailService` | Synthetic scoped service node representing OCI Email Delivery usage surface (`email-service@<loc>`). | `identity_domain_graph_builder` |
| `OCIGenericResource` | Generic resource fallback when a specific node type is unavailable. | `dynamic_group_membership_graph_builder/resource_scope_graph_builder` |

#### Node Types (From RESOURCE_SCOPE_MAP)

| Node Type | Meaning | Resource Token(s) |
| --- | --- | --- |
| `OCIAPIApi` | Concrete resource/principal node type materialized from enumerated OCI data. | `api-apis` |
| `OCIAPIDeployment` | Concrete resource/principal node type materialized from enumerated OCI data. | `api-deployments` |
| `OCIAPIGateway` | Concrete resource/principal node type materialized from enumerated OCI data. | `api-gateways` |
| `OCIArtifactRegistryArtifact` | Concrete resource/principal node type materialized from enumerated OCI data. | `ar-generic-artifacts` |
| `OCIBastion` | Concrete resource/principal node type materialized from enumerated OCI data. | `bastion, bastions` |
| `OCIBastionSession` | Concrete resource/principal node type materialized from enumerated OCI data. | `bastion-session, bastion-sessions` |
| `OCIBastionWorkRequest` | Concrete resource/principal node type materialized from enumerated OCI data. | `bastion-work-requests, bastion-workrequests` |
| `OCICacheCluster` | Concrete resource/principal node type materialized from enumerated OCI data. | `cache-clusters` |
| `OCICacheConfigSet` | Concrete resource/principal node type materialized from enumerated OCI data. | `cache-config-sets` |
| `OCICacheUser` | Concrete resource/principal node type materialized from enumerated OCI data. | `cache-users` |
| `OCICompartment` | Concrete resource/principal node type materialized from enumerated OCI data. | `compartments` |
| `OCIComputeImage` | Concrete resource/principal node type materialized from enumerated OCI data. | `images` |
| `OCIComputeInstance` | Concrete resource/principal node type materialized from enumerated OCI data. | `instances` |
| `OCIContainerInstance` | Concrete resource/principal node type materialized from enumerated OCI data. | `compute-container-instance, compute-container-instances, computecontainerinstance, container-instance, container-instances` |
| `OCIContainerRegistryImage` | Concrete resource/principal node type materialized from enumerated OCI data. | `cr-images` |
| `OCIContainerRegistryRepository` | Concrete resource/principal node type materialized from enumerated OCI data. | `cr-repositories` |
| `OCIDataFlowRun` | Concrete resource/principal node type materialized from enumerated OCI data. | `dataflow-run, dataflow-runs, dataflowrun` |
| `OCIDesktop` | Concrete resource/principal node type materialized from enumerated OCI data. | `desktop, desktops, published-desktops` |
| `OCIDesktopPool` | Concrete resource/principal node type materialized from enumerated OCI data. | `desktop-pool, desktop-pools` |
| `OCIDesktopPoolDesktop` | Concrete resource/principal node type materialized from enumerated OCI data. | `desktop-pool-desktops` |
| `OCIDesktopPoolVolume` | Concrete resource/principal node type materialized from enumerated OCI data. | `desktop-pool-volumes` |
| `OCIDesktopWorkRequest` | Concrete resource/principal node type materialized from enumerated OCI data. | `desktop-work-requests, desktop-workrequests` |
| `OCIDevOpsBuildPipeline` | Concrete resource/principal node type materialized from enumerated OCI data. | `devops-build-pipeline, devops-build-pipelines, devopsbuildpipeline` |
| `OCIDevOpsConnection` | Concrete resource/principal node type materialized from enumerated OCI data. | `devops-connection, devops-connections, devopsconnection` |
| `OCIDevOpsDeployPipeline` | Concrete resource/principal node type materialized from enumerated OCI data. | `devops-deploy-pipeline, devops-deploy-pipelines, devopsdeploypipeline` |
| `OCIDevOpsProject` | Concrete resource/principal node type materialized from enumerated OCI data. | `devops-project, devops-projects, devopsproject` |
| `OCIDevOpsRepository` | Concrete resource/principal node type materialized from enumerated OCI data. | `devops-repositories, devops-repository, devopsrepository` |
| `OCIDnsPrivateResolver` | Concrete resource/principal node type materialized from enumerated OCI data. | `dns-resolvers` |
| `OCIDnsZone` | Concrete resource/principal node type materialized from enumerated OCI data. | `dns-zones` |
| `OCIDnsZoneRecord` | Concrete resource/principal node type materialized from enumerated OCI data. | `dns-records, dns-zone-records` |
| `OCIDynamicGroup` | Concrete resource/principal node type materialized from enumerated OCI data. | `dynamic-groups` |
| `OCIFileStorageExport` | Concrete resource/principal node type materialized from enumerated OCI data. | `exports` |
| `OCIFileStorageExportSets` | Concrete resource/principal node type materialized from enumerated OCI data. | `export-sets` |
| `OCIFileStorageFileSystem` | Concrete resource/principal node type materialized from enumerated OCI data. | `file-systems` |
| `OCIFileStorageMountTargets` | Concrete resource/principal node type materialized from enumerated OCI data. | `mount-targets` |
| `OCIFileStorageSnapshot` | Concrete resource/principal node type materialized from enumerated OCI data. | `filesystem-snapshots` |
| `OCIFunctionApp` | Concrete resource/principal node type materialized from enumerated OCI data. | `fn-app` |
| `OCIFunctionFunction` | Concrete resource/principal node type materialized from enumerated OCI data. | `fn-function` |
| `OCIGroup` | Concrete resource/principal node type materialized from enumerated OCI data. | `groups` |
| `OCIIdentityDomain` | Concrete resource/principal node type materialized from enumerated OCI data. | `domains` |
| `OCIIDDApplication` | Concrete resource/principal node type materialized from enumerated OCI data. | `identity-domain-apps` |
| `OCIIDDAppRole` | Concrete resource/principal node type materialized from enumerated OCI data. | `identity-domain-app-roles` |
| `OCIIdentityDomainAuthFactorSettings` | Concrete resource/principal node type materialized from enumerated OCI data. | `identity-domain-auth-factor-settings` |
| `OCIIdentityDomainGrant` | Concrete resource/principal node type materialized from enumerated OCI data. | `identity-domain-grants` |
| `OCIIdentityDomainIdentityProvider` | Concrete resource/principal node type materialized from enumerated OCI data. | `identity-domain-identity-providers` |
| `OCIIdentityDomainLockoutPolicy` | Concrete resource/principal node type materialized from enumerated OCI data. | `identity-domain-lockout-policies` |
| `OCIIdentityDomainPasswordPolicy` | Concrete resource/principal node type materialized from enumerated OCI data. | `identity-domain-password-policies` |
| `OCIIdentityDomainSignOnPolicy` | Concrete resource/principal node type materialized from enumerated OCI data. | `authentication-policies` |
| `OCIIdentityDomainUserApiKey` | Concrete resource/principal node type materialized from enumerated OCI data. | `identity-domain-user-api-keys` |
| `OCIIdentityDomainUserCredential` | Concrete resource/principal node type materialized from enumerated OCI data. | `credentials` |
| `OCIIdentityDomainUserDbCredential` | Concrete resource/principal node type materialized from enumerated OCI data. | `identity-domain-user-db-credentials` |
| `OCIIdentityDomainUserSmtpCredential` | Concrete resource/principal node type materialized from enumerated OCI data. | `identity-domain-user-smtp-credentials` |
| `OCIIoTDigitalTwinAdapter` | Concrete resource/principal node type materialized from enumerated OCI data. | `iot-digital-twin-adapter` |
| `OCIIoTDigitalTwinInstance` | Concrete resource/principal node type materialized from enumerated OCI data. | `iot-digital-twin-instance` |
| `OCIIoTDigitalTwinModel` | Concrete resource/principal node type materialized from enumerated OCI data. | `iot-digital-twin-model` |
| `OCIIoTDigitalTwinRelationship` | Concrete resource/principal node type materialized from enumerated OCI data. | `iot-digital-twin-relationship` |
| `OCIIoTDomain` | Concrete resource/principal node type materialized from enumerated OCI data. | `iot-domain` |
| `OCIIoTDomainGroup` | Concrete resource/principal node type materialized from enumerated OCI data. | `iot-domain-group` |
| `OCIKafkaCluster` | Concrete resource/principal node type materialized from enumerated OCI data. | `kafka-clusters` |
| `OCIKafkaClusterConfig` | Concrete resource/principal node type materialized from enumerated OCI data. | `kafka-cluster-configs` |
| `OCIKafkaClusterConfigVersion` | Concrete resource/principal node type materialized from enumerated OCI data. | `kafka-cluster-config-versions` |
| `OCIKubernetesCluster` | Concrete resource/principal node type materialized from enumerated OCI data. | `clusters` |
| `OCIKubernetesNodePool` | Concrete resource/principal node type materialized from enumerated OCI data. | `cluster-node-pools` |
| `OCIKubernetesVirtualNode` | Concrete resource/principal node type materialized from enumerated OCI data. | `cluster-virtual-nodes` |
| `OCIKubernetesVirtualNodePool` | Concrete resource/principal node type materialized from enumerated OCI data. | `cluster-virtualnode-pools` |
| `OCILoggingLog` | Concrete resource/principal node type materialized from enumerated OCI data. | `log-content` |
| `OCILogsLogGroup` | Concrete resource/principal node type materialized from enumerated OCI data. | `log-groups` |
| `OCIMySqlDbSystem` | Concrete resource/principal node type materialized from enumerated OCI data. | `dbmgmt-managed-mysql-databases, mysql-db-systems` |
| `OCINetworkFirewall` | Concrete resource/principal node type materialized from enumerated OCI data. | `network-firewalls` |
| `OCINetworkFirewallPolicy` | Concrete resource/principal node type materialized from enumerated OCI data. | `network-firewall-policies` |
| `OCINetworkFirewallSecurityRule` | Concrete resource/principal node type materialized from enumerated OCI data. | `network-firewall-security-rules` |
| `OCINetworkLoadBalancer` | Concrete resource/principal node type materialized from enumerated OCI data. | `network-load-balancers` |
| `OCINotificationSubscription` | Concrete resource/principal node type materialized from enumerated OCI data. | `ons-subscriptions` |
| `OCINotificationTopic` | Concrete resource/principal node type materialized from enumerated OCI data. | `ons-topics` |
| `OCIOSBucket` | Concrete resource/principal node type materialized from enumerated OCI data. | `buckets` |
| `OCIOSBucketObject` | Concrete resource/principal node type materialized from enumerated OCI data. | `objects` |
| `OCIOSNamespaces` | Concrete resource/principal node type materialized from enumerated OCI data. | `objectstorage-namespaces` |
| `OCIOracleDbSystem` | Concrete resource/principal node type materialized from enumerated OCI data. | `dbmgmt-managed-databases, oracle-db-systems` |
| `OCIPolicy` | Concrete resource/principal node type materialized from enumerated OCI data. | `policies` |
| `OCIPostgreSqlDbSystem` | Concrete resource/principal node type materialized from enumerated OCI data. | `postgres-db-systems` |
| `OCIRegistryRepo` | Concrete resource/principal node type materialized from enumerated OCI data. | `repos` |
| `OCIResourceManagerConfigSourceProvider` | Concrete resource/principal node type materialized from enumerated OCI data. | `orm-config-source-providers` |
| `OCIResourceManagerJobs` | Concrete resource/principal node type materialized from enumerated OCI data. | `orm-jobs` |
| `OCIResourceManagerPrivateEndpoints` | Concrete resource/principal node type materialized from enumerated OCI data. | `orm-private-endpoints` |
| `OCIResourceManagerStack` | Concrete resource/principal node type materialized from enumerated OCI data. | `orm-stacks` |
| `OCIResourceManagerTemplates` | Concrete resource/principal node type materialized from enumerated OCI data. | `orm-template` |
| `OCIResourceSchedule` | Concrete resource/principal node type materialized from enumerated OCI data. | `resource-schedule, resource-schedules, resourceschedule` |
| `OCITagDefault` | Concrete resource/principal node type materialized from enumerated OCI data. | `tag-default, tag-defaults` |
| `OCITagNamespace` | Concrete resource/principal node type materialized from enumerated OCI data. | `tag-namespace, tag-namespaces` |
| `OCIUser` | Concrete resource/principal node type materialized from enumerated OCI data. | `users` |
| `OCIVault` | Concrete resource/principal node type materialized from enumerated OCI data. | `vaults` |
| `OCIVaultHsmCluster` | Concrete resource/principal node type materialized from enumerated OCI data. | `hsm-cluster` |
| `OCIVaultKey` | Concrete resource/principal node type materialized from enumerated OCI data. | `keys` |
| `OCIVaultKeyVersion` | Concrete resource/principal node type materialized from enumerated OCI data. | `key-versions` |
| `OCIVaultSecret` | Concrete resource/principal node type materialized from enumerated OCI data. | `secrets` |
| `OCIVaultSecretVersion` | Concrete resource/principal node type materialized from enumerated OCI data. | `secret-bundles, secret-versions` |
