# OpenGraph - IAM Conditionals

This page explains how IAM `where ...` conditionals can change OpenGraph output shape.

Use this with:
- [OpenGraph - Node/Edge Tables](OpenGraph-Node-Edge-Tables)

## How To Use This Page

Recommended reading path:

1. Start with [Baseline Mental Model](#baseline-mental-model) for the core behavior.
2. Use [How Conditionals Change the Graph](#how-conditionals-change-the-graph) for specific policy variable effects.

If you are not debugging policy-conditional behavior, prefer [OpenGraph - Node/Edge Tables](OpenGraph-Node-Edge-Tables) first.

## Table of Contents

- [Baseline Mental Model](#baseline-mental-model)
- [How Conditionals Change the Graph](#how-conditionals-change-the-graph)

**Request / Principal Context**
- [`request.ad`](#conditional-request-ad)
- [`request.groups.id`](#conditional-request-groups-id)
- [`request.instance.compartment.id`](#conditional-request-instance-compartment-id)
- [`request.networkSource.name`](#conditional-request-networksource-name)
- [`request.operation`](#conditional-request-operation)
- [`request.permission`](#conditional-request-permission)
- [`request.principal.compartment.tag`](#conditional-request-principal-compartment-tag)
- [`request.principal.group.tag`](#conditional-request-principal-group-tag)
- [`request.principal.type`](#conditional-request-principal-type)
- [`request.region`](#conditional-request-region)
- [`request.user.id`](#conditional-request-user-id)
- [`request.user.mfaTotpVerified`](#conditional-request-user-mfatotpverified)
- [`request.user.name`](#conditional-request-user-name)

**Temporal**
- [`request.utc-timestamp`](#conditional-request-utc-timestamp)
- [`request.utc-timestamp.day-of-month`](#conditional-request-utc-timestamp-day-of-month)
- [`request.utc-timestamp.day-of-week`](#conditional-request-utc-timestamp-day-of-week)
- [`request.utc-timestamp.month-of-year`](#conditional-request-utc-timestamp-month-of-year)
- [`request.utc-timestamp.time-of-day`](#conditional-request-utc-timestamp-time-of-day)

**Location / Compartment Scope**
- [`target.compartment.id`](#conditional-target-compartment-id)
- [`target.compartment.name`](#conditional-target-compartment-name)
- [`target.resource.compartment.tag`](#conditional-target-resource-compartment-tag)
- [`target.dns-zone.destination-compartment.id`](#conditional-target-dns-zone-destination-compartment-id)
- [`target.dns-zone.source-compartment.id`](#conditional-target-dns-zone-source-compartment-id)

**IAM / Identity Targets**
- [`target.credential.type`](#conditional-target-credential-type)
- [`target.domain.id`](#conditional-target-domain-id)
- [`target.domain.name`](#conditional-target-domain-name)
- [`target.dynamic-group.id`](#conditional-target-dynamic-group-id)
- [`target.dynamic-group.name`](#conditional-target-dynamic-group-name)
- [`target.group.id`](#conditional-target-group-id)
- [`target.group.member`](#conditional-target-group-member)
- [`target.group.name`](#conditional-target-group-name)
- [`target.policy.autoupdate`](#conditional-target-policy-autoupdate)
- [`target.policy.id`](#conditional-target-policy-id)
- [`target.policy.name`](#conditional-target-policy-name)
- [`target.user.id`](#conditional-target-user-id)
- [`target.user.name`](#conditional-target-user-name)

**Tag-Focused / Resource Narrowing**
- [`target.key.id`](#conditional-target-key-id)
- [`target.resource.domain.id`](#conditional-target-resource-domain-id)
- [`target.resource.domain.name`](#conditional-target-resource-domain-name)
- [`target.resource.ocid`](#conditional-target-resource-ocid)
- [`target.resource.tag`](#conditional-target-resource-tag)
- [`target.secret.id`](#conditional-target-secret-id)
- [`target.secret.name`](#conditional-target-secret-name)
- [`target.tag-namespace.id`](#conditional-target-tag-namespace-id)
- [`target.tag-namespace.name`](#conditional-target-tag-namespace-name)
- [`target.vault.id`](#conditional-target-vault-id)

**DNS**
- [`target.dns-domain.name`](#conditional-target-dns-domain-name)
- [`target.dns-record.type`](#conditional-target-dns-record-type)
- [`target.dns-zone.apex-label`](#conditional-target-dns-zone-apex-label)
- [`target.dns-zone.id`](#conditional-target-dns-zone-id)
- [`target.dns-zone.name`](#conditional-target-dns-zone-name)
- [`target.dns-zone.parent-domain`](#conditional-target-dns-zone-parent-domain)
- [`target.dns.scope`](#conditional-target-dns-scope)

**Bastion / Desktop / Repo**
- [`target.bastion-session.username`](#conditional-target-bastion-session-username)
- [`target.bastion.name`](#conditional-target-bastion-name)
- [`target.bastion.ocid`](#conditional-target-bastion-ocid)
- [`target.desktop.id`](#conditional-target-desktop-id)
- [`target.desktoppool.id`](#conditional-target-desktoppool-id)
- [`target.desktoppool.name`](#conditional-target-desktoppool-name)
- [`target.repo.name`](#conditional-target-repo-name)

**Resource Manager / Logging**
- [`target.job.operation`](#conditional-target-job-operation)
- [`target.loggroup.id`](#conditional-target-loggroup-id)
- [`target.stack.id`](#conditional-target-stack-id)

**Known but Unimplemented**
- [`target.boot-volume.kms-key.id`](#conditional-target-boot-volume-kms-key-id)
- [`target.desktopPool.id`](#conditional-target-desktoppool-id-2)
- [`target.image.id`](#conditional-target-image-id)

- [Nested `any / all` Combinations](#conditional-nested-any-all-combinations)
- [Validation Notes](#validation-notes)

## Baseline Mental Model

Without restrictive conditionals, a statement usually emits broad scope edges.

Example statement:

```text
Allow group SecurityAdmins to manage secret-family in tenancy
```

Typical graph effect (simplified):
- subject side remains broad (`OCIGroup` membership paths or `any-user` subject expansion)
- destination side is broad (`OCIResourceGroup` scope such as `secrets@tenancy`)

## How Conditionals Change the Graph
<a id="conditional-request-ad"></a>
### `request.ad`
- Impact: This is mainly a runtime gate, so offline graph builds usually cannot fully prove it true or false.
- Graph Change: Before: `OCIPrincipal -> OCITarget` appears when statement scope matches. After: node types usually stay the same, but the edge is marked conditional/unresolved instead of being confidently kept or removed.
- Example Policy: `Allow group ComputeOps to manage instance-family in tenancy where request.ad = 'Uocm:PHX-AD-1'`


<a id="conditional-request-groups-id"></a>
### `request.groups.id`
- Impact: This narrows who is allowed to start the policy path.
- Graph Change: Before: broad start nodes like `OCIUser/OCIGroup/OCIDynamicGroup -> OCITarget` can all qualify. After: only condition-matching principals remain as start nodes; target node types usually stay the same.
- Example Policy: `Allow any-user to inspect users in tenancy where request.groups.id = 'ocid1.group.oc1..aaaaexamplegroup'`


<a id="conditional-request-instance-compartment-id"></a>
### `request.instance.compartment.id`
- Impact: This limits resource-principal callers to instances that come from the specified compartment.
- Graph Change: Before: broad subject expansion like `any-user/resource-principal -> OCITarget` can include many instance-backed principals. After: the start side is reduced to principals from the matching instance compartment, while the target side usually stays the same.
- Example Policy: `Allow any-user to use objects in compartment AppData where request.instance.compartment.id = 'ocid1.compartment.oc1..aaaaapps'`


<a id="conditional-request-networksource-name"></a>
### `request.networkSource.name`
- Impact: This is mainly a runtime gate, so offline graph builds usually cannot fully prove it true or false.
- Graph Change: Before: `OCIPrincipal -> OCITarget` appears when statement scope matches. After: node types usually stay the same, but the edge is marked conditional/unresolved instead of being confidently kept or removed.
- Example Policy: `Allow group NetRestrictedAdmins to manage object-family in tenancy where request.networkSource.name = 'corpnet'`


<a id="conditional-request-operation"></a>
### `request.operation`
- Impact: This narrows what actions are allowed, not who the principal is.
- Graph Change: Before: `OCIPrincipal -> OCIPermissionEdge -> OCITarget` carries the full verb scope. After: same start and end node types remain, but permission/operation edges are trimmed to only matching actions.
- Example Policy: `Allow group Helpdesk to manage groups in tenancy where any {request.operation='ListGroups', request.operation='GetGroup'}`


<a id="conditional-request-permission"></a>
### `request.permission`
- Impact: This narrows what actions are allowed, not who the principal is.
- Graph Change: Before: `OCIPrincipal -> OCIPermissionEdge -> OCITarget` carries the full verb scope. After: same start and end node types remain, but permission/operation edges are trimmed to only matching actions.
- Example Policy: `Allow group Helpdesk to manage groups in tenancy where any {request.permission='GROUP_INSPECT', request.permission='GROUP_UPDATE'}`


<a id="conditional-request-principal-compartment-tag"></a>
### `request.principal.compartment.tag`
- Impact: This narrows who is allowed to start the policy path.
- Graph Change: Before: broad start nodes like `OCIUser/OCIGroup/OCIDynamicGroup -> OCITarget` can all qualify. After: only condition-matching principals remain as start nodes; target node types usually stay the same.
- Example Policy: `Allow dynamic-group AppInstances to manage instances in tenancy where request.principal.compartment.tag.Operations.Project = 'Prod'`


<a id="conditional-request-principal-group-tag"></a>
### `request.principal.group.tag`
- Impact: This narrows who is allowed to start the policy path.
- Graph Change: Before: broad start nodes like `OCIUser/OCIGroup/OCIDynamicGroup -> OCITarget` can all qualify. After: only condition-matching principals remain as start nodes; target node types usually stay the same.
- Example Policy: `Allow any-user to manage instances in compartment HR where request.principal.group.tag.Operations.Project = 'Prod'`


<a id="conditional-request-principal-type"></a>
### `request.principal.type`
- Impact: This narrows `any-user`/`any-group` grants to a specific resource-principal type -- "only THIS kind of managed identity, not users/instances/functions in general." On a named group/dynamic-group subject the condition is either trivially true or a policy-authoring mistake, so it's only evaluated against `any-user`/`any-group`.
- Graph Change: Before: `any-user/any-group -> OCITarget` fans out to every currently-known any-user member (users, instances, functions, ...). After, one of two things happens depending on the value: **resolvable types** (already enumerated locally) collapse the start side down to the *actual matching resources* -- `resourceschedule` -> `OCIResourceSchedule`, `apigateway` -> `OCIAPIGateway`, `mysqldbsystem` -> `OCIMySqlDbSystem`, `iotdomain` -> `OCIIoTDomain`, `dataflowrun` -> `OCIDataFlowRun`, `cluster` -> `OCIKubernetesCluster`. **Known-but-unresolvable types** (real OCI values with no local table to point at yet -- `workload` for OKE Workload Identity pods, `disworkspace`/`disapplication`, `bigdataservice`, `datasciencemodeldeployment`) drop the edge entirely rather than leave it attached to the wrong principal (a user/instance/function is definitely NOT this type, so keeping the edge would be a false positive).
- Example Policy: `Allow any-user to manage private-ips in tenancy where all {request.principal.type='cluster', request.principal.id='ocid1.cluster.oc1..aaaaexamplecluster'}`

**OKE has three distinct principal types here, and they behave very differently:**

| Value | What it is | Retrievable by a pentester? |
| --- | --- | --- |
| `instance` | OKE worker nodes -- plain Compute Instance Principal, same as any VM | Yes -- standard instance-principal IMDS technique, nothing OKE-specific |
| `workload` | OKE Workload Identity (a specific pod, via its K8s ServiceAccount) | Yes -- see [OKE Workload Identity](Authentication-Reference#oke-workload-identity-another-resource-principal-source) for the full retrieval recipe |
| `cluster` | The OKE control plane's own identity (used for e.g. auto-provisioning load balancers/NSGs on your behalf -- see [Configuring Load Balancers](https://docs.oracle.com/en-us/iaas/Content/ContEng/Tasks/contengconfiguringloadbalancersnetworkloadbalancers-subtopic.htm)) | **No** -- see below |

**Why `cluster` can't be retrieved the way `workload` can.** This was live-tested against
a real Enhanced OKE cluster: node IMDS (`/opc/v2/identity`) only ever issues a plain
`instance`-type cert, `kube-system` has no OCI-token-shaped secret/configmap/env var on
any of the managed add-ons (`csi-oci-node`, `kube-flannel`, `kube-proxy`,
`oke-node-problem-detector`, `proxymux-client`/`-server`), and the OCI SDK's entire
`oci.auth.signers` catalog has no "cluster" signer at all -- contrast with `workload`,
which has a dedicated, working `OkeWorkloadIdentityResourcePrincipalSigner`. The credential
backing `cluster` appears to be minted and consumed entirely inside Oracle's own managed
OKE backend, never touching customer-visible compute.

**So how do you actually leverage a `cluster`-scoped grant, if you can't hold the
credential?** Not by impersonation -- by *confused deputy*. OCI's own documented
`cluster`-scoped policies are exclusively networking operations (`public-ips`,
`private-ips`, `floating-ips`, `ipv6s`, `network-security-groups`, `vcns`,
`virtual-network-family`, `security-attribute-namespace`) -- because the only thing that
actually authenticates as `cluster` today is OKE's own built-in reconciler that watches
the Kubernetes API for `Service` objects of `type: LoadBalancer` (plus their
`service.beta.kubernetes.io/oci-load-balancer-*` /
`oci-network-load-balancer.oraclecloud.com/*` annotations) and provisions/updates the
corresponding OCI load balancer, NSGs, and IPs on your behalf. If you have Kubernetes
RBAC sufficient to create or patch `Service` objects in that cluster -- a far lower bar
than any OCI IAM permission of your own -- you can influence *what* the trusted `cluster`
identity does (which subnet it uses, whether it's public, which backends/health checks it
wires up, which NSG it attaches), without ever touching the credential itself. A
hypothetical `cluster`-scoped grant on something outside that networking family (object
storage, database, etc.) has no known trigger -- OKE's control plane has no built-in
feature that would exercise it on your behalf, so it would sit in the graph as a
technically-real edge with no confirmed path to actually use it. This is not yet modeled
as a dedicated priv-esc rule in [Default Priv Escalation Mode](Default-Priv-Escalation-Mode)
(today it's just the generic `any-user -> OCIKubernetesCluster -> permission` edge from
this conditional) -- confirming the LoadBalancer-trigger path end-to-end on a live cluster
would be the next step before formalizing it as one.


<a id="conditional-request-region"></a>
### `request.region`
- Impact: This is mainly a runtime gate, so offline graph builds usually cannot fully prove it true or false.
- Graph Change: Before: `OCIPrincipal -> OCITarget` appears when statement scope matches. After: node types usually stay the same, but the edge is marked conditional/unresolved instead of being confidently kept or removed.
- Example Policy: `Allow group RegionalOps to manage instance-family in tenancy where request.region = 'PHX'`


<a id="conditional-request-user-id"></a>
### `request.user.id`
- Impact: This narrows who is allowed to start the policy path.
- Graph Change: Before: broad start nodes like `OCIUser/OCIGroup/OCIDynamicGroup -> OCITarget` can all qualify. After: only condition-matching principals remain as start nodes; target node types usually stay the same.
- Example Policy: `Allow group IAMBreakGlass to manage users in tenancy where request.user.id = 'ocid1.user.oc1..aaaaexampleuser'`


<a id="conditional-request-user-mfatotpverified"></a>
### `request.user.mfaTotpVerified`
- Impact: This is mainly a runtime gate, so offline graph builds usually cannot fully prove it true or false.
- Graph Change: Before: `OCIPrincipal -> OCITarget` appears when statement scope matches. After: node types usually stay the same, but the edge is marked conditional/unresolved instead of being confidently kept or removed.
- Example Policy: `Allow group IAMAdmins to manage users in tenancy where request.user.mfaTotpVerified = true`


<a id="conditional-request-user-name"></a>
### `request.user.name`
- Impact: This narrows who is allowed to start the policy path.
- Graph Change: Before: broad start nodes like `OCIUser/OCIGroup/OCIDynamicGroup -> OCITarget` can all qualify. After: only condition-matching principals remain as start nodes; target node types usually stay the same.
- Example Policy: `Allow group IAMBreakGlass to manage users in tenancy where request.user.name = 'alice@example.com'`


<a id="conditional-request-utc-timestamp"></a>
### `request.utc-timestamp`
- Impact: This makes the statement active only during specific UTC times.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can be valid at any time once scope matches. After: same node types remain, but the edge is active only when the UTC time check passes.
- Example Policy: `Allow group Contractors to manage instance-family in tenancy where request.utc-timestamp before '2026-12-31T23:59:00Z'`


<a id="conditional-request-utc-timestamp-day-of-month"></a>
### `request.utc-timestamp.day-of-month`
- Impact: This makes the statement active only during specific UTC times.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can be valid at any time once scope matches. After: same node types remain, but the edge is active only when the UTC time check passes.
- Example Policy: `Allow group ComplianceAuditors to read all-resources in tenancy where request.utc-timestamp.day-of-month = '1'`


<a id="conditional-request-utc-timestamp-day-of-week"></a>
### `request.utc-timestamp.day-of-week`
- Impact: This makes the statement active only during specific UTC times.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can be valid at any time once scope matches. After: same node types remain, but the edge is active only when the UTC time check passes.
- Example Policy: `Allow group WorkWeek to manage instance-family in tenancy where any {request.utc-timestamp.day-of-week in ('monday', 'tuesday', 'wednesday', 'thursday', 'friday')}`


<a id="conditional-request-utc-timestamp-month-of-year"></a>
### `request.utc-timestamp.month-of-year`
- Impact: This makes the statement active only during specific UTC times.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can be valid at any time once scope matches. After: same node types remain, but the edge is active only when the UTC time check passes.
- Example Policy: `Allow group SummerInterns to manage instance-family in tenancy where any {request.utc-timestamp.month-of-year in ('6', '7', '8')}`


<a id="conditional-request-utc-timestamp-time-of-day"></a>
### `request.utc-timestamp.time-of-day`
- Impact: This makes the statement active only during specific UTC times.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can be valid at any time once scope matches. After: same node types remain, but the edge is active only when the UTC time check passes.
- Example Policy: `Allow group DayShift to manage instance-family in tenancy where request.utc-timestamp.time-of-day between '17:00:00Z' and '01:00:00Z'`


<a id="conditional-target-bastion-session-username"></a>
### `target.bastion-session.username`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIBastionSession` only for resources that match the condition.
- Example Policy: `Allow group SalesAdmins to manage bastion-session in compartment SalesApps where target.bastion-session.username = 'opc'`


<a id="conditional-target-bastion-name"></a>
### `target.bastion.name`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIBastion` only for resources that match the condition.
- Example Policy: `Allow group BastionAdmins to manage bastion in compartment Security where target.bastion.name = 'prod-bastion'`


<a id="conditional-target-bastion-ocid"></a>
### `target.bastion.ocid`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIBastion` only for resources that match the condition.
- Example Policy: `Allow group BastionAdmins to manage bastion in compartment Security where target.bastion.ocid = 'ocid1.bastion.oc1..aaaaexamplebastion'`


<a id="conditional-target-compartment-id"></a>
### `target.compartment.id`
- Impact: This narrows target scope to a compartment branch, including descendant compartments.
- Graph Change: Before: `OCIPrincipal -> OCIResource` can end anywhere in a broader compartment scope. After: end nodes are limited to resources in the matching compartment and its descendants.
- Example Policy: `Allow group PlatformAdmins to manage instance-family in tenancy where target.compartment.id = 'ocid1.compartment.oc1..aaaaapps'`


<a id="conditional-target-compartment-name"></a>
### `target.compartment.name`
- Impact: This narrows target scope to matching compartment locations.
- Graph Change: Before: `OCIPrincipal -> OCIResource` can end across broader location scope. After: end nodes are narrowed to resources tied to the matching compartment location.
- Example Policy: `Allow group PlatformAdmins to manage instance-family in tenancy where target.compartment.name = 'AppTeam'`


<a id="conditional-target-credential-type"></a>
### `target.credential.type`
- Impact: This narrows target-side matches by a property value (type, scope, operation, or DNS field).
- Graph Change: Before: `OCIPrincipal -> service target` can include many records/resources in that service. After: same start node types remain, but target-side nodes/edges are reduced to items with matching property values.
- Example Policy: `Allow group IdentityAdmins to manage users in tenancy where target.credential.type = 'api-key'`


<a id="conditional-target-desktop-id"></a>
### `target.desktop.id`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIDesktop` only for resources that match the condition.
- Example Policy: `Allow group DesktopOps to manage desktop in compartment EndUserVDI where target.desktop.id = 'ocid1.desktop.oc1..aaaaexampledesktop'`


<a id="conditional-target-desktoppool-id"></a>
### `target.desktoppool.id`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIDesktopPool` only for resources that match the condition.
- Example Policy: `Allow group DesktopUsers to use published-desktops in compartment EndUserVDI where target.desktoppool.id = 'ocid1.desktoppool.oc1..aaaaexamplepool'`


<a id="conditional-target-desktoppool-name"></a>
### `target.desktoppool.name`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIDesktopPool` only for resources that match the condition.
- Example Policy: `Allow group DesktopUsers to use published-desktops in compartment EndUserVDI where target.desktoppool.name = 'FinancePool'`


<a id="conditional-target-dns-domain-name"></a>
### `target.dns-domain.name`
- Impact: This narrows target-side matches by a property value (type, scope, operation, or DNS field).
- Graph Change: Before: `OCIPrincipal -> service target` can include many records/resources in that service. After: same start node types remain, but target-side nodes/edges are reduced to items with matching property values.
- Example Policy: `Allow group DNSOperators to use dns in compartment SharedNet where target.dns-domain.name = 'example.com'`


<a id="conditional-target-dns-record-type"></a>
### `target.dns-record.type`
- Impact: This narrows target-side matches by a property value (type, scope, operation, or DNS field).
- Graph Change: Before: `OCIPrincipal -> service target` can include many records/resources in that service. After: same start node types remain, but target-side nodes/edges are reduced to items with matching property values.
- Example Policy: `Allow group DNSOperators to use dns in compartment SharedNet where target.dns-record.type = 'A'`


<a id="conditional-target-dns-zone-apex-label"></a>
### `target.dns-zone.apex-label`
- Impact: This narrows target-side matches by a property value (type, scope, operation, or DNS field).
- Graph Change: Before: `OCIPrincipal -> service target` can include many records/resources in that service. After: same start node types remain, but target-side nodes/edges are reduced to items with matching property values.
- Example Policy: `Allow group DNSOperators to manage dns-zones in compartment SharedNet where target.dns-zone.apex-label = 'service'`


<a id="conditional-target-dns-zone-destination-compartment-id"></a>
### `target.dns-zone.destination-compartment.id`
- Impact: This narrows target scope to matching compartment locations.
- Graph Change: Before: `OCIPrincipal -> OCIResource` can end across broader location scope. After: end nodes are narrowed to resources tied to the matching compartment location.
- Example Policy: `Allow group DNSOperators to manage dns-zones in tenancy where target.dns-zone.destination-compartment.id = 'ocid1.compartment.oc1..aaaadestination'`


<a id="conditional-target-dns-zone-id"></a>
### `target.dns-zone.id`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIDNSZone` only for resources that match the condition.
- Example Policy: `Allow group DNSOperators to manage dns-zones in compartment SharedNet where target.dns-zone.id = 'ocid1.dnszone.oc1..aaaaexamplezone'`


<a id="conditional-target-dns-zone-name"></a>
### `target.dns-zone.name`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIDNSZone` only for resources that match the condition.
- Example Policy: `Allow group DNSOperators to manage dns-zones in compartment SharedNet where target.dns-zone.name = 'example.com'`


<a id="conditional-target-dns-zone-parent-domain"></a>
### `target.dns-zone.parent-domain`
- Impact: This narrows target-side matches by a property value (type, scope, operation, or DNS field).
- Graph Change: Before: `OCIPrincipal -> service target` can include many records/resources in that service. After: same start node types remain, but target-side nodes/edges are reduced to items with matching property values.
- Example Policy: `Allow group DNSOperators to manage dns-zones in compartment SharedNet where target.dns-zone.parent-domain = 'example.com'`


<a id="conditional-target-dns-zone-source-compartment-id"></a>
### `target.dns-zone.source-compartment.id`
- Impact: This narrows target scope to matching compartment locations.
- Graph Change: Before: `OCIPrincipal -> OCIResource` can end across broader location scope. After: end nodes are narrowed to resources tied to the matching compartment location.
- Example Policy: `Allow group DNSOperators to manage dns-zones in tenancy where target.dns-zone.source-compartment.id = 'ocid1.compartment.oc1..aaaasource'`


<a id="conditional-target-dns-scope"></a>
### `target.dns.scope`
- Impact: This narrows target-side matches by a property value (type, scope, operation, or DNS field).
- Graph Change: Before: `OCIPrincipal -> service target` can include many records/resources in that service. After: same start node types remain, but target-side nodes/edges are reduced to items with matching property values.
- Example Policy: `Allow group DNSOperators to use dns in compartment SharedNet where target.dns.scope = 'private'`


<a id="conditional-target-domain-id"></a>
### `target.domain.id`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIDomain` only for resources that match the condition.
- Example Policy: `Allow group IdentityDomainAdmins to manage domains in tenancy where target.domain.id = 'ocid1.domain.oc1..aaaaexampledomain'`


<a id="conditional-target-domain-name"></a>
### `target.domain.name`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIDomain` only for resources that match the condition.
- Example Policy: `Allow group IdentityDomainAdmins to manage domains in tenancy where target.domain.name = 'PrimaryDomain'`


<a id="conditional-target-dynamic-group-id"></a>
### `target.dynamic-group.id`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIDynamicGroup` only for resources that match the condition.
- Example Policy: `Allow group IdentityAdmins to manage dynamic-groups in tenancy where target.dynamic-group.id = 'ocid1.dynamicgroup.oc1..aaaaexampledg'`


<a id="conditional-target-dynamic-group-name"></a>
### `target.dynamic-group.name`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIDynamicGroup` only for resources that match the condition.
- Example Policy: `Allow group IdentityAdmins to manage dynamic-groups in tenancy where target.dynamic-group.name = 'WebServers'`


<a id="conditional-target-group-id"></a>
### `target.group.id`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIGroup` only for resources that match the condition.
- Example Policy: `Allow group IdentityAdmins to manage groups in tenancy where target.group.id = 'ocid1.group.oc1..aaaaexamplegroup'`


<a id="conditional-target-group-member"></a>
### `target.group.member`
- Impact: This ties access to whether the request user is actually a member of the target group.
- Graph Change: Before: `OCIPrincipal -> OCIGroup` paths can include many group targets in scope. After: end nodes are narrowed to groups whose membership state matches the condition.
- Example Policy: `Allow group GroupAdmins to use groups in tenancy where target.group.member = true`


<a id="conditional-target-group-name"></a>
### `target.group.name`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIGroup` only for resources that match the condition.
- Example Policy: `Allow group IdentityAdmins to manage groups in tenancy where target.group.name = 'SecurityAdmins'`


<a id="conditional-target-job-operation"></a>
### `target.job.operation`
- Impact: This narrows target-side matches by a property value (type, scope, operation, or DNS field).
- Graph Change: Before: `OCIPrincipal -> service target` can include many records/resources in that service. After: same start node types remain, but target-side nodes/edges are reduced to items with matching property values.
- Example Policy: `Allow group TerraformOps to manage orm-jobs in compartment IaC where any {target.job.operation = 'PLAN', target.job.operation = 'APPLY'}`


<a id="conditional-target-key-id"></a>
### `target.key.id`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIKey` only for resources that match the condition.
- Example Policy: `Allow group KMSAdmins to manage keys in compartment Security where target.key.id = 'ocid1.key.oc1..aaaaexamplekey'`


<a id="conditional-target-loggroup-id"></a>
### `target.loggroup.id`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCILogGroup` only for resources that match the condition.
- Example Policy: `Allow group LoggingAdmins to manage log-groups in compartment Observability where target.loggroup.id = 'ocid1.loggroup.oc1..aaaaexampleloggroup'`


<a id="conditional-target-policy-autoupdate"></a>
### `target.policy.autoupdate`
- Impact: This is mainly a runtime gate, so offline graph builds usually cannot fully prove it true or false.
- Graph Change: Before: `OCIPrincipal -> OCITarget` appears when statement scope matches. After: node types usually stay the same, but the edge is marked conditional/unresolved instead of being confidently kept or removed.
- Example Policy: `Allow group PolicyAdmins to manage policies in tenancy where target.policy.autoupdate = true`


<a id="conditional-target-policy-id"></a>
### `target.policy.id`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIPolicy` only for resources that match the condition.
- Example Policy: `Allow group PolicyAdmins to manage policies in tenancy where target.policy.id = 'ocid1.policy.oc1..aaaaexamplepolicy'`


<a id="conditional-target-policy-name"></a>
### `target.policy.name`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIPolicy` only for resources that match the condition.
- Example Policy: `Allow group PolicyAdmins to manage policies in tenancy where target.policy.name = 'SecurityBaseline'`


<a id="conditional-target-repo-name"></a>
### `target.repo.name`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIRepo` only for resources that match the condition.
- Example Policy: `Allow group RegistryAdmins to manage repos in tenancy where target.repo.name = 'payments/api'`


<a id="conditional-target-resource-compartment-tag"></a>
### `target.resource.compartment.tag`
- Impact: This narrows target scope to a compartment branch, including descendant compartments.
- Graph Change: Before: `OCIPrincipal -> OCIResource` can end anywhere in a broader compartment scope. After: end nodes are limited to resources in the matching compartment and its descendants.
- Example Policy: `Allow group PlatformOps to manage all-resources in tenancy where target.resource.compartment.tag.Operations.Project = 'Prod'`


<a id="conditional-target-resource-domain-id"></a>
### `target.resource.domain.id`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIIdentityDomainScopedTarget` only for resources that match the condition.
- Example Policy: `Allow group IdentityAdmins to manage users in tenancy where target.resource.domain.id = 'ocid1.domain.oc1..aaaaexampledomain'`


<a id="conditional-target-resource-domain-name"></a>
### `target.resource.domain.name`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIIdentityDomainScopedTarget` only for resources that match the condition.
- Example Policy: `Allow group IdentityAdmins to manage users in tenancy where target.resource.domain.name = 'PrimaryDomain'`


<a id="conditional-target-resource-ocid"></a>
### `target.resource.ocid`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCITargetResource` only for resources that match the condition.
- Example Policy: `Allow group SalesAdmins to manage bastion-session in compartment SalesApps where target.resource.ocid = 'ocid1.instance.oc1..aaaaexampleinstance'`


<a id="conditional-target-resource-tag"></a>
### `target.resource.tag`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCITaggedResource` only for resources that match the condition.
- Example Policy: `Allow group PlatformOps to manage all-resources in compartment AppTeam where target.resource.tag.Operations.Project = 'Prod'`


<a id="conditional-target-secret-id"></a>
### `target.secret.id`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCISecret/OCISecretBundle` only for resources that match the condition.
- Example Policy: `Allow group SecretsReaders to read secret-bundles in compartment Security where target.secret.id = 'ocid1.secret.oc1..aaaaexamplesecret'`


<a id="conditional-target-secret-name"></a>
### `target.secret.name`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCISecret/OCISecretBundle` only for resources that match the condition.
- Example Policy: `Allow group SecretsReaders to read secret-bundles in compartment Security where target.secret.name = 'db-password'`


<a id="conditional-target-stack-id"></a>
### `target.stack.id`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIORMStack` only for resources that match the condition.
- Example Policy: `Allow group TerraformOps to manage orm-stacks in compartment IaC where target.stack.id = 'ocid1.ormstack.oc1..aaaaexamplestack'`


<a id="conditional-target-tag-namespace-id"></a>
### `target.tag-namespace.id`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCITagNamespace` only for resources that match the condition.
- Example Policy: `Allow group TagAdmins to use tag-namespaces in tenancy where target.tag-namespace.id = 'ocid1.tagnamespace.oc1..aaaaexampletns'`


<a id="conditional-target-tag-namespace-name"></a>
### `target.tag-namespace.name`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCITagNamespace` only for resources that match the condition.
- Example Policy: `Allow group TagAdmins to use tag-namespaces in tenancy where target.tag-namespace.name = 'Operations'`


<a id="conditional-target-user-id"></a>
### `target.user.id`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIUser` only for resources that match the condition.
- Example Policy: `Allow group IdentityAdmins to manage users in tenancy where target.user.id = 'ocid1.user.oc1..aaaaexampleuser'`


<a id="conditional-target-user-name"></a>
### `target.user.name`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIUser` only for resources that match the condition.
- Example Policy: `Allow group IdentityAdmins to manage users in tenancy where target.user.name = 'alice@example.com'`


<a id="conditional-target-vault-id"></a>
### `target.vault.id`
- Impact: This narrows which target resources are in play for the statement.
- Graph Change: Before: `OCIPrincipal -> OCITarget` can fan out to many resources in scope. After: `OCIPrincipal -> OCIVault` only for resources that match the condition.
- Example Policy: `Allow group VaultAdmins to manage vaults in compartment Security where target.vault.id = 'ocid1.vault.oc1..aaaaexamplevault'`


<a id="conditional-target-boot-volume-kms-key-id"></a>
### `target.boot-volume.kms-key.id`
- Impact: This key is recognized by the parser, but we do not apply a deterministic filter for it yet.
- Graph Change: Before: `OCIPrincipal -> OCITarget` paths come from verb/resource scope. After: this key is treated as unresolved, so we do not apply deterministic start-node or end-node pruning yet.
- Example Policy: `Allow group ComputeOps to manage instance-family in tenancy where target.boot-volume.kms-key.id = 'ocid1.key.oc1..aaaaexamplekey'`


<a id="conditional-target-desktoppool-id-2"></a>
### `target.desktopPool.id`
- Impact: This key is recognized by the parser, but we do not apply a deterministic filter for it yet.
- Graph Change: Before: `OCIPrincipal -> OCITarget` paths come from verb/resource scope. After: this key is treated as unresolved, so we do not apply deterministic start-node or end-node pruning yet.
- Example Policy: `Allow group DesktopUsers to use published-desktops in compartment EndUserVDI where target.desktopPool.id = 'ocid1.desktoppool.oc1..aaaaexamplepool'`


<a id="conditional-target-image-id"></a>
### `target.image.id`
- Impact: This key is recognized by the parser, but we do not apply a deterministic filter for it yet.
- Graph Change: Before: `OCIPrincipal -> OCITarget` paths come from verb/resource scope. After: this key is treated as unresolved, so we do not apply deterministic start-node or end-node pruning yet.
- Example Policy: `Allow group ComputeOps to manage instance-family in tenancy where target.image.id = 'ocid1.image.oc1..aaaaexampleimage'`


<a id="conditional-nested-any-all-combinations"></a>
### Nested `any` / `all` Combinations
- Impact: This lets you combine multiple checks so you can require all conditions (`all`) or allow alternatives (`any`).
- Graph Change: Before: one condition gives a single `OCIPrincipal -> OCITarget` filter step. After: nested branches keep the same node types but only keep edges for branch combinations that evaluate true.
- Example Policy: `Allow group DNSAdmins to use dns in compartment SharedNet where all {target.dns-zone.name = 'example.com', any {target.dns-record.type = 'A', target.dns-record.type = 'AAAA'}}`

## Validation Notes

- Service-specific OCI conditional support still matters. Unsupported or unresolvable clauses can be marked unresolved.
- Use:
  - `--cond-eval` to enable conditional evaluation
  - `--drop-no-cond-perms [MODES]` to drop conditionals that resolve to no effective permissions.
    Takes comma-separated mode tokens (blank/bare flag defaults to `all`):
    - `time` — drop only time-based conditionals with no effective permissions.
    - `general` — drop non-time conditionals with no effective permissions (also gates dropping
      conditionals that evaluate to an impossible/always-false condition).
    - `all` — both of the above.
- Compare exports with and without condition evaluation to understand net graph deltas for your tenancy.
- Example policy syntax above was aligned to OCI policy references for the matching services and conditional families, including:
  - [Policy Reference (General Variables)](https://docs.oracle.com/en-us/iaas/Content/Identity/Reference/policyreference.htm)
  - [Advanced Policy Features (conditions, request.permission/request.operation, time, network source)](https://docs.oracle.com/en-us/iaas/Content/Identity/Concepts/policyadvancedfeatures.htm)
  - [Using Tags to Manage Access](https://docs.oracle.com/en-us/iaas/Content/Tagging/Tasks/managingaccesswithtags.htm)
  - [Bastion IAM Policies](https://docs.oracle.com/en-us/iaas/Content/Bastion/Reference/bastionpolicyreference.htm)
  - [DNS Policy Reference](https://docs.oracle.com/en-us/iaas/Content/Identity/policyreference/dnspolicyreference.htm)
  - [IAM with Identity Domains Policy Reference](https://docs.oracle.com/en-us/iaas/Content/Identity/policyreference/iampolicyreference.htm)
  - [Vault/Key/Secret Policy Reference](https://docs.oracle.com/en-us/iaas/Content/Identity/Reference/keypolicyreference.htm)
  - [Resource Manager Policy Reference](https://docs.oracle.com/en-us/iaas/Content/Identity/policyreference/resourcemanagerpolicyreference.htm)
  - [Logging Policy Reference](https://docs.oracle.com/en-us/iaas/Content/Identity/Reference/loggingpolicyreference.htm)
  - [Container Registry Policy Reference](https://docs.oracle.com/en-us/iaas/Content/Identity/policyreference/registrypolicyreference.htm)
  - [Secure Desktops Policies](https://docs.oracle.com/en-us/iaas/secure-desktops/policies.htm)
