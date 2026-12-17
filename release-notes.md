# Release Notes

## Release 3.2.1 STS <a href="#release-3.2.0-sts" id="release-3.2.0-sts"></a>

December 17, 2026

### Known Issues

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot
* kubectl port-forward fails with Portainer kubeconfig in some configurations

**Known issues with Podman**

* Podman 5 and 6 are supported in rootful mode only
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* On Podman 6, a stack deployed from a Git repository with relative path volumes deploys, but its stack details page shows no containers

**Known issues with Talos clusters managed by Omni**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster

### New in this release

#### Security

* Fixed LDAP and OAuth logins so an external username can only sign in as the Portainer user with exactly that name
* Fixed the five-minute lockdown of an uninitialised Portainer instance so it also applies to all API requests
* Added access control enforcement on container commit, so users can only commit containers they can access
* Updated Go dependencies across server-ee, agent, compose-unpacker, portainer-updater and helper-reset-password:
  * Go toolchain to 1.27.5 (CVE-2026-97044, CVE-2026-97047, CVE-2026-97048, CVE-2026-97049, CVE-2026-97050, CVE-2026-97053)
  * golang.org/x/net to 0.64.0 (CVE-2026-97044, CVE-2026-97047)
  * golang.org/x/crypto to 0.60.0 (GO-2026-5932)
  * github.com/go-openapi/swag/yamlutils to 0.27.1 (CVE-2026-85280)

#### Bug fixes

* Fixed the Update policy button staying disabled after editing an entry in an existing Docker registry access policy, which stopped changes such as adding users from being saved

## Release 3.2.0 STS <a href="#release-3.2.0-sts" id="release-3.2.0-sts"></a>

December 10, 2026

### Breaking Changes

* **Custom templates now follow their access control, including for the user who created them.** A non-administrator who created a custom template no longer sees it in the templates list, and can no longer re-fetch it from Git, once its access control is set to administrators only, or restricted to other users or teams. Templates that are public, or shared with the user or one of their teams, work as before. Administrators and Edge administrators still see every custom template, and users whose role lets them update environment settings, such as Environment administrators, now see every template in the templates list too. To give a creator access again, an administrator adds the creator, or one of their teams, to the template's access control.
* **Edge IDs can no longer contain path operators such as slashes.** An Edge agent whose Edge ID contains path operators is refused when it first connects, so no environment is created or associated for it; change the agent's `EDGE_ID` and redeploy it. Devices that were already associated before the upgrade keep connecting and deploying Edge stacks, but per-device configs matched by Edge ID are no longer applied to them, while configs matched by Edge group still are. Devices using the Edge ID that Portainer generates are not affected. To restore per-device configs on an affected device, re-add it as a new environment with an Edge ID that has no path operators.
* **Git Helm stacks no longer accept `file://` chart dependencies that point outside the Git repository.** Kubernetes Git Helm stacks are rejected on create, update and redeploy, including GitOps updates, for both relative and absolute paths. Helm Edge stacks with an absolute path fail to deploy once the agent is updated. To fix an affected stack, vendor the dependency into the chart's `charts/` folder or pull it from a Helm repository.
* **Consoles and shells can fail to open behind an HTTPS reverse proxy that rewrites the `Host` header.** If users reach Portainer over HTTPS through a reverse proxy that passes Portainer its own address as the `Host` header (for example nginx `proxy_pass` without `proxy_set_header Host $host`), console, attach and kubectl shell sessions no longer open in Chrome, Edge and other Chromium-based browsers, and Portainer logs `CSRF check failed: cookie-authenticated WebSocket upgrade`. Proxies that strip the `Origin` header break these sessions too, even with `CSRF_ALLOW_NO_ORIGIN`. Set `TRUSTED_ORIGINS` to the address users browse to, such as `https://portainer.example.com`, or forward the original `Host` header. Setups that already set `TRUSTED_ORIGINS` are not affected.
* **Edge agent update schedules that use a private registry now need the agent image tag to match the target version exactly.** Creating or editing an update schedule, in the form or the API, now rejects an agent image tagged anything else, such as `3.2.0-custom`, `3.2.0-alpine` or `latest`, or with no tag or only a digest (`image@sha256:…`), all of which 3.1 accepted. The form only disables the save button without saying why. Schedules saved before the upgrade still run as saved, but can't be edited until their agent image uses the exact tag. If you mirror the agent image into your own registry, tag it with the exact version, for example `registry:5000/portainer/agent:3.2.0`, optionally pinned with a digest.

### Deprecation notice

* Deprecated the GET /gitops/sources/{id}/credential API endpoint. It still works in this release, but will be removed in a future release

### Known issues

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot
* kubectl port-forward fails with Portainer kubeconfig in some configurations

**Known issues with Podman**

* Podman 5 and 6 are supported in rootful mode only
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* On Podman 6, a stack deployed from a Git repository with relative path volumes deploys, but its stack details page shows no containers

**Known issues with Talos clusters managed by Omni**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster

### New in this release

#### Security

* Added enforcement of origin checks on cookie-authenticated WebSocket connections (container console, exec and attach, pod and kubectl shells). See `TRUSTED_ORIGINS` under Breaking Changes
* Stopped forwarding the Portainer session cookie to the agent on console, exec, attach and pod shell connections
* Restricted the temporary proxy used while deploying to agent environments to local connections
* Restricted the post-login redirect to Portainer pages. Browser sessions can no longer open workload proxy, exec, attach, port-forward or WebSocket streams through Portainer's environment proxy
* Upgraded `github.com/containerd/containerd/v2` to 2.2.10, fixing CVE-2026-95837 and CVE-2026-95839; `golang.org/x/net` to 0.62.0, fixing CVE-2026-78661; `github.com/klauspost/compress` to 1.20.2, fixing CVE-2026-116591; and `kubectl` in the kubectl shell image to 1.37.4, fixing CVE-2026-78663, CVE-2026-78661 and CVE-2026-97045
* Tightened the Content-Security-Policy so the Portainer UI only loads scripts and fonts from, and only sends network requests to, the Portainer server, and no longer loads any third-party scripts
* Changed the agent to verify a caller's signature before trusting its public key. Portainer and the agent now log a warning at startup when `AGENT_SECRET` is not set
* Added access control enforcement to custom template Git re-fetch
* Hid stack webhook URLs from users who cannot update the stack
* Changed session and kubeconfig tokens to be signed with HMAC-SHA384 instead of HMAC-SHA256. Kubeconfig files issued before the upgrade keep working, and a KubeSecretKey set through PUT /settings must now be at least 48 bytes
* Docker Compose stacks that declare a `provider` service are now rejected
* Hid the Edge ID and Edge key of Edge environments from users who are not administrators or Edge administrators
* Added enforcement of environment access when listing the registries bound to a Kubernetes environment's `default` namespace
* Restricted the agent's own websocket routes through the Docker proxy to administrators
* Changed the self-signed TLS certificates generated by Portainer and the Agent to use ECDSA P-384 keys (previously P-256 for Portainer and RSA-2048 for the Agent)
* Added access control enforcement on container recreate
* Added access control enforcement on the container GPU settings route
* Added enforcement of destination environment access on stack migration
* Added enforcement of stack and environment access on the stack image status check
* Replaced raw Git server errors with short Portainer messages. The original error is written to the server log
* Restricted add-on background scripts (service workers) to the add-on's own pages
* Upgraded the d2k image Portainer installs to 1.3.2, fixing CVE-2026-78661 and CVE-2026-97045
* Added enforcement of the correct environment type when calling environment proxy api routes
* Changed environment permission checks to use only the request path
* Hardened the activity and authentication logs: values are now escaped in syslog output so they can't break or forge messages, secrets inside lists and query strings are redacted, and CSV exports are protected against formula injection
* Hardened Edge ID validation on Edge agent connections. On upgraded installs, we recommend enabling _Enforce use of Portainer generated Edge ID_ (Settings → Edge Compute), then deleting and recreating any Edge environment that has not yet completed its first connection. \[BE-13765]
* Edge IDs that contain path operators are now rejected. See Breaking Changes
* Git Helm stacks, the Git Helm dry run and Helm Edge stacks now reject `file://` chart dependencies outside the Git repository. See Breaking Changes
* Closing an Edge tunnel now revokes its credentials
* Restricted Podman's own API to administrators, so environment security settings now apply on Podman environments
* Portainer now removes the service accounts, role bindings and scoped kubeconfigs it created when a Kubernetes environment is deleted, provided the cluster is reachable
* Policies now reach an Edge environment only once it is trusted
* Aligned Docker and agent operation permissions with the operation Docker actually runs
* Restricted changing a Public resource control to a non-public one to administrators

#### Features

* Improved the performance of Kubernetes requests to Edge environments, including the namespace list and concurrent requests from several users
* Added notes to the Edge Stack Environments tab: Pending environments show when the agent last checked in and whether the environment is down, and stacks with "Retry deployment" on say when a failing deployment's error will appear
* Added a `Retrying` value (14) to the per-environment Edge Stack status returned by the API. Integrations that poll Edge Stack status should handle it
* Added a "Retrying" Edge Stack environment status that shows the failing step and the latest error while a deployment with "Retry deployment" on is being retried. The Edge Stacks list shows the number of retrying environments, with their errors on hover
* Added a Retry action to failed Edge update schedules that pre-fills a new schedule for the environments that didn't update
* Added progress details to add-on installs, upgrades and uninstalls: what is happening, how long the operation has been running, and a warning when it takes longer than expected
* Added the ability to drag folders from a source's file tree onto a GitOps workflow artifact, or onto the artifacts column to create a new artifact

#### Bug Fixes

* Fixed Kubernetes Edge Stacks that failed on an image pull reporting only `context deadline exceeded` instead of the pull error (e.g. `ErrImagePull` and the missing image)
* Fixed Edge Stack errors showing raw Docker log frame bytes instead of readable container logs
* Fixed remote Edge agent updates being marked failed after about 5 minutes when the image pull was slow, even though the update later succeeded. Updates now fail from the updater's own report, or after 30 minutes without progress. Schedules already showing this error turn successful once the agent reports the target version
* Fixed creating a Kubernetes namespace with a registry selected sometimes leaving the namespace without access to that registry, while still reporting success
* Fixed field labels in repeatable form rows rendering taller than the input beside them
* Fixed external stacks on the Docker Stacks list all sharing the same ID, which could cause rows to be dropped or repeated
* Removed a dead `html5shim.googlecode.com` script reference from the Portainer UI that could cause Chrome to flag Portainer as a dangerous site
* Fixed Portainer crashing and restarting when several Git-based custom templates were fetched at the same time
* Fixed the custom template edit page and deploy form failing to load for templates created or updated through the API without variables
* Fixed the access control form saying no teams or users had been created when they existed but had no access to the environment; it now says so and links to the environment's access settings
* Fixed Swarm stacks pulling images without registry credentials (tasks failing with `No such image`) when the registry URL saved in Portainer included a project path, such as `harbor.example.com/team-a`
* Fixed the GitOps source polling interval field accepting day units (e.g. `7d`) that the server then rejected on save; the field now only accepts `h`, `m` and `s` (e.g. `168h`)
* Fixed administrators being unable to show Docker Hub (anonymous) again after hiding it for all users, because its row disappeared from the Registries list
* Fixed Swarm stack updates being marked as failed (e.g. `deployment failed: task: non-zero exit (137)`) when a service had an older failed task in its history, even though Swarm had applied the update (affects 2.44.0 and later)
* Fixed Edge Stacks with "Pre-pull images" on and "Retry deployment" off retrying a failed image pull silently for up to a week. They now report the pull error on the first failure
* Fixed remote Edge agent updates being reported as successful while the agent was still on a different version. The environment is now marked failed with the reported and target versions
* Fixed Edge update and rollback schedules accepting an agent image whose tag didn't match the target version, which could silently downgrade agents. Such schedules are now rejected
* Fixed one environment with a stuck remote update blocking new update schedules for its whole group. An environment with no update progress for 7 days can now be taken over by a new schedule
* Fixed Edge update schedules being saved when the agent or updater image didn't exist in the selected registry, so the update failed on every device. Such schedules are now rejected with an error naming the missing image
* Fixed upgrading an add-on from its Configuration tab keeping the previous chart version's default image tag, so the new version kept running the old image
* Fixed the disabled Add new tooltip on GitOps Workflows giving no way to reach the Edge Compute settings. Portainer administrators now get a link, and Edge administrators are told to ask a Portainer administrator
* Fixed the activity and authentication log keyword search treating the keyword as a regular expression, and the activity log CSV export ignoring the active filters
* Fixed Kubernetes setup and registry policy Jobs ignoring the kubectl shell image setting, which stopped policies applying on air-gapped or mirrored installs
* Fixed the Edge mTLS certificate details, both the global and the per-environment certificate, returning an empty response when the certificate used an Ed25519 or P-224 key
* Fixed Helm Edge stacks silently loading a different values file when a `${PORTAINER_EDGE_GROUP}` path resolved to an edge group name containing `/`, `\` or `|`, or named `.` or `..`. Such names now fail the deploy with a clear error
* Fixed `${PORTAINER_EDGE_GROUP}` resolving to a random edge group, or to a group the Edge stack does not target, when a device belonged to several edge groups. It now resolves to the first of the stack's edge groups that contains the device
* Fixed Helm Edge stacks accepting names that are not valid Helm release names (underscores, a trailing `-`, or longer than 48 characters) and then failing to deploy on every environment. Such names are now rejected at creation
* Fixed environment variables named `HELM_*` on a Kubernetes Edge stack changing how it deployed. They could turn a manifest stack into a Helm release, override the stack's Helm options, or make Git Helm stacks fail
* Fixed stacks keeping a deleted registry selected, which made later redeploys and GitOps updates pull images without registry credentials (failing with `No such image` on nodes without a cached copy)
* Fixed GitOps workflow artifacts declared with a file pattern (e.g. `nginx-*/compose.yaml`) showing a false "file not found" error status

## Release 3.1.0 STS <a href="#release-3.1.0-sts" id="release-3.1.0-sts"></a>

November 19, 2026

### Breaking Changes

* **`curl` removed from the kubectl shell image.** `curl` and its libraries were removed from the kubectl shell image to cut the OS-package vulnerabilities they brought in. Upgraded installs keep their existing kubectl shell image until it is updated with `--kubectl-shell-image` (or `KUBECTL_SHELL_IMAGE`) or through `PUT /api/settings`; new installs get the new image. Anyone who runs commands or scripts in the kubectl shell that call `curl` now gets `curl: not found`. Use `wget` instead, which is still included through busybox, or point `--kubectl-shell-image` at your own image if you need `curl`
* **FIPS mode: backup schedules need a password.** In FIPS mode, Portainer now refuses to write or read unencrypted backups, because an unencrypted copy of the database isn't FIPS-compliant. Existing S3, Azure or local backup schedules with no password stop running after the upgrade, with only a warning in the server log. Saving one of these schedules, or running a backup on demand without a password, returns 400. Restoring an unencrypted, legacy-format or non-FIPS backup also returns 400. After upgrading, set a backup password on each schedule and keep it somewhere safe, because restoring needs it
* **Stacks can only use networks the user has access to.** Non-administrators could previously attach containers and stacks to Docker networks they had no access to, which bypassed network access control. Now, a non-administrator's Compose or Swarm stack that uses such a network (as `external`, through `network_mode`, or as a build `network`) fails on start, update, Git redeploy and auto-update. A container create that names the network fails with "forbidden to join this network". This mostly affects stacks that use a shared network created by an administrator or outside Portainer. Grant the users or teams access to the network through its access control, or have an administrator deploy the stack
* **In-app updates pull a specific version.** In-app updates on Docker standalone and Swarm used to pull the `latest` tag, which on Kubernetes could report success without changing anything. They now pull the exact Portainer version tag, for example `portainer/portainer-ee:3.1.0`. Installs that pull images through a private registry mirror or proxy need that version tag mirrored, or the update fails. `POST /api/system/update` now returns 500 when no newer version is available
* **Kubernetes permissions follow each user's role (since 2.45.0).** Portainer used to carry out some Kubernetes actions with the agent's cluster-wide permissions, so a user's role wasn't always enforced. It now uses each user's own ServiceAccount, limited to the namespaces their role covers.
  * **Who is affected:** users other than administrators and environment administrators.
  * **What fails:** these actions now fail with a Kubernetes "forbidden" error if they include cluster-scoped resources, custom resources that Portainer's roles don't grant (for example a cert-manager `Certificate`), or resources in namespaces the user can't access:
    * manifest stack deploys, updates and removals;
    * Git and webhook redeploys;
    * application rolling restarts;
    * Helm charts deployed from Git.
  * **Stacks created before the upgrade** are affected when they're updated or redeployed.
  * **Access outside their namespaces:** Operators, Helpdesk, Read-only and Standard users also lose access they previously had outside their namespaces, including to system namespaces.
  * **Read-only and Helpdesk users can no longer view secret values** in the UI or the API, or read secrets with kubectl or a kubeconfig. Helm release values, manifests and notes are hidden from them, and the helm CLI no longer works to list releases.
  * **What to do:** for deployments that fail with “forbidden”, have an administrator deploy those resources, or grant the extra permissions in the cluster. For Read-only and Helpdesk users who need to read secrets, give them a role that allows it in that namespace, such as Standard user or Operator. See [Kubernetes roles and bindings](advanced/kubernetes-roles-and-bindings.md) for the current roles and how to extend them.

### Known Issues <a href="#known-issues" id="known-issues"></a>

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot
* kubectl port-forward fails with Portainer kubeconfig in some configurations

**Known issues with Podman**

* Support for only CentOS 9, Podman 5 rootful
* Auto onboarding a Podman environment defaults to “Standard” and not “Podman”
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)

**Known issues with Talos clusters managed by Omni**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster

### New in this Release

**Security**

* Fixed `GET /stacks` returning stacks from environments the user cannot access. Non-admin users could list Public stacks, including their stored environment variables and Git configuration, on any environment; the list is now filtered by environment access as well as stack access control
* Fixed non-administrators being able to mount the Docker socket through the Compose `use_api_socket` option. The stack validator now rejects it when bind mounts are disabled for regular users
* Fixed the Compose stack validator skipping services that use `profiles:` and not checking `include:`. Non-administrator stack restrictions now apply to every service whatever its profile, `include` is rejected when bind mounts are disabled for regular users, and the SSRF policy checks on build-context and image-registry URLs, including for Edge stacks, also cover profiled services
* Fixed stack updates authorizing against a caller-chosen environment. `PUT /stacks/{id}`, `POST /stacks/{id}/git` and `PUT /stacks/{id}/git/redeploy` now return 403 when `endpointId` differs from the environment the stack already belongs to, so users can no longer update, re-source or redeploy stacks on environments they cannot access
* Fixed Git stack redeploy disclosing another environment’s stored stack environment variables. `PUT /stacks/{id}/git/redeploy` now rejects an `endpointId` that differs from the environment the stack already belongs to, so a user can no longer redeploy a stack they cannot access and read its stored `Env` values in the response
* Restricted joining Docker networks to users with access to them. Non-administrators can no longer attach to a network they cannot access through container create (`HostConfig.NetworkMode`, `NetworkingConfig.EndpointsConfig`), service create and update, image build (`networkmode`), or Compose and Swarm stack create, update, start, migrate, Git redeploy and auto-update (external networks, stack networks whose name matches an existing network, `network_mode` and build `network`)
* Fixed Docker network connect and disconnect checking only the network in the URL. Non-administrators now also need access to the container named in the request body, so they can no longer connect or disconnect containers they cannot access
* Fixed Docker network authorization ignoring `EndpointSettings.NetworkID`. Container create and network connect now also check the network named by `NetworkID`, so non-administrators can no longer use it to join a network they cannot access
* Fixed Docker proxy access checks using the wrong resource ID when the URL has extra path segments. Container, network (including connect and disconnect) and volume requests with a slash in the ID, and config and secret updates, are now authorized against the full ID instead of being skipped or checked against the last path segment
* Fixed the `/websocket/attach` and `/websocket/exec` endpoints bypassing container access control. Non-administrators can now attach to or exec into only the containers they can access, and are refused with a 403 otherwise
* Fixed `PUT /endpoints/{id}/forceupdateservice` skipping the service's resource control. Non-administrators can now force-update only the Swarm services they can access, and get a 404 for both inaccessible and missing services
* Fixed a deleted user's Kubernetes access surviving deletion. Deleting a user now removes them from Kubernetes and Docker RBAC policies and namespace access, deletes their service account so their token stops working, and stops policy charts from recreating it
* Fixed Kubernetes RBAC policies giving users access in Portainer to namespaces the cluster denies them: team namespaces when a least-privilege policy also grants the user directly, and a restricted `default` namespace. These no longer appear in namespace and resource lists or Helm release access, and scoped kubeconfig requests for them return 403
* Restricted orphaned stack listing to Portainer administrators. `GET /stacks` with `IncludeOrphanedStacks` now returns 403 for every other role, so environment administrators, operators, helpdesk users and edge administrators can no longer list orphaned stacks from deleted environments
* Fixed `GET /stacks` skipping per-environment access checks for roles other than Portainer administrator. Environment administrators, operators and helpdesk users could list Swarm stacks on other environments through the `SwarmID` filter, and edge administrators could list stacks on environments they cannot access
* Restricted GitOps workflows to environments and namespaces the user can access. `GET /gitops/workflows`, `/gitops/workflows/summary`, `/gitops/workflows/{id}` and source workflow counts no longer show workflows on inaccessible environments (including through the `default` namespace fallback) and Kubernetes workflows require access to every namespace they deploy into; detaching or destroying a workflow also requires access to its environment, permission to delete stacks there and access to the stack or its namespace
* Fixed `GET /gitops/sources/{id}/workflows` listing workflows on environments the user cannot access. The list is now filtered by environment access, Docker stack access and Kubernetes namespace access, and Edge stack and reconciled deployment workflows are shown only to administrators and edge administrators
* Fixed stack start and stop acting on a different environment from the one authorized. `POST /stacks/{id}/start` and `POST /stacks/{id}/stop` now return 403 when `endpointId` is not the stack's own environment, except for administrators (and edge administrators) acting on orphaned stacks, so users can no longer stop or overwrite same-named stacks elsewhere
* Enforced encrypted backups in FIPS mode. A FIPS-enabled server now refuses to create a backup without a password, and returns 400 when asked to restore a backup that is unencrypted, uses the legacy format or came from a non-FIPS server, without changing anything on the instance
* Added password protection for local scheduled backups and required a backup password in FIPS mode. In FIPS mode, saving an S3, Azure or local schedule or running an S3, Azure or local backup on demand without a password returns 400, and an existing schedule with no password is paused until one is set
* Switched the FIPS kubectl shell image to the `kubectl-1.37-fips` package, fixing CVE-2026-39821, CVE-2026-56857 and CVE-2026-78663 (Critical)
* Updated the non-FIPS kubectl shell image to upgrade its Alpine packages at build time, and removed `curl` and its libraries from it
* Restricted the files sent to edge devices for Git-based Helm Edge Stacks. Each environment now receives only the chart directory, its local `file://` dependency charts and its own resolved values files, instead of the whole repository
* Fixed Git-based Helm Edge Stacks loading local chart dependencies from outside the repository. Relative `file://` dependencies in `Chart.yaml` or `requirements.yaml` that resolve outside the repository are now rejected on stack create and update, when sending the stack to agents, and by the agent before deploying
* Fixed per-device Helm values files for Git-based Helm Edge Stacks accepting Edge IDs that change the file path. An Edge ID of `.` or `..`, or containing `/`, `\` or `|`, is now rejected when resolving `${PORTAINER_EDGE_ID}`, so a device can no longer load another device's values file

**Features**

* Added file patterns to GitOps workflow artifacts. Compose and manifest artifacts accept glob paths such as `manifests/**/*.yaml`, which are stored as declared and re-evaluated against the repository on every update, and the file preview shows each matching file, while Helm artifacts reject patterns
* Added drag and drop to create GitOps workflow artifacts. Dropping a file onto empty space or the Add artifact button in the workflow wizard creates a new artifact with that file, and artifact cards show whether a drop would add, replace or is already present
* Added a Download YAML button to the Kubernetes Applications list. It downloads the selected applications as a zip with one folder per application, including their services and autoscaler, with runtime fields stripped so the YAML can be reapplied
* Added a Drop all capabilities switch to the container create form, which sends `CapDrop: ["ALL"]` and adds back only the selected capabilities. The form now sends only changes from Docker's default capabilities, so containers left at the defaults start on D2K namespaces enforcing Pod Security `baseline` and non-administrators can recreate or duplicate them
* Added Pod Security guidance to the container and stack create forms on D2K environments. When the namespace enforces `baseline` or `restricted`, the forms explain what is refused, and under `restricted` a new container starts with all capabilities dropped and `no-new-privileges` set and requires a numeric non-root user
* Added an admission check to D2K installs. Portainer dry-runs the D2K pod in its namespace first, so an install refused by Pod Security, an admission webhook or a ValidatingAdmissionPolicy fails with Kubernetes' reason instead of timing out, and the wizard now shows why an install failed and each new environment's Pod Security level
* Improved creating an environment group from the Group field when adding or editing an environment. It no longer offers to create a group whose name matches an existing one, and the form waits for the new group to be created before it can be submitted
* Improved Helm Edge Stack status checks on the agent. The agent now reads only the latest release revision instead of loading the full release history, values and live resources, so status polling cost no longer grows with the number of stored revisions

**Bug Fixes**

* Fixed KubeSolo installs interrupted by a Portainer restart, including the in-process restart after an SSL certificate update, which now end as "Install interrupted" and can be retried. A KubeSolo environment left in Error now comes Up on its next Standard or Async agent check-in
* Fixed KubeSolo installs ignoring the license node allowance. A machine counts as one node while it installs, and on an Essential license `POST /kubesolo/install` and `POST /kubesolo/environments/{id}/retry` are refused with 402 when they would exceed the allowance
* Stopped storing the KubeSolo edge key in environment snapshots and agent reports. Portainer and the agent now read KubeSolo's configuration without secrets, so `GET /kubesolo/environments/{id}/config` and the KubeSolo page show the edge key as `***`&#x20;
* Fixed non-admin users getting a 500 error when viewing the file of, deleting or migrating a Git-backed stack they have access to, most visibly on Kubernetes stacks
* Fixed Environment Administrators being denied access to registries on Kubernetes environments, for example a Harbor registry. Roles with full environment resource access (Environment Administrator, Operator, Helpdesk) now have the same registry access as on Docker environments
* Fixed the Atomic option being ignored on a Helm chart's first install. A failed first install with Atomic set is now rolled back and removed instead of being left in a failed state, and its default timeout is raised from 15 to 30 minutes as for upgrades
* Fixed updated configuration files from Git not reaching containers after redeploying an Edge Stack with relative paths. With 'Refresh files on the device at every redeployment' enabled, the agent now overwrites the files in place instead of deleting and recreating the stack folder, so running containers keep a valid mount
* Fixed Edge Stack status not updating on async Edge environments added by changing the stack's Edge Groups. Deploy commands for newly targeted environments are now queued after the stack is saved, from the stack editor, Git and Helm repository updates, and GitOps workflow updates
* Fixed scheduled agent updates failing on async Edge agents that use an authenticated registry or AWS IAM Roles Anywhere with 'failed to validate the compose file content'. The updater template has a `version` key again for older agents, and the agent no longer requires one
* Fixed D2K environments counting their host's nodes against the license a second time. They no longer add to node usage, `POST /endpoints/d2k` succeeds at an Essential license's node limit, and license check-in reports the nodes of all environments instead of only the last one
* Fixed the container console shrinking to a single line. The attach and exec consoles now fill the available window height, with a minimum height so the terminal always stays usable
* Fixed Edge environments not reappearing in the waiting room after being deleted there while Enforce use of Portainer generated Edge ID was enabled. Stale Edge ID lookups are now removed when an environment is deleted or its Edge ID changes
* Fixed Compose and Swarm stack operations ignoring the deployment timeout and cancellation. Stack deletion and GitOps workflow teardown now also finish even if the browser disconnects mid-operation
* Fixed stack webhooks silently doing nothing for inactive (stopped) Git stacks since 2.44.0. Invoking a webhook now redeploys the stack even when it is stopped, while scheduled automatic updates still skip inactive stacks
* Fixed file handle leaks that could exhaust open files on long-running servers. Archive creation and extraction, encrypted backups, the agent file browser, support bundles, cloud archive extraction and policy chart bundles now close their files
* Fixed OAuth users who had been made administrators being reset to standard users on every login when automatic team membership was disabled. Roles are now only synced from OAuth claims when automatic team membership is on
* Fixed the rollback on failure setting not being saved for Git-based Helm deployments. The choice is now recorded when the release is created, can be turned off when updating, and is shown correctly in the upgrade dialog
* Fixed users losing access to a Kubernetes environment when one of its namespaces was stuck in Terminating. Portainer now skips terminating namespaces when setting up a user's service account role bindings and logs a warning, so the token is still issued
* Fixed deleting a network from the Docker network details screen showing an error toast alongside the success toast. Portainer no longer refetches the deleted network and only refreshes the network list
* Fixed "Unable to retrieve stack" appearing when switching a Helm release from Git to manual. Deleting a stack by name no longer refetches the removed stack and only refreshes the stack lists
* Fixed "Unable to retrieve container" errors after stopping or killing an auto-remove (`--rm`) container from its details screen. Portainer now returns to the container list instead of reloading the removed container
* Fixed the success toast appearing twice when removing environments from the environments list or hiding Edge devices from the waiting room
* Fixed the alerts and silences views and APIs rejecting requests with a "not enabled" error right after internal alerting started, by marking the internal Alertmanager enabled before it begins serving
* Fixed the embedded Prometheus TSDB failing on SMB or NFS-backed data volumes with "Failed to read meta.json" and compaction errors. The TSDB now lives in a private directory under the OS temp dir, and the old `<data>/prometheus/tsdb` directory and leftovers from earlier runs are removed on startup
* Fixed Ctrl+C and SIGTERM stopping only the internal Alertmanager and leaving Portainer running until killed. Portainer now shuts down cleanly and exits 0, giving in-flight requests up to 5 seconds and a running scheduled backup up to 30 seconds, and SIGHUP reloads the Alertmanager config&#x20;
* Fixed in-app Update now on Kubernetes reporting success without updating when the deployment ran the `latest` tag, then blocking retries. Portainer now sends the concrete latest version, refuses an update when no newer version exists, shows the updater's failure reason, and checks the public release feed so the update banner appears again

## Release 3.0.0 STS <a href="#release-3.0.0-sts" id="release-3.0.0-sts"></a>

October 29, 2026

### Breaking Changes

* &#x20;`GET /api/system/info`'s `addonsAvailable` field changed from a boolean to a string (available, kubernetes-required, fips-mode, encryption-key-required). API clients that parsed it as a boolean must update to compare against the new string values
* `PUT /gitops/sources/{id}/access` now returns the same sanitized detail as `GET /gitops/sources/{id}`: Git, public, administratorsOnly, userAccesses, teamAccesses and ownerID are replaced by url, connection and access, and type and status become strings instead of integers
* The stack Git webhook `POST /stacks/webhooks/{webhookID}` now returns 202 Accepted with a JSON body instead of 200 with an empty body, and returns 400 Bad Request instead of 409 Conflict when auto-update is unavailable because the stack's author no longer exists. 409 is now returned only when a deployment is already in progress. A client or script checking for an exact 200, an empty response or a 409 must handle the new codes and parse the new body
* &#x20;`PUT /gitops/sources/{id}/access` (the connection-test path) now requires write access to the source to send any field other than name or interval. A read-only user who previously could run a connection test with an overridden URL or credentials now gets a 403
* `GET` Kubernetes namespace responses now use the `K8sNamespaceResponse` schema (additive: adds `resourceQuotas` and `effectiveCeiling` fields to the previous shape). API clients validating the response against a strict schema for the old type should update to the new one

### Known Issues <a href="#known-issues" id="known-issues"></a>

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot
* kubectl port-forward fails with Portainer kubeconfig in some configurations

**Known issues with Podman**

* Support for only CentOS 9, Podman 5 rootful
* Auto onboarding a Podman environment defaults to “Standard” and not “Podman”
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)

**Known issues with Talos clusters managed by Omni**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster

### New in this Release

**Security**

* Fixed the administrator-only `PUT /gitops/sources/{id}/access` returning the GitOps source's stored git password in its response body. It now returns the same sanitized source detail as `GET /gitops/sources/{id}`, with connection info and access rules and no password
* Fixed a flaw letting a user with only read access to a GitOps source point its connection test at an attacker-controlled repository URL, sending the source's stored git credentials there. Testing a source now requires write access to send any field other than name and interval. In BE, the same credential reuse is closed on the git repo endpoints, where borrowing a stack, Edge Stack or custom template's stored credentials now requires the requested URL to match the stored repository URL
* Updated Go dependencies across server-ce, server-ee, agent, compose-unpacker, portainer-updater and helper-reset-password: \
  \- [golang.org/x/net](http://golang.org/x/net) to 0.60.0 (CVE-2026-78663, Critical)\
  \- [golang.org/x/mod](http://golang.org/x/mod) to 0.41.0 (CVE-2026-56865, CVE-2026-56864, both High)\
  \- [golang.org/x/crypto](http://golang.org/x/crypto) to 0.57.0 (CVE-2026-56854, CVE-2026-78662, CVE-2026-56855, all High) \
  \- [google.golang.org/grpc](http://google.golang.org/grpc) to 1.83.2 (CVE-2026-84304 High, CVE-2026-84445 High, CVE-2026-84303 Medium)\
  \- [golang.org/x/text](http://golang.org/x/text) to 0.42.0 (CVE-2026-56851 High)\
  \- [github.com/containerd/containerd/v2](http://github.com/containerd/containerd/v2) to 2.2.9 (CVE-2026-95837 High) \
  \- [github.com/containerd/containerd](http://github.com/containerd/containerd) to 1.7.36\
  \- [github.com/moby/sys/user](http://github.com/moby/sys/user) to 0.4.1 (CVE-2026-61801 Medium)\
  \- [go.opentelemetry.io/otel](http://go.opentelemetry.io/otel) to 1.45.0 (CVE-2026-81870 Low)\
  \- [github.com/google/cel-go](http://github.com/google/cel-go) to 0.30.0 (GHSA-gcjh-h69q-9w9g)
* Prevented deleting or demoting the last administrator. Delete and update now return 409, role sync keeps the administrator role, and concurrent user changes can no longer be lost
* A non-admin requesting a Kubernetes namespace they can't access now gets 403 instead of an empty 200 applications list
* The Kubernetes Image Vulnerabilities and Alerting pages now redirect users without the required role instead of opening by direct URL. The APIs behind them already refused these users
* Treated addon namespaces (portainer-addon-\*) as protected system namespaces by name rather than by label, so removing or overwriting the system-namespace label can no longer expose the addon's machine-to-machine credential secret to users without system namespace access
* Fixed the client address recorded by the login rate limiter and the authentication activity log behind trusted reverse proxies. The rightmost X-Forwarded-For or Forwarded entry was taken without checking whether it was itself a proxy, so with a load balancer chained in front of a trusted proxy every caller was recorded as the load balancer and one client could exhaust login attempts for all of them. Entries are now walked from the right across all header lines, skipping trusted proxies. List every proxy in the chain in --trusted-proxies, and prefer exact addresses over CIDR ranges, because a client inside a trusted range can choose the address recorded for it
* Fixed requests whose multipart form or JSON body could not be parsed being left out of the user activity log entirely; they are now recorded without the unreadable payload
* Redacted the stored secret access key and backup password in the S3 backup settings response, resolving the placeholder back from the database when settings are saved or a backup runs, and routed S3 backup and restore connections through the SSRF allow list so S3CompatibleHost can no longer reach internal addresses
* Withheld secrets from portainer-addon-\* namespaces as well as portainer when a scoped kubeconfig is issued, left those namespaces out of the default scope when none are named, and expired an issued kubeconfig once its issuer loses view-secrets rights in its namespaces
* Gave cached Kubernetes service account tokens a UserSessionTimeout TTL, so a token cached for proxied cluster requests is no longer held until the user logs out, their permissions change or Portainer restarts
* Capped the cached Kubernetes clients, held per environment and per environment user, at a fixed 5-minute TTL instead of inheriting UserSessionTimeout, so a long session timeout no longer keeps a client and the namespace access it was built with cached for hours
* Fixed the Kubernetes GPU stats endpoint counting pods from namespaces a non-admin caller cannot access into its aggregate per-node and cluster GPU allocation summary, leaking cross-namespace GPU usage; the summary is now scoped to the caller's accessible namespaces like the per-workload data already was
* Fixed the async Edge environment dashboard showing running, stopped, healthy and unhealthy container counts that included containers a Standard user can't access. The counts are now computed from the containers visible to the user
* Fixed `PUT /endpoints/{id}` panicking instead of returning 403 when an authenticated user with no role on the environment sent any update, leaving the request with no permission-denied response and a stack trace in the server log
* Fixed Kubernetes RoleBindings left over from legacy per-namespace access keeping their read and write grants in environments governed by an RBAC policy, after the policy narrowed a namespace's roles or stopped granting it. Pre-install deletions now cover every namespace the policy grants, and a pre-upgrade hook clears bindings for namespaces it no longer grants

**Features**

* Added drift detection for Swarm stacks: an Active stack is now flipped to Error if its services later fail a rollout and roll back, or get stuck paused mid-update, mirroring the existing check that flips Error stacks back to Active once they recover
* Added indicators for Workflow-managed stacks and applications in BE: a Workflow badge in Stacks, Edge Stacks and Kubernetes Applications list views, and a renamed "Managed by Workflow" card (previously "Managed by Git") moved to the top of detail pages with a link to the owning workflow. These stacks can no longer be edited through the inline file editor, and their delete button and bulk-selection are hidden, steering changes through the workflow instead
* Added Kubernetes Gateway API support: CRUD endpoints for Gateways, GatewayClasses, and HTTPRoutes with RBAC-scoped access, correct 400/403/404/409 error codes, safe partial bulk deletes, and updates that merge into existing resources instead of silently dropping fields like spec.infrastructure, listener TLS settings, and the owner label
* Added a dedicated, encrypted-at-rest key-value data store for add-ons, with global and per-user machine APIs (`/api/addon-data/v1`, `/api/addon-user-data/v1`), per-add-on limits on value size, total bytes and key count, inclusion in system backups and restores, and a new `addons` alert rule category for monitoring store usage
* Add-ons now explain exactly why they are unavailable on a deployment - not running on Kubernetes, FIPS mode, or a missing encryption key - in both the add-ons UI and `/api/system/info`, instead of a single Kubernetes-only message
* Added a dedicated `--addons-secret-key-name` flag (default portainer-addons) for the add-on store's encryption key, independent of the main --secret-key-name, so add-on availability no longer depends on the main store's encryption configuration
* Added `GET /gitops/sources/{id}/credential`, letting an add-on acting for a user fetch that user's resolved git credential (username, password, provider). Only an add-on token plus an X-On-Behalf-Of header is accepted; a session or API key alone gets 401
* Added a reconciliation engine as a third way to deploy Kubernetes workloads through GitOps, alongside the existing stack and Edge stack delivery. A workflow set to engine: reconcile runs continuously on the environment: it applies manifests or Helm charts with server-side apply, computes readiness, prunes resources removed from the source, and reports drift and health back, and can target individual environments or environment groups rather than only Edge groups. Workflows can be reconciled on demand, their deployed manifests and live resources inspected via new routes, and an existing Edge stack-based Kubernetes workflow can be migrated onto the new engine once every targeted environment runs agent 3.0.0 or later
* Reconciliation engine environment status now reports the revision actually running (appliedRevision, appliedAt) separately from the last revision attempted, plus when the server last heard from the environment, so status can show a commit that failed to apply without losing track of the one still deployed
* Added bulk KubeSolo install: pick multiple machines, test SSH access, install a chosen version (including air-gapped, from an uploaded offline bundle), and retry or cancel failed installs, all from Portainer. KubeSolo environments are detected automatically, uninstalled when the environment is removed, and admins can view each one's KubeSolo version and configuration. The agent exposes KubeSolo's status, config and upgrade to administrators only, over the Edge tunnel and async Edge, while every other KubeSolo route and any non-admin or Edge-agent token is refused&#x20;
* BE GitOps workflow artifacts can now include multiple files instead of a single entry file. The agent applies Kubernetes labels and image pull secrets to every file in the artifact, not only the entry file, and deploys them together in order
* Added the ability to make a BE GitOps workflow artifact depend on another artifact. Dependent Edge Stacks now deploy only after the artifacts they depend on have deployed, instead of every matching artifact deploying together on each source poll
* In the BE GitOps workflow wizard, a file can now be dragged from the source file browser directly onto an artifact to add it, instead of only being selectable through checkboxes
* Added D2K environments: install d2k in a namespace of a Kubernetes environment with an Edge agent to get a Docker environment whose Docker API is served through that agent, so Docker-only tooling and workflows can run against a Kubernetes cluster. Create up to 10 instances at once via the admin-only `POST /endpoints/d2k`&#x20;
* Added a vulnerability scanning policy for Kubernetes environments. Attaching it to an environment group deploys the Trivy Operator across the fleet, with configurable scanners, rescan interval, concurrent scan limit, and namespace scope
* Added an Image Vulnerabilities view under More Resources for Kubernetes environments running the scanning policy. It lists workloads by worst severity with CVE detail read live from trivy-operator, plus a built-in per-severity alerting rule and an admin-only Rescan action
* Added a user detail screen with Details, Teams, Access, Access tokens and Kubeconfigs tabs, and a My profile link in the user menu
* Added a screen to list and revoke scoped kubeconfigs, per environment and account-wide for administrators, backed by new `GET /kubernetes/{id}/scoped_kubeconfig` and `GET /kubernetes/scoped_kubeconfigs` endpoints
* Added a Resource Quotas view to the Kubernetes namespace detail page, listing every ResourceQuota in the namespace with its effective ceiling and usage, not just the one Portainer manages; editing a namespace's quota now updates in place instead of overwriting hard limits and labels set outside Portainer
* Added a Scoped option to the kubeconfig download prompt, letting users issue a time-limited kubeconfig restricted to chosen namespaces directly from the environment list instead of visiting the cluster's Kubeconfig page
* Kubernetes namespace access policies are now stored in the Portainer database as the source of truth, migrated automatically from the ConfigMap on first use; the ConfigMap is kept only as a best-effort mirror, so revoking a user's or team's namespace access and listing accessible namespaces no longer depend on the cluster being reachable
* Added Automatic Namespace Provisioning (ANP), allowing administrators to configure policies that automatically create personal Kubernetes namespaces and assign access for users based on their authentication method. Supports Kubernetes environments running Standard Edge Agent 3.0 or later&#x20;

**Bug Fixes**

* Fixed Swarm stack removal failing to delete networks that still had active endpoints, because networks were removed before their services' tasks finished stopping. Removal now waits for the tasks to reach a terminal state first
* Fixed Compose stack stop and removal ignoring the stack deployment timeout, so a hung compose down no longer runs without a time limit
* Fixed the Helm chart show endpoint failing with an unsupported output format: all error whenever command was omitted or set to all; it now returns the combined chart, values and README output
* Fixed compose stack deployments ignoring a .env file committed in the git repo next to the compose file when the stack had no environment variables set in the UI. Both sources are now merged into the env file passed to the deployment
* Fixed login failures showing a generic "Unauthorized" or "Unable to login" message instead of the real reason. Invalid credentials, unsupported OAuth login attempts and LDAP failures now show the actual server message in the login toast and inline banner
* Fixed the git auto-update toggle on a Workflow or stack edit page showing enabled just because a poll interval was set, even with no webhook configured. Fixed the displayed webhook URL always using the regular stack endpoint, including for Edge Stacks, which need the Edge Stack webhook URL instead
* Fixed the Edge agent clearing its tracked Edge Stacks on every failed check-in. Stacks are now reset only when the agent's resolved environment ID actually changes, so a stack list survives transient check-in failures instead of being wiped and redeployed
* Fixed Kubernetes stack and Edge stack deployments leaving behind resources removed from the manifest, and orphaning resources when a stack was deleted. Deployments now track a per-stack resource inventory, pruning dropped resources on each deploy and deleting every recorded resource on removal
* Fixed a data race in Kubernetes pod exec terminals, where two goroutines wrote to the same websocket connection concurrently, risking corrupted frames or a crashed session. Writes to the connection are now serialized with a mutex, in the agent and in the CE/EE server-side pod exec handlers
* Fixed nil-pointer panics that could crash request handling across several paths: Kubernetes namespace, pod, volume and resource-quota listing, Git source updates, edge stack status, template file lookup, registry deletion, PEM parsing and Kubernetes snapshot version checks
* Fixed Helm chart installs by a standard user failing when the release namespace already existed, because Helm's automatic namespace creation tried to patch it despite the user lacking permission. Namespace creation is now skipped whenever the namespace already exists
* Fixed the Disk usage row never appearing on a Swarm worker node's details page. The storage request now targets the selected node's agent instead of always querying the manager, and the host panel no longer renders before host data has loaded
* Fixed the Docker dashboard volume count for non-admin users leaving out volumes shared with them through access control, because volume ownership was looked up by name alone instead of by name and Docker engine or Swarm cluster ID. In BE the same fix applies to the Edge environment dashboard built from snapshots
* Team leaders can no longer remove themselves from, or change their own role in, a team they lead. `DELETE` and `PUT /team_memberships/{id}` return 403 for a non-admin's own membership, and their own row hides the Remove button
* Fixed the Users list never loading for team leaders, caused by a call to the admin-only settings endpoint
* The Users page's New User form, row selection and bulk delete are now shown to administrators only, not to team leaders who can't use them
* Fixed a panic when applying a Kubernetes manifest whose metadata or metadata.labels field is null or not a map. Labelling and namespace-lookup now return a validation error instead of crashing the request
* Fixed the copy button in the code editor's header sitting out of alignment with the panel content, and removed an underline style tab items picked up when nested inside a link
* Added spacing around the Helm repository table on the My account page so it no longer sits flush against the access tokens table above it
* Fixed Kubernetes manifest apply failing when a manifest created a Namespace and resources inside it in the same operation. Namespace documents are now applied before everything else instead of in file order, so namespaced resources no longer race their own namespace's creation
* Fixed GitOps source Test connection reporting success from a stale cached ref lookup, then the same source failing to clone or list files. The test now always bypasses the cache, and in BE the cache key also includes the credential provider and auth type
* `DELETE /users/{id}/tokens/{keyID}` now answers 404 instead of 500 when the API key doesn't exist
* Fixed the remove button sitting flush against the label value input on the Kubernetes node labels form
* Fixed the Kubernetes node details page crashing on the YAML tab, because the YAML request reused the cached JSON response for the node. Also fixed the missing spacing below the page's tabs
* Fixed a git-deployed stack or edge stack's pathStatus staying healthy forever after its configured file was renamed or removed upstream. It's now computed from an actual file check against the checked-out tree, tracked separately from the git ref status
* Fixed environment group size counts including untrusted edge environments (e.g. ones still in the waiting room), which could make a group's member count look higher than it actually was until the environment completed trust association
* Fixed the login box growing too wide on large screens by capping its width at 410px
* Removed the restriction blocking a node drain whenever another node in the cluster was already draining, so multiple nodes can now be drained concurrently. Added a new restriction: the last active worker node in a cluster can no longer be drained
* Fixed Portainer hitting GitHub's API rate limit while checking for a newer release. The latest version is now fetched in the background every 6 hours and cached, instead of being requested from GitHub on every call to the version endpoint
* Fixed container recreation leaving the original container renamed and disconnected from its networks with no replacement running, if renaming it or disconnecting its networks failed partway through. The container is now restored as soon as it stops, so a later failure during recreation always rolls it back
* Fixed starting a container through the API with an empty request body failing with a 400 on agent environments. It now succeeds as it does against Docker directly
* Changed the git stack webhook `/stacks/webhooks/{webhookID}` to return `202 Accepted` with a JSON body (stackId, message) instead of an empty 200, since triggering a stack update is asynchronous and the deployment can still fail after the response is sent
* Fixed duplicate status-badge aria-labels on environment cards, where the snapshot availability indicator and its decorative dot were wrongly announced to screen readers as a status badge and as an edge heartbeat
* Fixed container recreate and duplicate/edit buttons being hidden from standard users whenever any container security restriction was on. They now hide only when the container uses a restricted setting
* Fixed the add-on login redirect losing the page the user was on. An unauthenticated navigation to an add-on now redirects to the login page with a returnUrl back to that add-on instead of the dashboard; non-navigation requests (fetch, XHR, WebSocket upgrade) now keep their 401 instead of being redirected
* Fixed a reconciliation engine workflow showing an environment as healthy or synced based on a status report made against a bundle the deployment has since moved past. An environment now shows as syncing until it reports against the current revision
* Fixed the agent's reconciliation engine giving up on its workflows after a restart or while it cannot reach the Portainer server. It now persists each deployment's desired and applied state to disk and keeps reapplying the last-known manifests while disconnected
* Fixed registry tag search not matching on OS/Architecture or Image ID. A new `GET /registries/{id}/repositories/{repositoryName}/tags/details` endpoint fetches per-tag OS/architecture, image ID, compressed size and created date in one request, so the repository tags table can filter and display real values instead of blanks
* Fixed the Image Vulnerabilities alert rule staying enabled after its scanning policy was detached from an environment group rather than deleted
* Fixed a standard user's Git stack redeploy applying the manifest and then reporting 'not enough permissions'. The Git source's write permission is now checked before redeploy runs, and an unset credential is no longer treated as a change from an empty one
* Fixed installing an add-on from a Harbor chart path: typing the path re-ran the registry's reachability check on every keystroke, tripping Harbor's own rate limiting and showing a false warning. The check now only reruns once a chart is picked from search results or the field is left
* Fixed the workflow edit button for a regular (non-edge) stack opening the full workflow edit view instead of the git settings modal that actually configures it. Edge stacks still open the workflow edit view
* Fixed reactivating an expired license sometimes showing the Environment Wizard instead of Home right after submitting on the license screen, caused by the "stay on license page" location guard racing the post-submit redirect
* Fixed the Retry deployment toggle in the Workflows Edit view showing enabled even when it was never set at creation, by reading the stored RetryDeploy flag instead of inferring it from the retry period
* Fixed the Helm chart upgrade form freezing the page with a Maximum update depth exceeded error, caused by auto-select effects for chart, registry and version re-rendering in a loop
* Fixed the Edit Git Stack and Edge Stack forms allowing Save while the referenced compose or manifest file path doesn't exist in the repository; Save and Update are now disabled until the git reference and file resolve successfully
* Fixed Helm Edge Stacks deployed from git dropping their values files before reaching the agent whenever a path had no `${PORTAINER_EDGE_GROUP}` or `${PORTAINER_EDGE_ID}` placeholder, or GitOps Edge configurations were off. All configured values files are now passed, with placeholders replaced where they apply
* Fixed Helm Edge Stacks accepting a values file path that uses an Edge placeholder the stack's GitOps Edge configuration doesn't resolve, which then failed on every environment. Create and update now reject such paths, in the API and the form
* Reduced Helm Edge Stack load on the agent by no longer re-polling releases that are already deployed, and capped each release's Helm history at 20 revisions, so redeploys no longer pile up release Secrets in the namespace
* Fixed the vulnerability scanning policy's namespace list showing a validation error twice for a blank namespace row, one of which exposed the raw internal field name; it now shows a single message asking the user to enter a namespace or remove the row
* Fixed vulnerability results mixing across workloads with the same name, and scanning policies created before severities were stored running with none set
* Fixed failed Omni cluster provisioning permanently leaking bare-metal clusters and machines: Portainer now deletes the cluster in Omni when provisioning fails, actually deletes it when an environment is removed with cluster deletion requested, and lets administrators remove environments stuck in an Error state
* Fixed readonly users getting an error when viewing an Observability policy's cluster details. The live Helm release lookup, which needs permissions readonly users lack, is replaced with the policy's own stored agent status for both deploy and connect-only modes
* Fixed the agents-need-upgrading recommendation comparing every agent against the current server version; it now compares against the minimum agent version actually required by each endpoint's enabled policies and alerting rules, and names which features need the upgrade
* Added a server-side upper bound of 100 on percentage-type alert-rule thresholds, for both single and multi-tier rules, rejecting `POST /observability/alerting/rules` and `PUT /observability/alerting/rules/{id}` requests that set a higher value
* Fixed GitOps Workflows returning edge-stack artifacts for all endpoints regardless of the endpointIds filter; results are now scoped to endpoints targeted by the edge stack's own edge groups, matching the filtering already applied to other artifact types
* Fixed the Docker cleanup and observability Kubernetes policy create forms rejecting submission when no environment group was selected, leaving the Create button disabled with no visible reason. Environment groups are no longer required to create these policies
* Recommendations now skip untrusted Edge devices in the waiting room, matching the Environments list
* Fixed a repeating "Unable to retrieve application settings" toast for non-admin users on the App Delivery > Workflows page
* Fixed deleting a user from the user detail screen showing an error toast alongside the success toast
* Fixed the policy detail page header counting a status reported against an older policy version as Applied instead of In Progress, and fixed the header freezing on the Info and Settings tabs by giving it its own 30-second poll

## Release 2.45.3 LTS <a href="#release-2.45.3-lts" id="release-2.45.3-lts"></a>

October 22, 2026

### Breaking Changes

* Portainer no longer trusts TLS certificates issued by eMudhra (emSign), following the compromise of eight eMudhra intermediate CAs (CVE-2026-111943). Connections to services that present an affected certificate, including OAuth/OIDC and LDAPS providers, registries and Git hosts, will fail after the upgrade. If your single sign-on or LDAP provider is affected, only the initial admin will be able to sign in. Check your services before upgrading. [See this FAQ for details.](https://hubs.li/Q04B-qY30)
* In BE, `DELETE /api/gitops/workflows/{id}/detach` and `DELETE /api/gitops/workflows/{id}/destroy` now require an administrator or edge administrator. Environment administrators, and regular users where stack management was allowed, could call them before and now get a 403; scripts that detach or destroy workflows must use an administrator account

### Known Issues <a href="#known-issues" id="known-issues"></a>

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot
* kubectl port-forward fails with Portainer kubeconfig in some configurations

**Known issues with Podman**

* Support for only CentOS 9, Podman 5 rootful
* Auto onboarding a Podman environment defaults to “Standard” and not “Podman”
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)

**Known issues with Talos clusters managed by Omni**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster

### New in this release <a href="#new-in-this-release" id="new-in-this-release"></a>

**Security**

* Rejected Compose and Swarm stacks using volumes\_from when non-administrators create, update, start or redeploy them with Hide bind mounts for non-administrators enabled, which let them inherit another container's host bind mounts
* Updated the Go toolchain to 1.26.10, fixing CVE-2026-56857 and CVE-2026-78663 (both Critical), along with CVE-2026-111943, CVE-2026-97032, CVE-2026-97031, CVE-2026-94440, CVE-2026-94439, CVE-2026-78669, CVE-2026-78667, CVE-2026-78660, CVE-2026-78659, CVE-2026-56866, CVE-2026-94448 and CVE-2026-97030
* Removed the eMudhra emSign root certificates from the CA bundle in Linux images, and rejected certificate chains that contain the compromised eMudhra intermediates (CVE-2026-111943). [See this FAQ for details.](https://hubs.li/Q04B-qY30)
* Updated [golang.org/x/net](http://golang.org/x/net) to 0.60.0, fixing CVE-2026-78663 (Critical), CVE-2026-97032, CVE-2026-78669, CVE-2026-78660 and CVE-2026-78659 (all High)
* Updated helm in the kubectl shell image to v4.3.1, taking its Go toolchain to 1.27.2 and oras.land/oras-go/v2 to 2.6.2, fixing CVE-2026-39821 (Critical) and CVE-2026-50163 (High)
* Restricted DELETE /api/gitops/workflows/{id}/detach and DELETE /api/gitops/workflows/{id}/destroy to administrators and edge administrators. Before, non-admin users could detach a workflow that deploys stacks, or destroy it and remove its stacks and volumes, even on environments they had no access to

**Bug Fixes**

* Fixed starting a container with an empty request body failing with a 400 error on Docker standalone and Swarm agent environments
* Fixed GitOps sources starting a new poll while the previous one was still running, which could pile up overlapping redeploys on slow repositories. A poll that is still running now causes the next scheduled poll to be skipped
* Fixed GitOps workflows showing the Git reference and file path status as unknown after a stack was manually redeployed from Git. A manual redeploy now records these statuses for the stack's workflow artifact
* Fixed the YAML tab on the Kubernetes node details page going blank after switching tabs or refocusing the browser, and restored the missing gap between the tab content and the Applications table
* Fixed DockerHub pull rate limits and agent version detection failing on Docker engines newer than API 1.47, and, in BE, non-admin users with environment access getting 403 errors on `/agent/docker` and `/agent/host` routes, which left Swarm node selectors empty
* Fixed the search box on the Authentication logs page not filtering events by username
* Fixed namespace access grants for teams with no members not being saved, and being removed whenever environment or group access changed. Deleting such a team now removes its grants at once, and grants lost before the upgrade must be re-added
* Fixed high CPU and Kubernetes API load from Edge agents running Helm Edge stacks. The agent no longer keeps re-checking the status of deployed Helm Edge stacks, and Helm Edge stack releases now keep at most 20 revisions
* Improved GitOps polling when several stacks or Edge stacks use the same source: each poll now checks the Git reference and clones the repository once and shares the result. Stuck clones now time out after 10 minutes
* Fixed Edge stack configuration files from Git not reaching devices on redeploy when relative paths were enabled. The renamed "Refresh files on the device at every redeployment" option can now be changed when editing an Edge stack or its GitOps workflow
* Fixed installed add-ons losing their connection to Portainer after its TLS certificate changed, which needed a Repair on each add-on. On startup Portainer now republishes the certificate it serves to each add-on, and install and Repair publish that certificate instead of the default certificate file
* Fixed Edge update schedules staying "In progress" forever, and so not being deletable from the UI, when an online agent never reported update status. Such environments are now marked as failed 7 days after the scheduled time, which is now read in the environment's time zone&#x20;
* Fixed Git-based Helm Edge stacks accepting values file paths with `${PORTAINER_EDGE_GROUP}` or `${PORTAINER_EDGE_ID}` placeholders that their per-device configuration settings would never resolve, which made deployments fail on every environment. Creating or updating such a stack is now rejected with a validation error
* Fixed the container and pod log viewer showing no logs when a JSON log line had its `stack_trace` as a string, as in Java logback output. String stack traces now display one line per row, and any other line the viewer can't parse is shown as raw text
* Fixed the Edge Configurations list showing an "Unable to retrieve user details" error when a configuration was created or updated by a deleted user. These rows now show "(deleted user)", and the Updated column now shows who last updated the configuration rather than its creator

## Release 2.45.2 LTS <a href="#release-2.45.2-lts" id="release-2.45.2-lts"></a>

October 8, 2026

### Breaking Changes

* `POST` and `PUT /api/cloud/gitcredentials` now require `urlPattern`: one or more comma-separated glob patterns (for example `github.com/portainer/*`) that a repository URL must match before the shared credential is used. `*` matches a single path segment; or `scheme://*` alone matches everything. Requests without `urlPattern` return 400. Credentials saved before upgrading keep working against any URL until they are edited; administrators should set a pattern on each existing shared credential

### Known Issues <a href="#known-issues" id="known-issues"></a>

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot
* kubectl port-forward fails with Portainer kubeconfig in some configurations

**Known issues with Podman**

* Support for only CentOS 9, Podman 5 rootful
* Auto onboarding a Podman environment defaults to “Standard” and not “Podman”
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)

**Known issues with Talos clusters managed by Omni (BE only)**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster

### New in this release <a href="#new-in-this-release" id="new-in-this-release"></a>

**Security**

* Fixed a bypass of the "Hide bind mounts for non-administrators" setting. When it is enabled, Compose files deployed by non-administrators can no longer reference host files outside the stack directory (for example in configs, secrets or env\_file), and include is disabled for them
* Fixed a denied, failed or dry-run Kubernetes namespace deletion still removing Portainer's namespace access policies, stack records and registry bindings. These records are now removed only after Kubernetes accepts the deletion
* Fixed in-cluster HTTPS connections to the Kubernetes API server skipping TLS certificate verification during stack deploy and removal, on both the server and the agent
* Scoped shared Git credentials to URL patterns, so a credential is only sent to repository URLs that match its pattern. Previously any user could point a source at any saved credential and send it to any host
* Fixed revoked namespace access staying in effect. Removing a user's or team's access through namespace access settings, Kubernetes RBAC policies or team membership changes now applies immediately. Previously cached Kubernetes clients kept read access for up to 8 hours, and the user's service account could keep write access until restart
* Restricted kubeconfig tokens to Kubernetes API calls, so they can no longer be used against the rest of the Portainer API
* Fixed the LDAP Kerberos service account password being returned in plaintext by `GET /api/settings`
* Enforced the FIPS mode restriction on custom S3-compatible hosts on the server, for saving S3 backup settings, running a backup and restoring from S3, instead of relying on the UI alone
* Added a FIPS mode warning to Azure Blob backup settings that ensuring the endpoint is FIPS compliant is the user's responsibility. Restoring from Azure with an auth method FIPS mode disallows is now rejected up front, and a scheduled Azure backup that FIPS mode makes invalid now logs why it isn't running

**Features**

* Added a Node group column to the Kubernetes cluster node list for clusters using EKS, GKE, AKS, Karpenter or kops node pools, plus optional Instance type, Labels and Taints columns that can be turned on from the column menu
* Added an API to issue, inspect and revoke scoped kubeconfigs (`/api/kubernetes/{id}/scoped_kubeconfig`). A scoped kubeconfig is read-only, limited to chosen namespaces within the caller's own access, expires after at most 7 days, and includes secrets only when requested. Its use is recorded in the activity log as `<user> (via scoped kubeconfig <id>)`&#x20;
* Added `*` and `?` wildcards to excluded images in Docker image cleanup policies. The excluded-image badge now reads "Docker Hub or local", since names without a registry host also match locally built images
* Added a link from add-on management to the add-on requirements FAQ, and made its warnings and status messages clearer. A failed uninstall now shows as "Uninstall failed" instead of "Upgrade failed" and can be retried
* Added automatic recovery when the cluster rejects a cached Kubernetes service account token: Portainer drops the cached token and retries the request once

**Bug Fixes**

* Fixed the GitOps Sources page failing to load with "Object not found inside the database (bucket=workflows)" when a stack referenced a deleted workflow. Orphaned references are now skipped, and deleting a stack now unlinks it from its workflow in the same save
* Fixed deleting a Kubernetes stack with a namespace leaving behind objects whose manifest names no namespace
* Fixed Kubernetes Edge agents retrying removal of workload-less Edge stacks forever, which delayed new deployments and check-ins
* Fix the issue where the Docker dashboard volume count excludes volumes that restricted users have access to
* Fix the issue where the Async Edge dashboard includes container statistics for resources that Standard users cannot access
* Fix the issue where Compose stack undeploy operations do not respect the overall deployment timeout or cancellation context
* Fixed the default Unassigned environment group being renameable. It is now read-only, and a group that was already renamed can be reset to "Unassigned"
* Fixed an issue where Git-based Helm edge stacks ignored their values files. Existing stacks will apply their configured values files on the next deployment
* Fixed the Helm upgrade modal's chart source dropdown opening behind the modal
* Fixed the date range picker in container logs and the Activity Logs filter opening behind the sidebar
* Fixed the GitOps workflow wizard advising users to create an Edge group when groups exist but none match the deployment type. It now distinguishes "no Edge groups exist" from "Edge groups exist but none match this deployment type"
* Fixed installed add-ons failing to launch after switching to a catalog that no longer lists them. An add-on that can't be reached now shows an "Add-on unavailable" page instead of sending restricted users into a redirect loop
* Fixed the add-on catalog serving a cached copy for up to 10 minutes after an administrator saved a new catalog URL or pressed refresh or Retry. It now reloads right away

## Release 2.45.1 LTS <a href="#release-2.45.1-lts" id="release-2.45.1-lts"></a>

September 17, 2026

### Known Issues <a href="#known-issues-2" id="known-issues-2"></a>

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot
* kubectl port-forward fails with Portainer kubeconfig in some configurations

**Known issues with Podman**

* Support for only CentOS 9, Podman 5 rootful
* Auto onboarding a Podman environment defaults to “Standard” and not “Podman”
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)

**Known issues with Talos clusters managed by Omni (BE only)**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster

### New in this release <a href="#new-in-this-release-2" id="new-in-this-release-2"></a>

* Hardened outbound requests against SSRF. Helm chart resolution and Git HTTP/HTTPS operations now go through the SSRF-aware transport, and the static rules that enforce this now match by type rather than by import alias, so an aliased import can no longer slip past them
* Certificate-based authentication for Azure Blob backups is now disabled in FIPS mode
* Added build-time static analysis that catches FIPS violations before they ship
* Removed unused non-FIPS code paths from FIPS builds
* Updated `golang.org/x/mod` to 0.40.0, fixing CVE-2026-56865 and CVE-2026-56864
* Updated `golang.org/x/crypto` to 0.56.0, fixing CVE-2026-56854 (High), CVE-2026-78662 and CVE-2026-56855
* Updated `google.golang.org/grpc` to 1.83.2, fixing CVE-2026-84304 (High, 8.7)
* Updated `kubectl` in the kubectl shell image to v1.37.0, which removes `golang.org/x/net` 0.49.0 entirely — fixing CVE-2026-39821 (Critical) along with 2 High and 5 Medium findings
* Updated `helm` in the kubectl shell image to v4.2.4, taking `golang.org/x/net` to 0.56.0 and fixing CVE-2026-46600 (High)
* Upgraded the Alpine packages in the kubectl shell image, taking `openssl`/`libssl3` to 3.5.8-r0, `libcurl` to 8.22.0-r0 and `jq` to 1.8.2-r0. Clears 2 Critical findings (CVE-2026-63073 and CVE-2026-75803) plus 9 High, 11 Medium and 1 Low
* Simplified the stat cards on the environment list
* Renamed the GitOps “Edit git settings” button to “Edit stack settings”, which reflects what it actually changes
* The `--secret-key-name` help text now documents the BE secret path as well as the CE one
* Fixed the Swarm network list failing to render, showing “Cannot read properties of undefined (reading 'NodeRole')” and staying empty even after a network was created
* Fixed the node details Applications section listing pods that are not running on that node
* Fixed a registry personal access token continuing to be used after it was changed. The Helm registry cache is now flushed when credentials change
* Fixed the Edge Updater status page failing to load because of a broken status sort
* Added an info box to Edge stacks explaining that the GitOps source polling interval does not apply to them
* Fixed the initial setup screen leaving the S3 host field enabled in FIPS mode
* Fixed automatic Edge environment creation bypassing the FIPS environment gate
* FIPS-blocked registry types now return consistent HTTP status codes instead of differing by registry type
* Updated `github.com/google/cel-go` to 0.30.0, fixing GHSA-gcjh-h69q-9w9g
* Fixed alert notifications not being sent after an upgrade from 2.40, caused by a stale default receiver breaking Alertmanager config sync
* Fixed add-on installation failing when no local Kubernetes environment is connected

## Release 2.45.0 LTS <a href="#release-2.45.0-lts" id="release-2.45.0-lts"></a>

August 27, 2026

### Known Issues <a href="#known-issues" id="known-issues"></a>

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot
* kubectl port-forward fails with Portainer kubeconfig in some configurations

**Known issues with Podman**

* Support for only CentOS 9, Podman 5 rootful
* Auto onboarding a Podman environment defaults to “Standard” and not “Podman”
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)

**Known issues with Talos clusters managed by Omni (BE only)**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster

### New in this release <a href="#new-in-this-release" id="new-in-this-release"></a>

**New and improved features**

* Added advanced Kubernetes node drain options with agent failover
* Added native Portainer APIs for writing Kubernetes secrets, configmaps, deployments and persistent volume claims, replacing direct kube-apiserver proxy calls
* Added a generic Kubernetes manifest dry-run API
* Edge Compute settings can now be configured during initial setup and via cli flags
* Authentication events now record the real client IP from `X-Forwarded-For` when the request comes through a trusted proxy
* The namespace YAML tab now shows every resource quota in the namespace
* Added `GetCharts()` support to the async Edge agent, so chart data syncs on agent startup
* Edge agent connectivity checks now report progress while probing, and wait longer before failing
* Creating a git source now skips the source type selection step
* The source form now explains git polling versus webhook triggers, and exposes the polling interval setting that was missing from the UI
* Removed the redundant single-tab handle from the workflow details view
* Reworded the registry creation tooltip to make the default behaviour obvious
* Clarified that Portainer supports Podman through its Docker-compatible API only
* Reworked the datastore, Edge polling and activity-logging hot paths to support large fleets. Simulated against 500,000 Edge devices through deployment, redeployment and steady state
* Added an Edit Workflow wizard so GitOps workflows can be changed after creation
* Added a Scale action for the Operator and Namespace Operator roles
* Upgraded the embedded OneUptime Kubernetes agent chart to 11.7.1, which decouples node metrics collection from logs mode
* Improve deployment type detection in GitOps workflows by inferring the deployment type from file content instead of relying on the filename alone
* When Edge Compute isn’t configured, workflow creation now blocks with a clear path to enable it
* Removed the “coming soon” placeholders from GitOps force sync and pause
* Added a kill switch for hung Omni cluster provisioning requests
* Updated the Omni client SDK to v1.8.2
* The add-on catalog is now fetched dynamically, so new add-ons no longer require a Portainer patch release
* Add-ons can now be installed from a private registry, which supports airgapped deployments
* Add-on access can now be denied per team during install. The add-on list appears in team create and edit, and a notification fires when team access changes
* Added a dedicated view for users with no active add-ons, so team deny rules can no longer soft-lock someone out of Portainer
* Added an admin-only settings store for add-ons
* Added a machine authentication token and API for the add-on store
* Add-ons no longer require a local Kubernetes environment to be present
* The add-on store now surfaces an invalid credential and offers a repair action
* The add-on image tag can now be typed in rather than picked from the list
* The last viewed add-on is now remembered across logins for multi-portal setups
* Add-on list and detail views now link to the official documentation
* Reworded the add-on team access toggle to make clear it applies to add-ons only
* Changed the add-on icon to a puzzle piece

**Security improvements**

* Fixed a critical Docker proxy authorization bypass. Unrecognised API version prefixes like `/v1.47.0/` or `/v01.47/` skipped access control entirely, letting non-admin users reach the Docker API directly
* Closed a remaining gap in the CVE-2026-44849 (GHSA-5fxq-qcf3-244w) fix and broadened bind-mount restrictions for non-admin users, now including Compose and Swarm stack deployments
* Single-namespace Kubernetes endpoints now check the caller’s namespace authorization instead of running as admin
* Read-only and Helpdesk users can no longer view Kubernetes secret data
* Standard users can no longer manage registry access
* Kubernetes authorization denials now return HTTP 403 instead of 500
* Fixed a Kubernetes shell authorization flaw. Caller-supplied query parameters could override the server's pod target, letting a standard user run commands in any pod on Agent-managed Kubernetes environments
* Updated the Go toolchain to 1.26.6, fixing CVE-2026-39821 (Critical, 9.6), an IDNA validation bypass of hostname-based access controls, along with CVE-2026-42505, CVE-2026-39822, CVE-2026-56862, CVE-2026-56860, CVE-2026-56859, CVE-2026-56858, CVE-2026-56853, CVE-2026-46600 and CVE-2026-33818
* Updated `oras.land/oras-go/v2` to 2.6.2, fixing CVE-2026-50163
* Updated `github.com/go-git/go-git/v5` to 5.19.2, fixing CVE-2026-71556 and CVE-2026-71557
* Updated `go.opentelemetry.io/otel` to 1.44.0, fixing CVE-2026-41178
* Updated `github.com/klauspost/compress` to 1.18.7, fixing GHSA-259r-337f-4rfw
* Restored admin-only access to the `/users`, `/teams` and `/roles` list endpoints, which had regressed in 2.39.0 to allow any authenticated user to enumerate non-administrator accounts, teams and the full role catalogue. Together with the team-membership fix shipped in 2.44.0, this closes the directory-enumeration surface for non-admin users
* `portainer-helpdesk` and `portainer-cluster-operator` now use namespace-scoped RoleBindings instead of ClusterRoleBindings, so namespaced resources no longer leak cross-namespace access
* Removed namespace-scoped resources (`endpoints`, `metrics.k8s.io` pods and namespaces, CNPG `clusters`) from `portainer-basic`, which is bound cluster-wide. Namespaced reads now come from `portainer-view`, bound per assigned namespace
* Namespace Operators now are only given view RoleBindings in namespaces assigned to them
* Operator and Helpdesk roles no longer see system namespaces in list results
* Stale namespace RoleBindings are now cleared when a team loses access
* Fix the issue where Kubernetes RoleBindings remain stale after a user is removed from a team with environment access granted through an environment group
* Namespace input for registry and RBAC policies is now sanitized and validated
* Creating, editing, deleting and connection-testing GitOps git sources is now recorded in the user activity log
* Creating and updating a policy is now recorded in the user activity log
* Updated `helm.sh/helm/v3` to 3.20.2, fixing CVE-2026-35206
* Updated `github.com/google/cel-go` to 0.29.0, fixing GHSA-gcjh-h69q-9w9g
* Upgraded `libcurl` to 8.21.0-r0 in the kubectl-shell image to address the following CVEs: CVE-2026-11856, CVE-2026-10536, CVE-2026-11564, CVE-2026-12064, CVE-2026-11586, CVE-2026-11352, CVE-2026-9547, CVE-2026-9546, CVE-2026-9545, CVE-2026-9080, CVE-2026-9079, CVE-2026-8932, CVE-2026-8927, CVE-2026-8926, CVE-2026-8925, CVE-2026-8924, CVE-2026-8458, and CVE-2026-8286.
* Upgraded `c-ares` to 1.34.8-r0 in the kubectl-shell image to address CVE-2026-33630

**Bug fixes**

* Fixed a deadlock when an API client updated a Kubernetes stack without supplying `stackName`
* Fixed a data race in the Agent cluster fan-out that misrouted requests, producing duplicate and missing resources in aggregated lists
* Fixed Edge Agent containers failing to start on Swarm because of a closed-channel panic
* Fixed the compose-unpacker image failing to pull from an authenticated private registry
* Fixed GitOps sources becoming undeletable when orphaned workflow records remained, and stopped the scheduler polling deleted stacks
* Fix the issue where a user's direct environment access is incorrectly removed when a team they belong to is deleted
* Aborting a request mid-flight no longer logs a panic. `ErrAbortHandler` is now passed through to `net/http` instead of being caught by the panic logger
* Fixed the Kubernetes proxy breaking after a service account token rotation. Local environments now reload the admin token every 30 seconds
* Fixed login hanging on the “Authentication in progress” spinner when `RETURN_URL` pointed at the same path
* Fixed “Invalid Swarm ID” errors when managing Swarm environments
* Fix the issue where a Swarm stack retains a stale error status after the underlying deployment error has been resolved
* Fixed volume browsing on rootless Docker, which now falls back to the default volume path when the mountpoint isn’t reachable
* Fixed `kubectl port-forward` failing against older Kubernetes clusters when using a Portainer kubeconfig
* Fixed node shell bash detection (`hostHasBash`) never working for agent and Edge environments
* Fixed deleted environments and Edge groups leaving stale references in workflow artifact targets
* Restored the missing option to assign users to an environment group
* Fixed the Docker build proxy leaving multipart upload temp files behind after every successful image build
* Helm applications are now identified by annotations as well as labels, so deployments deployed using helm dry-run manifests aren’t falsely identified as helm applications
* The Applications list no longer shows unreachable ClusterIP addresses under Published URLs
* Fixed volume sizes displaying and saving incorrectly by converting properly between base-2 and base-10 units
* Updated internal and external documentation links that were redirecting to deprecated pages
* Fixed the node drain status label being user-editable and undeleteable

## Release 2.39.6 LTS

August 13, 2026

### Known Issues <a href="#known-issues" id="known-issues"></a>

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot
* kubectl port-forward fails with Portainer kubeconfig in some configurations

**Known issues with Podman**

* Support for only CentOS 9, Podman 5 rootful
* Auto onboarding a Podman environment defaults to “Standard” and not “Podman”
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)

**Known issues with Talos clusters managed by Omni (BE only)**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster

### New in this release <a href="#new-in-this-release" id="new-in-this-release"></a>

**Bug Fixes**

* Fixed a user's direct environment access being incorrectly removed when a team they belonged to was deleted
* Fixed multiple "Cannot read properties of undefined (reading 'message')" error toasts appearing on Kubernetes application pages when an API call failed without a response (e.g. while pods are restarting after a redeploy)
* Fixed an "Invalid Swarm ID" / `503` error when creating a stack from a Swarm worker node
* Fixed Kubernetes Ingress service ports always showing `0`
* Fixed `kubectl port-forward` failing with "error upgrading connection" against Agent 2.35+ on older Kubernetes clusters
* Fixed "This node is not a swarm manager" errors when starting/stopping a Swarm stack from within the swarm itself
* Fixed Docker image builds failing with `unauthorized` against private registries referenced in a Dockerfile's `FROM` line (both the UI's "Build a new image" flow and the `/docker/build` API proxy)
* Fixed Swarm stack deployments failing to re-pull private Docker Hub images on a forced re-pull, even with valid registry credentials configured
* Fixed request-handler panics being logged as unexpected crashes when a client disconnected mid-request (e.g. a long-poll on a Kubernetes Jobs watch)
* Fixed the "Always clone git repository" toggle incorrectly rendering (disabled) on the Edit form for standalone Docker stacks with a Git source

**Security improvements**

* Implemented an SSRF protection mechanism with a configurable allow-list in settings (off / audit / enforce modes)
* Changed a default setting to enforce server-side EdgeID on first connection
* Fixed path traversal in the swarm compose deployer, where configs/secrets file paths escaped the project root
* Fixed the Docker proxy resolving RBAC from a cached endpoint snapshot taken when the proxy was first created
* Upgraded the Go toolchain from 1.25.11 to 1.25.12 to address the following CVEs:
  * CVE-2026-42505
  * CVE-2026-39822
* Upgraded `github.com/go-git/go-git/v5` to 5.19.2 to address the following CVEs:
  * CVE-2026-71556
  * CVE-2026-71557
* Upgraded `oras.land/oras-go/v2` to 2.6.2 to address CVE-2026-50163
* Upgraded `go.opentelemetry.io/otel` to 1.44.0 to address CVE-2026-41178
* Upgraded `github.com/klauspost/compress` to 1.18.7 to address GHSA-259r-337f-4rfw
* Upgraded `golang.org/x/net` to 0.56.0 and `golang.org/x/text` to 0.39.0 in the Portainer updater to address the following CVEs:
  * CVE-2026-46600
  * CVE-2026-56852
* Upgraded `github.com/containerd/containerd` (v1) to 1.7.33 to address the following CVEs:
  * CVE-2026-53488
  * CVE-2026-47262
  * Upgraded `google.golang.org/grpc` to 1.82.1 to address GHSA-hrxh-6v49-42gf

## Release 2.44.0 STS <a href="#release-2.44.0-sts" id="release-2.44.0-sts"></a>

July 30, 2026

### Known issues <a href="#known-issues" id="known-issues"></a>

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot.
* In some Portainer Server Kubernetes installs, removing the local Kubernetes environment can prevent add-ons from being detected or managed correctly. For more information and a workaround, see [this FAQ](https://docs.portainer.io/sts/faqs/known-issues/add-ons-are-unavailable-because-the-local-kubernetes-environment-is-missing).
* When creating a GitOps workflow, Compose files not named `docker-compose.yml` or `compose.yml` are detected as Kubernetes manifests, so Docker edge groups aren't offered as deployment targets.

**Known issues with Podman support**

* Support for only CentOS 9, Podman 5 rootful.

**Known issues with Talos clusters managed by Omni (BE only)**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### New in this release <a href="#new-in-this-release" id="new-in-this-release"></a>

**New and improved features**

* Added a basic workflow details screen
* Added GPU visibility in the Environment Details view
* Made the Portainer setup token easier to spot in the installation logs
* Tracked the Source, Workflow, and Artifact status persistently
* Upgraded bbolt to v1.5.0 for performance and robustness improvements
* Moved the build pipeline to BuildKit v0.31.2 (previously v0.27.0); image build provenance attestations moved to the SLSA v1.0 format (previously v0.2) — any tooling that parses attestations needed to be verified against the new format
* Introduced a new feature called Portainer Add-ons, allowing users to install and manage Portainer products such as Portainer-Run
* Added a new Observability policy that deployed OneUptime monitoring agents into clusters, or connected to an existing OneUptime instance
* Added Logs and Metrics tabs to the Applications, Namespaces, and Helm Releases views, surfacing OneUptime data when the Observability policy was enabled
* Added a new Pod Security Standards policy that enforced Kubernetes Pod Security Standards across Kubernetes environments
* Added a new Standard Network Security policy that applied baseline network-security rules across Kubernetes environments
* Added a workflow creation wizard

**Security improvements**

* Fixed unauthorized access via leftover service accounts
* Fixed path traversal in the swarm compose deployer, where configs/secrets file paths escaped the project root
* Fixed the Docker proxy resolving RBAC from a stale cached endpoint, so access changes after proxy creation weren't honoured until restart (2.39.0+)
* Fixed Edge async command routes over-gating authorized non-admins with a 403
* Fixed rolling restart / delete pod bypassing namespace RBAC, where RestartPod/DeletePod skipped the isKubeAdmin/nonAdminNamespaces check
* CVE remediation:
  * Upgraded oras.land/oras-go/v2 to 2.6.1 to remediate CVEs
  * Upgraded containerd to 1.7.33 / v2 2.2.5 to remediate CVEs
  * Upgraded google.golang.org/grpc to 1.82.1 to remediate GHSA-hrxh-6v49-42gf
  * Upgraded axios to 1.18.0 to remediate CVEs
  * Upgraded shell-quote to 1.8.4 to remediate CVEs

**Bug fixes**

* Fixed the "This node is not a swarm manager" error message when running inside a swarm
* Fixed image builds failing to authenticate against private registries in FROM lines by allowing the X-Registry-Config header through the proxy
* Fixed a team with valid access not appearing in Config access control while another team with identical access was visible
* Fixed AD/LDAP settings defects where special characters were stripped, the username format selection was invisible, the root domain was unpopulated, and the delete button was broken
* Fixed an issue where \[object Object] appeared as an element name on the Alerting page
* Fixed a problem that caused sources to fail to load
* Brought back shared Git credentials for GitOps Sources
* Fixed an issue where a space-delimited list of scopes wasn't correctly requesting access to resources on the user's behalf, so the Google consent screen didn't show the expected permissions
* Fixed the poll frequency selection dropdown staying on the default value
* Fixed RBAC policy's datatable namespace input
* Fixed the forced polling usage in Git sources
* Fixed Helm chart uninstall showing cosmetic errors only
* Fixed the tooltip rendering for environment variables in Portainer Application Templates
* Fixed the Ingress service port number being displayed as 0 instead of the configured value
* Fixed Kubernetes manifest deployments reporting success but silently failing when "Use namespace from manifest" was disabled
* Fixed an output mismatch in the Kubectl shell between BE and CE
* Fixed an issue where logout caused an infinite page reload
* Fixed a missing source in the list until refresh
* Fixed non-admin redeploy failing when numeric environment variables were quoted in a stack (invalid containerPort)
* Fixed Portainer STS 2.42.0 showing "1 Agent needs upgrading" when none did
* Fixed Docker stack deployments that exceeded the 15-minute timeout remaining stuck in the "Deploying" state and blocking further redeployments
* Fixed RBAC policies not creating RoleBindings for grants with no namespace list (e.g. Operator, Helpdesk)
* Fixed re-assigning an edge group to an edge stack bringing back old state
* Fixed a regression where relative env\_file: in Git sub-directory stacks resolved from the project root instead of the compose file's directory
* Removed the hint box from the Applications page
* Fixed Swarm stack and service deployments reporting success despite image pull failures caused by insufficient disk space
* Fixed the issue where a standard user couldn't deploy a Git stack against an admin-created Source
* Improved edge tunnel resiliency over high-latency/lossy network links
* Fixed Swarm edge stacks with edge configs failing to deploy
* Fixed Swarm image deletion inconsistencies
* Fixed Swarm stack deployments failing to re-pull private Docker Hub images despite valid registry credentials
* Improved the containers list to show only the first three published ports inline, collapsing the rest into a "+N more" badge, so containers with many ports no longer broke the table layout
* Fixed a v2.43.0 migration related to stacks and sources
* Fixed incorrect WebSocket handler error messages
* Fixed dark mode styling issues on the Workflows page
* Fixed the way ListRefs ignored request context, causing "context deadline exceeded" on large repos
* Fixed SSRF protection ignoring Dialer timeouts
* Fixed application details/edit unconditionally querying nodes, which 403'd for namespace-scoped users and produced a spurious toast that blocked form edits
* Fixed an unexpected update triggered by a change to the Git stack reference
* Fixed various policies front-end issues
* Fixed create screens listing namespaces the user couldn't create in, where the dropdown was gated on a coarse namespace-write key (or not gated at all)
* Fixed edge agents registering with the wrong environment type under high-volume self-registration
* Fixed alignment issues and missing information in the Docker Async Agent dashboard screen
* Gated Kubernetes application action buttons by per-namespace authorization
* Implemented a catch-all for cases where the policy hadn't created per-namespace RoleBindings
* Fixed problems caused by remote update schedule reuse
* Added the missing workflow name on the source workflow tab
* Fixed problems with scheduled updates when a new schedule was created while an old one was still active
* Fixed the Environment Groups page lagging when updating user roles
* Fixed the updating of edge stacks using private repositories
* Fixed an installation media link opening the wrong page in the cluster creation form (omni)
* Hid the edit application YAML button in the UI when the user lacked permissions
* Fixed the Kubectl shell returning 403s for namespace operators, helpdesk, and read-only users; access was now gated on OperationPortainerWebsocketExec

## Release 2.39.5 LTS

July 14, 2026

### Known Issues

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot
* kubectl port-forward fails with Portainer kubeconfig in some configurations

**Known issues with Podman**

* Support for only CentOS 9, Podman 5 rootful
* Auto onboarding a Podman environment defaults to “Standard” and not “Podman”
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)

**Known issues with Talos clusters managed by Omni (BE only)**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster

### New in this Release

* Fixed a 2.39.4 regression where a relative `env_file:` in a Git stack whose compose file lives in a repository sub-directory was resolved against the project root instead of the compose file's own directory, deploying stacks with an empty environment or failing outright
* Improved Edge tunnel reliability over high-latency links (satellite/VSAT): the server no longer tears down a half-established tunnel on timeout, keep-alive and unlimited background retries were added on the agent, and the ping timeout was raised from 3s to 8s
* Fixed standard users not seeing all of their teams in access control selectors (e.g. when restricting access on a newly created Docker Config), caused by `FilterUserTeams` incorrectly dropping teams
* Fixed deleting images from the Swarm image list only removing them from a single node instead of every node they exist on
* Fixed a potential block where a Docker stack deployment exceeding the internal 15-minute timeout left the stack stuck in "Deploying" status, preventing further redeployments
* Fixed the environment details view always showing the default poll frequency for Edge environments instead of the saved value
* Added access control checks to the GitOps repository file search and file preview APIs (`POST /gitops/repo/files/search`, `POST /gitops/repo/file/preview`), preventing authenticated users from listing or extracting the contents of Git repositories they do not have permission to access
* Fixed Swarm edge stacks that use GitOps edge configs failing to deploy with "failed to parse compose file … no such file or directory", because the swarm deployer resolved relative `env_file` references against the compose file's directory instead of the stack working directory
* Upgraded `go.mongodb.org/mongo-driver` to 1.17.7 to address CVE-2026-2303
* Upgraded the Alpine base image from 3.23.4 to 3.24.1 to address OS-level package CVEs, including the jq advisories (CVE-2026-32316, CVE-2026-40164 and others)
* Upgraded `github.com/containerd/containerd/v2` to 2.2.5 to address the following CVEs:
  * CVE-2026-53488,
  * CVE-2026-53492,
  * CVE-2026-53489,
  * CVE-2026-47262,
  * CVE-2026-50195

## Release 2.39.4 LTS

June 25, 2026

### Known Issues

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot
* kubectl port-forward fails with Portainer kubeconfig in some configurations

**Known issues with Podman**

* Support for only CentOS 9, Podman 5 rootful
* Auto onboarding a Podman environment defaults to “Standard” and not “Podman”
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)

**Known issues with Talos clusters managed by Omni (BE only)**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster

### New in this Release

* Added an API endpoint to refresh Team/Group membership for a user
* Fixed an issue where users with no environment access are able to enumerate Kubernetes resources
* Fixed ecr token pre-validation error with warning log
* Fixed the way a standard user could not redeploy team stack or delete registry image
* Fixed the restore endpoint allowing admin takeover for uninitialised Portainer instances
* Fixed link on timed out page
* Replaced docker binary with libstack
* Fixed update & rollback jobs failing to be deleted or restarted if any of the environments in the edge group fail to update
* Fixed GitOps auto-update failure with private registry
* Fixed stack redeploy when stack references env\_file for non-admins
* Bumped go-git to 5.19.1 to address the following CVEs:
  * CVE-2026-45570,
  * CVE-2026-45571,
  * GHSA-w5pp-99ch-qj29
* Bumped go stdlib to 1.25.11 to remediate the following stdlib CVEs:
  * CVE-2026-42504
  * CVE-2026-27145
  * CVE-2026-42499
  * CVE-2026-39836
  * CVE-2026-39820
  * CVE-2026-33814
  * CVE-2026-33811
  * CVE-2026-39826
  * CVE-2026-39823
  * CVE-2026-39825
  * CVE-2026-42504
  * CVE-2026-27145
  * CVE-2026-42507

## Release 2.43.0 STS <a href="#release-2.43.0-sts" id="release-2.43.0-sts"></a>

June 25, 2026

### Known issues <a href="#known-issues-1" id="known-issues-1"></a>

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot.

**Known issues with Podman support**

* Support for only CentOS 9, Podman 5 rootful.

**Known issues with Talos clusters managed by Omni (BE only)**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### New in this release <a href="#new-in-this-release-1" id="new-in-this-release-1"></a>

**Removed Features**

* Removed the deprecated Provision KaaS Cluster feature

**New and improved features**

* GitOps Sources: new Source Creation wizard, Source Detail screen and Source editing, with reuse of existing sources when adding Docker repository stacks and Kubernetes Helm-from-git installs
* Display cached container images per node on Kubernetes
* In-product installation flow for KubeSolo-based single-node edge deployments
* Kubernetes application list and pod logs now default to expanded
* Environment Group Detail View update with a new sortable-list-based group list UI
* Kubernetes-Native Additive RBAC: opt-in toggle for additive RBAC policy mode plus per-namespace role support in the Kubernetes user-access model
* Added a new Docker cleanup policy: new governance policy for cleaning up Docker resources
* Added to built-in alerts: Kubernetes API Server high request latency alert
* Created configurable count-based severity tiers for the Node NotReady alert
* Added to the recommendations view: recommend enabling automated backups when none are configured; recommend using teams to segment access when there are >10 users and no teams; expandable Fleet Governance checklist
* Added a activity logging to GitOps Sources

**Security improvements**

* Added a one-time setup token, printed to the server logs at startup, that is required to create the first administrator account or restore a backup on a new, uninitialised instance.
* Implemented an SSRF protection mechanism with a configurable allow-list in settings (off / audit / enforce modes)
* Added an endpoint authorization check to `/api/kubernetes/{id}/*` routes, preventing users with no access from enumerating Kubernetes resources
* Fixed custom-template user-access checks that bypassed the Resource Control definition, allowing edit/inspect/delete authorization to ignore admins-only / public / team grants
* Filtered `GET namespace` results by the user's allowed-namespace list, returning Forbidden for namespaces the user cannot access
* Masked credentials in policy create/update API responses
* Fixed cluster roles incorrectly granted to a new user with no team memberships across all team-scoped namespaces
* Bumped `golang.org/x/net` to v0.55.0 for the following CVEs:
  * CVE-2026-39821, CVE-2026-25680, CVE-2026-25681, CVE-2026-27136, CVE-2026-42502, CVE-2026-42506
* Bumped `golang.org/x/crypto` to v0.52.0 for the following CVEs:
  * CVE-2026-39830, CVE-2026-39831, CVE-2026-39832, CVE-2026-39833, CVE-2026-39834, CVE-2026-42508, CVE-2026-46595
* Bumped `go.opentelemetry.io/otel` to v1.43.0 for the following CVEs:
  * CVE-2026-39882, CVE-2026-39883
* Bumped `github.com/go-git/go-git/v5` to v5.19.1 for the following CVEs:
  * CVE-2026-45571, GHSA-w5pp-99ch-qj29, CVE-2026-45570
* Bumped Go stdlib to 1.26.4 for the following CVEs:
  * CVE-2026-42504, CVE-2026-27145, CVE-2026-42507
* Bumped Go to 1.26.3 for the following CVEs:
  * CVE-2026-42499, CVE-2026-39836, CVE-2026-39820, CVE-2026-33814, CVE-2026-33811, CVE-2026-39826, CVE-2026-39823, CVE-2026-39825
* Bumped `containerd` to 1.7.32 and `containerd/v2` to 2.2.4 for the following CVEs:
  * CVE-2026-46680
* Upgraded the kubectl-shell Helm SDK to helm/v4 4.1.4 for the following CVEs:
  * CVE-2026-35204, CVE-2026-35205

**Bug fixes**

* Fixed edge stacks that could not be deployed (Helm file-path cleared incorrectly)
* Fixed a `ZodError` (`edgeStackId` invalid input) when deploying an edge stack from a private repo to a group
* Fixed "Invalid option: expected one of 1|2" error for environments in the waiting room
* Fixed edge agent poll-handler timeouts and deadlocks; stale tunnels are now cleaned up immediately
* Fixed webhook POST returning 404 "Unable to find a webhook with this token" (webhook ID creation in the frontend)
* Fixed Git auto-update polling failures for regular stacks caused by a cancelled deployment context
* Standard users with access permission can again browse and delete private registry images (2.39.2 regression)
* Fixed a 500 error on stack deploy/update when an invalid ECR registry is present; ECR token pre-validation errors now log a warning instead
* Networks assigned to a Docker Swarm service at creation time are now correctly applied to the created service
* Restored YAML syntax highlighting in the web editor
* Improved performance of the image up-to-date status indicator; the UI no longer becomes slow/unresponsive on environments with many containers
* Replaced the agent's `docker cp` shell-out with the Docker SDK, removing the bundled docker binary; fixed directory archiving
* Pass proxy configuration through to the compose-unpacker container
* Display a meaningful node count for Docker (non-swarm) on the home page
* Fixed environment up/down summary counts that were the wrong way round
* Fixed "Groups show No Environments" when environments are associated (Environment Groups detail breakdown regression)
* Removed a duplicate success notification on environment group update
* Environment group / home view UI bug fixes and environment-card consistency (long names wrap instead of overflowing)
* Unified Kubernetes application container actions as icon buttons with tooltip hover
* Improved the PVC deletion UX based on workload usage; fixed inability to delete unused Kubernetes volumes
* PVC list now hides system-namespace PersistentVolumeClaims unless "show system resources" is enabled
* Corrected the tooltip description for the pod-restart feature gate
* Made connectivity-test transport errors distinct from other errors (Linux error handling)
* Fixed table views missing horizontal margins
* Restored badge colors that were not visible in dark mode
* Fixed misalignment shown when an environment is down or has no containers
* Fixed a goroutine leak in user activity log
* Fixed environments being automatically removed from an Edge stack when updating an edge group
* Fixed update & rollback jobs that could not be deleted or restarted when an edge-group environment failed to update
* Fixed stack reference breaking stack deployment (commit hash now passed for git stacks)
* Fixed the dashboard not displaying (endpoint parsing on GET)
* Fixed GitOps auto-update failing to authenticate against a private registry unless the registry was explicitly selected on the stack
* Fixed GitOps auto-update deploying the manifest one commit behind after each git change (in-memory config hash for versioned folder resolution)
* Fixed migration failures upgrading from 2.13 to 2.39 (added missing nil checks in the migrator)
* Non-admin users can again redeploy a stack that references an `env_file` (compose validation regression in 2.39.x)
* Fixed user removal and role updates failing in the group access tab
* Fixed policies partially applying on unsupported environments / despite a warning for mixed agent groups
* Fixed Docker edge agent and policy deletion bugs
* Corrected the Docker cleanup policy filter-bar statuses
* Implemented Helm release conflict detection for chart-based policies; fixed releases stuck in pending-install for externally sourced charts
* Fixed alerting threshold input UI: prevented negative thresholds, unit auto-conversion and display drift
* Removed the misleading state tooltip from the active alerts table
* Fixed an issue with Omni cluster provisioning where partial clusters could be created on a Talos and Kubernetes version mismatch
* Fixed an issue with the Omni feature where the Talos version-select dropdown was clipping and scroll boxes were failing to expand
* Fixed application logs for consistent log action-bar heights and other minor UI elements
* Removed the browsing-snapshot badge from the home view
* Fixed a recommendations link issue: unassigned environments now navigate to the environments list view instead of the group page

## Release 2.39.3 LTS

June 4, 2026

### Known Issues

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot

**Known issues with Podman**

* Support for only CentOS 9, Podman 5 rootful
* Auto onboarding a Podman environment defaults to “Standard” and not “Podman”
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)

**Known issues with Talos clusters managed by Omni (BE only)**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster

### New in this Release

* Fixed a panic in Chisel
* Bumped `in-toto-golang` to 0.11.0 to address GHSA-pmwq-pjrm-6p5r
* Fixed a team access escalation via `AuthorizedResourceControlUpdate` logic flaw
* Fixed a full-read server-side request forgery (SSRF) vulnerability in the GitLab Registry Proxy endpoint that could be exploited via the `X-Gitlab-Domain` header
* Bumped `github.com/go-git/go-git/v5` to 5.18.0 to address the following CVEs:
  * CVE-2026-34165
  * GHSA-3xc5-wrhm-f963
  * CVE-2026-33762
* Bumped `golang.org/x/net` to >= 0.53.0 to address the following CVEs:
  * CVE-2026-27141
  * CVE-2026-33814
* Fixed the "Re-pull image and redeploy" toggle
* Improved edge environment snapshot reliability by proactively triggering snapshots
* Bumped `golang.org/x/crypto` to 0.52.0 to address the following CVEs:
  * CVE-2026-39830
  * CVE-2026-39831
  * CVE-2026-39832
  * CVE-2026-39833
  * CVE-2026-39834
  * CVE-2026-42508
  * CVE-2026-46595
* Fixed a Git Auto Update polling failure for Stacks caused by improper shutdowns
* Fixed a race condition caused by a Kubernetes client stored in a shared field with concurrent access
* Added nil guards to older version migrations
* Fixed an issue that could cause Edge Stacks to be removed from the incorrect environment
* Fixed a `goroutine` leak in the user activity log cleanup process

## Release 2.42.0 STS <a href="#release-2.42.0-sts" id="release-2.42.0-sts"></a>

May 21, 2026

### Known issues <a href="#known-issues-2" id="known-issues-2"></a>

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot.

**Known issues with Podman support**

* Support for only CentOS 9, Podman 5 rootful.

**Known issues with Talos clusters managed by Omni (BE only)**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### New in this release <a href="#new-in-this-release-2" id="new-in-this-release-2"></a>

**Breaking Changes**

* Removal of legacy CSRF fallback (scheduled). The legacy-csrf feature flag, introduced in 2.41 as a temporary migration aid, has been removed as scheduled. Users still relying on this flag must resolve any CSRF configuration issues before upgrading (see the [2.41 breaking changes](https://docs.portainer.io/sts/release-notes#breaking-changes-1) for details). This change also resolves CVE-2025-47909.

**Removed Features**

* Removed OpenAMT integration.

**New and improved features**

* Added theme selector to the user menu, allowing switching between light, dark, and high-contrast themes without navigating to settings.
* Added GitOps sources list view and source detail view for managing Git sources used in deployments.
* Added a connectivity test before adding edge environments.
* Added Docker host disk usage display to the host details view.
* Replaced Kubernetes Volume view with 3 new tables for PV, PVC, SC (PersistentVolumes, PersistentVolumeClaims, StorageClasses).
* Added link ability between Kubernetes secrets and service account image pull secrets for private registry access.
* Added pod restart and pod delete support on the Kubernetes application details page.
* Improved Application Container list, separated pod info from containers list.
* Ported Swarm stack deployments to use libstack, eliminating the embedded Docker binary from CE/BE images.
* Added support for volumes-only mount paths in the agent, enabling environments where Docker volumes are accessible via non-default mount paths.
* Added missing snapshot collection for Edge Agents with long running Chisel connections.
* Added scheduled local backup with configurable cron schedule and retention policy.
* Added Azure Blob Storage as a backup destination.
* Added multi-severity alerting for some alert types, allowing different thresholds to be configured for critical, warning and info levels.
* Added alert rule categories to the alerting rules view for grouping and filtering.
* Added multiple new built-in Kubernetes alerting rules for etcd health, API server health, TLS certificate expiry, and nodes in NotReady state.
* Improved alert rules summaries for Kubernetes edge environments to include meaningful per-entity information (e.g. “Node worker-3 has been NotReady for 15 minutes” instead of “Node NotReady \[critical]”).

**Security improvements**

* Fixed Docker exec endpoint to enforce container resource controls, preventing unauthorized exec access to containers.
* Fixed Docker proxy to enforce resource controls on `/containers/{id}/attach/ws` WebSocket endpoint.
* Fixed URL path rewriting to clear the `RawPath` field, preventing path traversal via percent-encoded paths.
* Changed a default setting to enforce server-side EdgeID on first connection.
* Authentication cookies now have the `Secure` attribute set automatically when Portainer is accessed over HTTPS.
* Upgraded `golang.org/x/net` to v0.54.0 to address CVE-2026-27141 and CVE-2026-33814.
* Upgraded `github.com/go-git/go-git/v5` to v5.19.0 to address CVE-2026-34165, GHSA-3xc5-wrhm-f963, and CVE-2026-33762.
* Upgraded `github.com/in-toto/in-toto-golang` to v0.11.0 to address GHSA-pmwq-pjrm-6p5r.
* Upgraded `github.com/Azure/go-ntlmssp` to v0.1.1 to address CVE-2026-32952.
* Upgraded `github.com/prometheus/prometheus` to v0.311.3 to address CVE-2026-40179, GHSA-fw8g-cg8f-9j28, and CVE-2026-42151.
* Kubernetes role bindings and cluster roles are now generated with least-privilege permissions.

**Bug fixes**

* Fixed TLS configuration being accepted for Edge Agent environments via API (TLS is now correctly rejected for Edge Agent environment creation and updates).
* Fixed stack deployments hanging due to deadlock during ECR token refresh under concurrent stack deployments.
* Fixed Chisel panic caused by a negative WaitGroup counter.
* Fixed stack images being pulled in parallel causing rate-limiting failures; images are now pulled sequentially and `COMPOSE_PARALLEL_LIMIT` is respected.
* Fixed GitOps polling stopping permanently after a deployment error; auto-update now resumes correctly on subsequent polling cycles.
* Fixed GitOps auto-update skipping re-deployment when the commit hash was persisted before the deployment attempt; the hash is now only written after the deploy status is saved.
* Fixed an issue where editing a private git stack required re-entering credentials due to incorrect form validation and missing stack ID in gitops API calls.
* Fixed “Stack ID required” error appearing when viewing logs for containers not part of a stack.
* Fixed re-pull and redeploy operation to use the compose service for image pulling.
* Fixed `kubectl-shell-image` flag only taking effect on the first Portainer run; the flag is now re-applied on each restart.
* Fixed Kubernetes application edit buttons not working for Git-managed applications.
* Fixed effective access viewer not including policies when calculating user access.
* Fixed volume browsing failure when Docker data root is set to a non-default path.
* Fixed incorrect OS labels for edge agent and Docker API environments (Linux/Windows labels now aligned).
* Fixed change confirmation dialog incorrectly appearing during Helm deployment creation.
* Fixed Edge environment URLs displayed on the home page incorrectly showing the Portainer server URL; the URL is now hidden on the list view and the server/tunnel URLs are shown on the environment detail panel instead.
* Fixed environments with unknown version incorrectly showing as “outdated”.
* Fixed dropdown menus in the Omni wizard being hidden behind the sticky footer.
* Fixed missing icon in the host details view.
* Fixed sidebar parent menu items appearing misaligned.
* Fixed age filter on the home page not persisting across page reloads.
* Fixed Edge environment creation failing for CE users.
* Re-enabled kubectl shell in FIPS mode.
* Fixed data race on the Kubernetes client in the endpoints handler that could cause incorrect request or panics under concurrent load.
* Fixed invalid Helm value file path when GitOps Edge config is enabled.
* Fixed team deletion failing when one of the team’s environments is in a down status.
* Fixed namespace operator role being grantable in non-Kubernetes access options, causing permission errors in Docker environments.
* Improved the in-app upgrade confirmation dialog to clearly direct users to take a backup before upgrading.
* Fixed provisioning environments in the Omni wizard not being marked as Error when provisioning fails.
* Fixed Portainer recommendations incorrectly flagging the Unassigned group as ungoverned.
* Fixed stale environment metrics accumulating across collection cycles; metrics for deleted environments are now cleared so alert rules no longer fire on absent environments.
* Fixed change confirmation policy blocking all other policies from being applied on Kubernetes edge agents.
* Fixed long alert rule descriptions overflowing the alerting rules datatable.

## Release 2.39.2 LTS

May 7, 2026

### Known Issues

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot

**Known issues with Podman**

* Support for only CentOS 9, Podman 5 rootful
* Auto onboarding a Podman environment defaults to “Standard” and not “Podman”
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)

**Known issues with Talos clusters managed by Omni (BE only)**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster

### New in this Release

## Release 2.41.0 STS

April 30, 2026

### **Known issues**

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot

**Known issues with Podman support**

* Support for only CentOS 9, Podman 5 rootful

**Known issues with Talos clusters managed by Omni (BE only)**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster

### New in this release

#### Breaking changes

Changes to the CSRF protection implementation may cause failures when upgrading:

* Portainer fails to start with a fatal log entry like `failed to build server | error="invalid url for trusted origin... trusted_origin: \"portainer.example.com\""`. The new implementation requires each entry in the trusted origins list to be a full URL including scheme (e.g. `https://portainer.example.com`); bare hostnames are no longer accepted.
* Browser requests return `403 Forbidden` on state-changing actions, with `CSRF check failed` entries in the server logs. This means the browser's origin is not in the trusted origins list and needs to be added.

The previous CSRF implementation can be re-enabled by starting Portainer with the `legacy-csrf` feature flag (`-feat legacy-csrf`). This flag is provided for 2.41 only and is scheduled for removal in 2.42 - [please report any problems](https://github.com/portainer/portainer/issues) so they can be addressed before the flag is removed.

#### Removed features

* Removed MicroK8s cluster provisioning and management integration from the EE server.

#### New and improved features

* Added support for deploying Helm chart edge stacks sourced from Helm repositories and Git repositories.
* Reworked Docker stack creation and deployment to an async flow for consistent behaviour with Compose.
* Kubernetes Manifest GitOps stacks can now be edited after deployment — admins can update the Git repository URL, reference, manifest filename, and credentials from the application detail view instead of tearing down and recreating the stack.
* Added TUI (text-based UI) application support to the Web Console and kubectl shell, including proper terminal resize handling.
* Added a "Redeploy" button to the Git-backed stack detail view for pulling and redeploying from the repository.
* Added visible rendering of special and non-printable characters in the web code editor.
* Added Edit YAML and Describe actions to Services, Jobs, CronJobs, Roles, RoleBindings, ClusterRoles, and ClusterRoleBindings datatables in the Kubernetes UI.
* Added support for pruning unused Docker images from the Images list, with a confirmation modal.
* Refreshed the navigation bar and page header styling.
* Added a registry-access notice on Kubernetes app create/edit and Helm install/upgrade views to guide users to configure registry access.
* Added a GitOps Workflows page — a new top-level sidebar item that lists every GitOps workflow across environments and edge stacks with a status summary bar, sortable list, and cross-jump to each stack's edit view. The backing API is RBAC-aware: admins see everything; Edge admins see Edge-stack workflows; environment and Kubernetes-namespace operators see workflows scoped to what they manage; standard users see workflows on stacks they can access via team membership.
* Added custom namespace support when deploying Helm-based edge stacks.
* Home UI improvements to highlight environment groups.
* Alerting graduates to GA: agent-side evaluation of Kubernetes alert rules on Edge Standard agents.
* Added Omni install-disk customization in Talos install settings: operators can select the system install disk, set the EPHEMERAL partition size, and optionally enable a User Volume with a size cap. Generates Talos-compatible `VolumeConfig` and `UserVolumeConfig` templates with matching validation and tests.
* Added the `Hide security-opt for non-administrators` option to the Docker security policy.
* Added new Recommendations page.

#### Security improvements

* Bumped Go toolchain to 1.26.2 to remediate the following CVEs:
  * CVE-2026-32280 (crypto/x509 excessive chain-building work in Verify, denial of service)
  * CVE-2026-32281 (crypto/x509 inefficient policy validation, denial of service)
  * CVE-2026-32283 (crypto/tls 1.3 key update deadlock, uncontrolled resource consumption)
  * CVE-2026-33810 (crypto/x509 excluded DNS constraints not applied to wildcard domains in different case)
* Bumped helm.sh/helm/v4 to v4.1.4 to remediate the following CVEs:
  * CVE-2026-35204 (plugin version path traversal enables arbitrary file write; GHSA-vmx8-mqv2-9gmg)
  * CVE-2026-35205 (plugin missing-provenance signature-verification bypass; GHSA-q5jf-9vfq-h4h7)
* Bumped github.com/moby/spdystream to v0.5.1 to remediate CVE-2026-35469.
* Bumped github.com/buger/jsonparser to v1.1.2 to remediate GHSA-6g7g-w4f8-9c9x.
* Upgraded the bundled Docker binary from v29.3.0 to v29.4.1 (agent, server-ce, server-ee, compose-unpacker), picking up Go 1.25.8 and 1.25.9 to mitigate the following CVEs:
  * CVE-2026-25679
  * CVE-2026-27142
  * CVE-2026-27139
  * CVE-2026-32280
  * CVE-2026-32281
  * CVE-2026-32283
  * CVE-2026-32282
  * CVE-2026-32289
  * CVE-2026-32288

#### Bug fixes

* Fixed keyword search failing to highlight matches in application and container log views.
* Fixed several data races in Kubernetes environment detection by switching to transactional code.
* Fixed a use-after-close data race in the endpoint force-update service.
* Cached the MOTD on the server to eliminate a banner-related layout shift on page load.
* Fixed published-port rendering in the Containers list so the icon and port text appear on the same row instead of wrapping to separate lines.
* Fixed the Container details page rendering as empty when the container reports a healthcheck with an empty Log array (the check now uses `health.Log?.length`).
* Fixed the Deploy button not re-enabling when editing a running stack's YAML.
* Reworked the stack update flow to the async model already used for stack create.
* Fixed a goroutine leak in the Kubernetes pod exec websocket handler.
* Fixed `InvalidateUserKeyCache` returning an incorrect value.
* Fixed Git repository errors returning raw HTML by returning a clean error message instead.
* Fixed a "missing file" error when updating a Git-backed stack's repository URL.
* Fixed Git credentials not being saved when creating or updating repository-backed stacks.
* Suppressed noisy error toasts from repository validation queries by honouring the `meta.error` flag.
* Reduced noisy repository validation requests and fixed assorted errors on the GitOps form.
* Fixed a data race in Docker service restore caused by a shared handler field.
* Added a success toast when a stack is deployed.
* Fixed several potential nil-pointer dereferences across Kubernetes (applications, cronjob, ingress, job, pod, custom resources), LDAP, EKS, and Edge revoke code paths.
* Fixed the volume dropdown blanking out after selection when creating a container — the selected volume name now stays visible in the control.
* Fixed kubectl shell issues including closing the terminal on Ctrl+D.
* Fixed a data race in the portainer-updater container health checker.
* Fixed a resource leak in the portainer-updater log query helper.
* Fixed a websocket data race and goroutine leak by adding proper locking around hijacked connections.
* Fixed Edge stack retry on the agent: the `FirstAction` timestamp was captured once and never reset, causing retries to silently stop working 7 days after the agent first saw a stack. It's now reset on each deployment so retries work for the configured window from the latest action.
* Fixed Kubernetes CronJob executions showing identical lists for same-named CronJobs across namespaces.
* Removed the non-functional items-per-page selector from the Kubernetes CronJob executions datatable.
* Fixed malformed YAML documents in the Kubernetes web editor.
* Fixed an issue where a modal could outgrow the viewport and not be visible.
* Adjusted page header padding and spacing, and fixed breadcrumb first-item rendering.
* Fixed the Docker proxy rejecting valid empty-body requests (e.g. `container start`) as required by the Docker API.
* Fixed Azure GitOps credentials using the wrong authorization type.
* Fixed a nil-pointer panic when non-admin users listed webhooks.
* Fixed Swarm → Kubernetes stack migration hanging on a `/docker/swarm` call when the target environment has no Docker daemon. The migration now skips the Swarm lookup when the target is Kubernetes (passing an `isKubernetesTarget` flag from the form), tolerates an already-existing namespace instead of failing, and correctly captures errors Docker CLI writes to stdout (previously produced 500s with an empty JSON body).
* Fixed counter-intuitive new-row behaviour and assorted bugs in RBAC policy inline editing.
* Fixed the policy/environment banner border not wrapping to full screen height in Firefox.
* Aligned license alert and expiration panel styles, and used a consistent contact link.
* Resolved the "content cache must be set" error when using Helm OCI dependencies.
* Updated links in Policies code to point at the correct documentation pages.

## Release 2.40.0 STS

March 26, 2026

### **Known issues**

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot

**Known issues with Podman support**

* Auto onboarding a Podman environment defaults to “Standard” and not “Podman”
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

**Known issues with Talos clusters managed by Omni (BE only)**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster

### New in this Release <a href="#new-in-this-release" id="new-in-this-release"></a>

**New and improved features**

* Added an information panel showing current and planned GitOps deployment details when a Git URL or config path is changed
* Docker Compose GitOps stacks can now have their Git URL, config path, and entry point edited after creation
* Cleaned up Git authentication token handling — GitHub tokens can now be entered directly in the Token field rather than the Basic auth field
* Added a `-remove-orphans` / prune option when deploying Docker Compose stacks
* Added support for `-security-opt` when creating Docker containers
* Upgraded Helm Go SDK to v4
* Upgraded Kubernetes dependencies to v1.35
* GitOps failures are now surfaced in the UI for Helm charts, Kubernetes manifests, and Docker Compose stacks when Portainer cannot reach the Git repository
* Added Kompose support for migrating Docker Compose workloads to Kubernetes
* Added Helm chart policy support for async Edge agents
* Added Banner and Custom Change Confirmation policy type
* Added new policy templates for Fleet Governance Policies
* Added service account details view
* Added private registries to default service account as imagePullSecrets to automatically allow private image pulls for applications in associated namespaces
* Improved registry secret display — secrets list and details views now show the associated Portainer registry name

**Security improvements**

* Upgraded CIRCL library to v1.6.3 to fix GO-2026-4550 incorrect secp384r1 CombinedMult calculation
* Upgraded go-git to v5.17.0 to fix GO-2026-4473 improper verification of data integrity for .idx and .pack files
* Upgraded OpenTelemetry Go SDK to v1.41.0 to fix GO-2026-4394 arbitrary code execution via PATH hijacking vulnerability
* Upgraded OpenTelemetry SDK to v1.42.0 to fix CVE-2026-24051
* Upgraded Docker binary to v29.3.0 to mitigate CVE-2025-68121
* Bumped golang-jwt/jwt/v4 to v4.5.2 to fix CVE-2025-30204 regression
* Upgraded gRPC to v1.79.3 to fix CVE-2026-33186
* Fixed missing authorization check on the Custom Template file content API endpoint

**Bug Fixes**

* Fixed GitOps Edge Configurations not restarting the correct service when a bind-mounted configuration file changes
* Fixed Git reference (branch/tag/commit) input field not working in GitOps forms
* Fixed container incorrectly shown as running in the UI while Docker reports it as restarting or removing
* Fixed stack update/edit button remaining clickable during form submission
* Fixed Git-based Docker stacks from GitLab failing environment variable validation for non-admin users
* Fixed Helm Edge stacks being incorrectly marked as External Edge stacks
* Fixed Portainer console freezing when pasting more than 2000 characters
* Fixed TLS certificate upload failing when updating environment connection settings
* Fixed deleting a Kubernetes Edge stack causing the environment to appear as offline
* Fixed LDAP DN builder not accepting dashes in field values
* Fixed "Edit This Application" button being disabled for non-admin users on the Kubernetes application details page
* Fixed Docker Swarm Overlay Network issues causing "Unable to find an agent on any manager node" errors
* Fixed environment selector crashing after upgrade when a group referenced in a stack no longer exists
* Fixed not all containers for a Swarm service being shown
* Fixed blank dashboard appearing after upgrade to 2.39.0 caused by a panic in the UAC evaluation for external stacks
* Fixed container view failing with "Unable to retrieve registries: Unauthorized" for non-admin users
* Fixed race condition in stack update function registration that could cause internal state corruption
* Fixed WebSocket data race in logout handling
* Improved PostInitMigrate() performance from O(N²) to O(N log N)
* Fixed OAuth login failing when the OAuth provider returns a malformed Content-Type header (affects providers such as Cloudflare Access)
* Fixed log lines that are JSON-encoded strings rendering as character-index pairs instead of the actual log text
* Aligned Axios error message display in CE with the EE implementation
* Fixed Pod console not working for users with Namespace Operator and Operator roles
* Fixed fleet-wide policies performance scaling issue with 10k+ environments by skipping status enrichment in non-display code paths
* Fixed inability to add new environments to a group that already has a large number of environments
* Fixed "Update Policy" button appearing off-screen on the Kubernetes registry policy view
* Fixed bare library image names (e.g. `nginx:stable-alpine`) not matching in the Kubernetes registry restrict sources policy
* Fixed restrict sources policy wording and updated validation to allow creating a policy with no sources
* Fixed expanding a single storage class also expanding all other storage class rows
* Policy tables for Docker RBAC, Docker registry, Kubernetes RBAC, and Kubernetes registry are now inline-editable directly in the policy view rather than being read-only
* Fixed "Get Help" sidebar link having different styling to other sidebar items
* Fixed long banner messages causing display issues in the change confirmation policy
* Fixed Docker RBAC policy entries added via the second "Add Access" button disappearing after saving
* Fixed inconsistent tab styling across Edge groups, Edge stacks, and Edge jobs views

## Release 2.39.1 LTS <a href="#release-2.39.1-lts" id="release-2.39.1-lts"></a>

March 19, 2026

### **Known issues**

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot

**Known issues with Podman support**

* Auto onboarding a Podman environment defaults to “Standard” and not “Podman”
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

**Known issues with Talos clusters managed by Omni (BE only)**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster

### New in this Release <a href="#new-in-this-release" id="new-in-this-release"></a>

* Fixed an issue where a Git-based Docker stack from GitLab failed validation for non-admin users
* Re-enabled image registries for FIPS
* Fixed an issue where groups were missing after an upgrade
* Fixed an issue where not all containers for a service were shown in v2.39.0 Alpine
* Fixed an issue where users could not add new environments to an existing group when the group already contained a large number of environments
* Fixed an issue where the Edit this application button was disabled for non-admin users
* Fixed an issue where custom template file content was accessible to unauthorized users
* Fixed an issue where users could not view their containers
* Fixed an issue where users saw a blank dashboard
* Updated the kubectl shell image to version `1.35.2`
* Updated Kubernetes to version `1.35`
* Updated Go to version `1.25.8` to mitigate the following CVEs:
  * CVE-2026-25679
  * CVE-2026-27142
  * CVE-2026-27139
* Resolved the following CVEs:
  * GO-2026-4550
  * GO-2026-4473
  * GO-2026-4394
  * CVE-2026-24051
  * CVE-2025-68121
  * CVE-2026-33186

## Release 2.39.0 LTS

February 26, 2026

### Known issues

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot

**Known issues with Podman support**

* Auto onboarding a Podman environment defaults to “Standard” and not “Podman”
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

**Known issues with Talos clusters managed by Omni (BE only)**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster

### New in this Release

* Fixed an issue preventing environment group changes for Kubernetes standard agents from the environment details view
* Addressed security vulnerability disclosure
* Updated form behavior to only show errors after the input has been touched/visited or submitted
* Improved HTTP response code handling via the Portainer API
* Added default alphabetical sorting to the namespace dropdown list
* Fixed a UI issue where the dropdown form elements were overlapping with the footer
* Updated styling of shared tabs used throughout Portainer
* Improved TLS initialization for custom registries
* Fixed a memory leak in kubectl delete
* Fixed an issue where a “”Release: not found” error was presented when installing a Traefik ingress
* Fixed an issue when editing an environment that could inadvertently remove unix:// from URLs
* Reordered the agent options in the “Add Environment” interface
* Fixed an issue where Portainer was unable to pull from a private registry with a port in the URL
* Fixed an issue where a webhook was missing during the initial deployment
* Fixed an issue where the API response code from /docker/containers/create was returning 200 instead of 201
* Improved visibility of the "New version available" alert in light mode
* Upgraded package versions to mitigate potential frontend vulnerabilities
* Associated environments in a group will now only be saved when submitting the form
* Updated the documentation link supplied in the Portainer logs when a user tries to start Portainer BE with a CE database
* Fixed a 500 issue when loading Docker in the dashboard
* Fixed a problem with GitOps removing containers when image pull fails
* Fixed incorrect transaction usage around webhooks
* Fixed incorrect transaction usage when deleting endpoints
* Moved Fleet Governance Policies out of experimental, standardizing naming and presentation in-app
* Fixed a formatting issue where backup download error messages were displaying as \[object

ArrayBuffer] instead of human-readable text

* Fixed an error when creating a new environment group
* Fixed an issue where Podman environments were appearing in auto onboarding as Docker
* Moved “Policy based management” from Additional functionality to “Policies” within the Environment-related menu
* Updated misleading license overuse error messages
* Improved styling for the policy views
* Fixed dead-ends when creating policies on a fresh Portainer instance
* Removed “recommended” sentence from automatic patch updates
* Improved policy status performance
* Added a read only policy view for Docker environments
* Fixed an issue with read only policy view for regular users
* Stabilized the Policy Status states on the attachment section of the policy detail page
* Fixed an issue that could cause namespace errors when a Registry policy was applied
* Updated behavior for the Unassigned group within the Environment Groups list page
* Improved updating Edge client policy status state
* Set policy default overcommit to enabled for Kubernetes environments
* Fixed an issue with policy selection when there are more than 100 environments
* Fixed a policy status update edge case issue
* Fixed an issue where pod security constraints were not being properly created when policies were associated with an environment group
* Fixed an issue where the docker security policy with no rules prevents container creation for users
* Fixed incorrect policy plural in copy
* Ensured RBAC policies properly override environment and group level RBAC settings
* Fixed pagination issues in policy groups with large numbers of endpoints
* Improved policy status performance
* Updated security constraints port range to be visually wider
* Fixed an issue where some users were not able to add a Team to a Namespace after the 2.33.3 fix
* Fixed incorrect enabled disabled wording in Docker read only policy view
* Fixed inconsistent styling of the notice about settings being managed by a policy
* Fixed a data race in the alert manager
* Fixed a data race in the Omni service
* Fixed a deadlock in the auto onboarding code
* Fixed a timing attack in hash comparisons
* Fixed data races in the token cache manager
* Fixed improper logging in the Omni service
* Fixed incorrect transaction usage in the Pending Actions service
* Added the ability to bulk add existing environments to an environment group
* Removed the retry button from policy actions
* Resolved the following CVEs:
  * CVE-2025-61726
  * CVE-2025-68121
  * GO-2026-4337
  * CVE-2025-15467

## Release 2.38.1 STS

February 13, 2026

### Known issues

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot

**Known issues with Podman support**

* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

**Known issues with Talos clusters managed by Omni (BE only)**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster

### New in this Release

* Fixed an issue around changing an environment group for Kubernetes standard agent within the environment details view
* Fixed an issue where local environments using Docker would have their protocol removed
* Improved the namespace dropdown list to be sorted alphabetically by default
* Fixed an issue where environment changes were applied immediately instead of waiting for the Update group action
* Fixed an issue where Pod Security Constraints related policies were not correctly created
* Fixed an issue where policy selection was blocked when managing more than 100 environments and a supported environment was not detected
* Fixed an issue where resource overcommit was not enabled by default in the setup policy
* Worked on ensuring an RBAC policy will override the environment / group level RBAC settings
* Improved validation to ensure policy name is unique
* Improved the UX for policy status updates
* Re-added Policy based management under environment related menu
* Removed retry button from policy attachments table, replaced it with a timestamp of when it was last attempted to install
* Fixed an issue where a permissive Docker security policy was restricting standard users from managing containers
* Fixed an issue where standard users were seeing errors when viewing the policies applied to the Kubernetes environment they were in
* Resolved the following CVEs:
  * CVE-2025-61726
  * CVE-2025-61728
  * CVE-2025-61730

## Release 2.38.0 STS

January 29, 2026

### Known issues

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot

**Known issues with Policy Based Management (BE only)**

* When creating a Kubernetes Security Policy, the security setting for 'Restrict Proc Mount types' does not allow you to select Allowed Proc Mount types as it should
* The Kubernetes setup policy currently defaults to resource over-commit off. This diverges from the default Kubernetes over-commit setting. When creating a Kubernetes setup policy consider toggling resource over-commit on to match the Kubernetes default, otherwise you may experience an impact on existing workloads that rely on resource over-commit. In a future release we will adjust the policy default to match the Kubernetes default
* Currently, RBAC policies do not override environment or group-level settings, as they create non-conflicting role bindings. This may result in users retaining higher privileges (e.g. Environment Administrator) even when a policy is applied to restrict them to a Standard User role

**Known issues with Podman support**

* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

**Known issues with Talos clusters managed by Omni (BE only)**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster

### New in this Release

* Changed [Policy Based Management](admin/environments/policies/) from experimental to beta, to indicate that it is ready for you to test against your environments
* Fixed an issue where starting Stack is failed when the private image referenced by the stack was removed from the environment
* Fixed an issue where deploying a Stack in Kubernetes caused a memory leak
* Fixed a UI issue when updating edge stacks
* Changed the Docker security settings to safer default values
* Fixed a panic in Edge Group creation
* Fixed quote handling in TLS CLI flags
* Fixed error in GitOps while updating Stacks
* Fixed a problem that would cause for the Containers page to not load
* Bumped up the max Docker API version in the proxy
* Fixed a problem while duplicating/editing containers related to persistent MAC addresses
* Added correct propagation of Docker error messages back to the frontend
* Added missing validations for Swarm environments security settings
* Optimized server allocations for a faster startup
* Fixed GO-2025-3460
* Upgraded to Compose v2.40.3 to fix a panic
* Fixed a problem in config removal
* Upgraded Git library to fix compatibility problem with gitee
* Removed all the Matomo code to no longer collect user statistics
* Removed confusing Podman log message in Docker environments
* Replaced [gopkg.in/yaml.v3](http://gopkg.in/yaml.v3) with [go.yaml.in/yaml/v3](http://go.yaml.in/yaml/v3)
* Ensured the surfacing of Edge Stack file not found errors to the UI
* Changed the code to avoid creating updater networks
* Fixed registry selection recall for Stacks pages
* Fixed a nil pointer dereference error in FilterEndpoints()
* Fixed a nil pointer dereference error in deleteEndpointGroup()
* Fixed a nil pointer dereference error in CopyPath()
* Improved visibility on proxy errors
* Fixed a problem while renaming stacks on Swarm
* Fixed a problem that could cause encrypting an existing Portainer database to fail
* Improved the Azure Container Instance (ACI) experience with a new environment variables section in the creation form and a corresponding table in the instance view
* Updated the Portainer logo and favicon throughout the application to the new branding
* Upgraded the golang/stdlib to version 1.24.11 to the following CVEs in the Portainer agent:
  * CVE-2025-61729
  * CVE-2025-61727
  * CVE-2025-47914
* Fixed an issue where Web Editor based Kubernetes app deployment ignores the selected namespace
* Fixed an issue where Edit/Upgrade buttons not functioning on Helm chart details page
* Fixed an issue where the docker-compose file was excluded for certain Git repository structures during Edge Stack deployment when Git Edge configuration was enabled, resulting in an “EntryFileName not found in DirEntries” error
* Fixed an issue where the Async Edge environment status could occasionally be cleared during Edge Stack deployment, causing the Edge Stack progress indicator to become stuck
* Enforced Async Snapshot data filtering by user role
* Fixed the Docker snapshot diff check in the Async Agent
* Fixed a problem in the Async Edge Config updates that would not let the previous files to be removed
* Added support for S3 backups via IRSA in EKS
* Fixed a problem with S3 backups and trailing slashes
* Added input validation to the `rollbackTo` query parameter
* Improved the overall experience of the Fleet management feature.
* Fixed an issue where the number of environments displayed in the policy view are capped at 99.
* Fixed an issue where the 'Allowed proc mount types' was missing from the policy screen.
* Fixed an issue where Namespace access table remains empty despite user additions.
* Improved the overall policy status filter.
* Fixed an issue where policy setup view incorrectly hides policy types.
* Improved the policy attachments to allow all environment groups as options.
* Improved stability of Kubernetes RBAC resources being applied and restored using a policy.
* Improved the policy feature with a status field to display the number of applied environments efficiently.
* Fixed an issue where incorrect environment group policy status may be displayed.
* Improved the environment summary view to contain list of associated policies.
* Fixed an issue where detaching a policy did not restore to the previous state.
* Improved the Policy creation experience to include sticky header and footers.
* Fixed an issue where policy view tries to open tunnel to async edge environment.
* Improved the policy creation to show the full preview of what will happen when a policy is applied.

## Release 2.37.0 STS

December 11, 2025

### Known issues <a href="#known-issues" id="known-issues"></a>

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot

**Known issues with Fleet Management (BE only)**

* The Policy Details screen displays at most 99 environments. However, the policy is applied to all environments associated with the selected environment groups
* When creating a Kubernetes Security Policy, the security setting for 'Restrict Proc Mount types' does not allow you to select Allowed Proc Mount types as it should

**Known issues with Podman support**

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

**Known issues with Talos clusters managed by Omni**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster

### New in this Release <a href="#new-in-this-release" id="new-in-this-release"></a>

* Introduced [Fleetwide Policies](admin/environments/policies/), a new feature allowing administrators to centrally configure reusable settings that are automatically applied and across all environments in a group. **This feature is experimental**
* Fixed an issue where a standard stack could not pull private images from a private registry during a GitOps update (polling/webhook) when "Re-pull image" was enabled and a relative path was configured
* Fixed an issue where the Update the Stack button was disabled when editing a standard stack deployed via the Web Editor
* Fixed Service view display for Docker Swarm
* Fixed a regression in the stack updates view
* Fixed the disabled Save button for GitHub Credentials Authentication
* Fixed the undesired regeneration of the webhook IDs
* Fixed the disabled Update stack button
* Fixed missing Compose configs for stacks
* Removed the environment names from error responses
* Fixed Edge Job logs API documentation
* Increased the validations in the Edge Jobs logs API
* Fixed an improper display of the editor search bar over a confirmation dialog
* Changed the Volumes Browser to prevent it from adding `.txt` extension when downloading files
* Removed the option to access host volumes for users that are not allowed to do it
* Added a check to avoid an empty EdgeID when polling in async mode
* Added a check to reject async environments in the Edge Jobs logs API
* Fixed a data-race related with alerting

## Release 2.33.5 LTS <a href="#release-2.33.5-lts" id="release-2.33.5-lts"></a>

November 27, 2025

### Known issues <a href="#known-issues" id="known-issues"></a>

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot

**Known issues with Podman support**

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

**Known issues with Talos clusters managed by Omni**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

#### New in this Release <a href="#new-in-this-release" id="new-in-this-release"></a>

* Added support for Docker v29

**Breaking change**

* Removed the optional raw snapshot response from some endpoint requests

## Release 2.36.0 STS

November 27, 2025

### Known issues

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot

**Known issues with Podman support**

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

**Known issues with Talos clusters managed by Omni**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### New in this Release

* Fixed an issue where Edge Stack GitOps Force Redeployment was not working
* Fixed an issue where Edge Stacks deployed via Git Repository were not redeployed when a new commit was pushed and the GitOps update was triggered
* Hid the Git credentials and PAT when the stored ones are being used
* Added resiliency for power interruptions in the Async Edge Agent
* Added Users and Environment filters for the Activity Logs
* Added support for Helm Chart folders in the root Git directory
* Fixed a nil pointer dereference when adding team accesses to namespaces in Kubernetes environments
* Fixed Edge Stacks list inconsistent counts
* Fixed the Edge Stack relations reconciliation when updating endpoint groups
* Added the support for Kubernetes CRDs
* Fixed local development build scripts for community contributors with Apple M series chips
* Improved ECR session management in the Agent
* Added support for Docker v29
* Improved the consistency for GitOps across different scenarios
* Fixed the External label for Kubernetes environments
* Fixed namespace selection in the registry access page
* Improve the registry credential handling in compose files
* Fixed CVEs in the password reset helper
* Fixed the Prune services toggle for Swarm
* Added a `--data-path` flag to the password reset helper
* Fixed oversized custom icons in the templates view
* Added an access token connection test for DockerHub before registry creation
* Fixed the ability to uncheck filters after deleting filtered containers in the Container list view
* Fixed the Insecure toggle for custom registries
* Added the ability to rename Stacks
* Fixed the date picker calendar to display the 7 days of the week without overflowing
* Updated the privacy policy link
* Added auto-onboarding script for Podman
* Improved to display 'title' or 'tooltip' in all places that text is truncated in the UI
* Fixed the navigation bar to display Portainer correctly
* Fixed incorrect command syntax for Windows Edge agent deployment instructions
* Fixed Helm install docs link
* Fixed order of environment types
* Resolved the following CVEs:
  * CVE-2025-62725
  * CVE-2024-25621
  * CVE-2025-47913
  * CVE-2025-47906
  * CVE-2025-47910
  * CVE-2025-47907
  * CVE-2025-47912
  * CVE-2025-58183
  * CVE-2025-58185
  * CVE-2025-58186
  * CVE-2025-58187
  * CVE-2025-58188
  * CVE-2025-58189
  * CVE-2025-61723
  * CVE-2025-61724
  * CVE-2025-61725
  * CVE-2020-8911
  * CVE-2020-8912

### Deprecated and removed features

* Deprecated OpenAMT support

## Release 2.33.4 LTS <a href="#release-2.33.4-lts" id="release-2.33.4-lts"></a>

November 20, 2025

### Known issues <a href="#known-issues" id="known-issues"></a>

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot

**Known issues with Podman support**

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

**Known issues with Talos clusters managed by Omni**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### New in this Release

* Fixed an issue of broken manual stack force deployment
* Fixed an issue that caused the calendar widget to render incorrectly
* Resolved the following CVEs:
  * CVE-2024-25621
  * CVE-2025-47913
  * CVE-2025-47906
  * CVE-2025-47910
  * CVE-2025-47907
  * CVE-2025-47912
  * CVE-2025-58183
  * CVE-2025-58185
  * CVE-2025-58186
  * CVE-2025-58187
  * CVE-2025-58188
  * CVE-2025-58189
  * CVE-2025-61723
  * CVE-2025-61724
  * CVE-2025-61725

## Release 2.33.3 LTS <a href="#release-2.33.3-lts" id="release-2.33.3-lts"></a>

October 30, 2025

### Known issues <a href="#known-issues-1" id="known-issues-1"></a>

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot

**Known issues with Podman support**

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

**Known issues with Talos clusters managed by Omni**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### New in this Release

* Improved stability by attempting to compact using a read-only database
* Fixed an issue where WebSocket upgrade failed with Portainer generated `kubeconfig`
* Fixed an issue where a memory leak occurred during Kubernetes stack auto redeployment
* Fixed missing dependency versions displayed in the popup
* Fixed an issue where adding a team access to a namespace threw a panic error
* Fixed typos in Content-Security-Policy
* Improved the Activity Logs Date and Time filter
* Resolved CVE-2025-62725

## Release 2.35.0 STS

October 16, 2025

### Known issues

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### Known issues with Talos clusters managed by Omni

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### New in this Release

* Fixed a bug where the Edit Ingress page wasn’t displaying updated information immediately after making an update
* Fixed an issue where GitOps webhook URLs could be reused
* Fixed a data race issue caused by the Kubernetes client
* Fixed an issue that caused a memory leak when redeploying a Kubernetes stack
* Fixed an issue where the environment status filter did not properly handle the "Failed" state when used with Edge Stacks
* Added support for IPV6 network configuration for IPvlan Docker networks
* Added a new command flag `--compact-db` to allow database compaction on startup
* Fixed typos in Content-Security-Policy
* Added support for Helm GitOps allowing automatic upgrades based on changes to a Helm chart and/or Helm override files in a Git repository
* Fixed an issue with access control when users attempted to view resources in namespaces they don’t have access to
* Fixed an issue where WebSocket connections were not forwarded correctly to the Kubernetes API
* Fixed missing dependency versions in popup
* Fixed an error when deleting the last tag in a Github registry repository
* Added a toggle "Always clone Git repository" under the Edge Stack relative path setting to enforce cloning the latest Git repository during each redeployment
* Fixed an issue where the frontend proxied the registry tag list request with an encoded URL, which could cause a 404 error in certain Portainer server setups when listing registry tags
* Added a new automatic patch update feature (disabled by default) to ensure Portainer stays secure and consistent without manual intervention. This mechanism automatically applies patch releases (e.g. _x.x.n_), reducing version fragmentation and improving supportability.
* Added a help tooltip to the git Authorization type field
* Fixed an error where updating Portainer in Swarm would lead to portainer-updater being unable to execute the update
* Resolved the following CVEs:
  * CVE-2025-7783
  * CVE-2022-37601
  * CVE-2025-22868

### Deprecated and removed features

* None

## Release 2.33.2 LTS <a href="#release-2.33.2-lts" id="release-2.33.2-lts"></a>

September 25, 2025

### Known issues <a href="#known-issues-2" id="known-issues-2"></a>

* On Async Edge environments an invalid update schedule date can be displayed when browsing a snapshot

**Known issues with Podman support**

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

**Known issues with Talos clusters managed by Omni**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### New in this Release

* Fixed an issue where Standard Users could not join a container to a network
* Fixed an issue where the database encryption secret was incorrectly set
* Fixed an issue with Kubernetes Access Control
* Fixed an issue where GitOps webhook URLs could be reused
* Improved Helm repository validation to align with the behavior of the CLI
* Fixed an issue where the environment status filter did not properly handle the "Failed" state when used with Edge Stacks
* Fixed an issue where registry list API was returning back passwords
* Fixed a data race issue caused by the Kubernetes client
* Fixed an issue where the GitOps interval could be set to less than one minute
* Fixed an issue where the Edge stack for GitOps updates was not correctly saved to the edge agent’s stack folder
* Fixed an issue where SMTP authentication settings were not properly applied to the internal Alertmanager configuration file
* Fixed an issue where false-positive alerts were being triggered by the Backup alert rule
* Fixed an issue where Activity Log exports were limited to 2,000 items and search functionality was not working correctly
* Fixed an issue where invalid Docker Swarm warning shows up in Docker standalone environment
* Fixed an issue where Helm values fails to load when the repo contains mixed media types
* Bumped the following NPM dependencies to resolve vulnerabilities
  * axios → 1.7
  * coverage-v8 → \~2.1.9
  * vitest → 2.1.9
* Resolved the following CVEs:
  * CVE-2025-4676
  * CVE-2025-47907

#### Deprecated and removed features <a href="#deprecated-and-removed-features" id="deprecated-and-removed-features"></a>

* We have deprecated the `--sslcert` and `--sslkey` CLI options in favor of the `--tlscert` and `--tlskey` options respectively, and will be removing the `--sslcert` and `--sslkey` options in a future release.

## Release 2.34.0 STS

September 18, 2025

### Known issues

* On Async Edge environments, an invalid update schedule date can be displayed when browsing a snapshot

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### Known issues with Talos clusters managed by Omni

* It is not currently possible to upgrade either the Kubernetes or Talos versions under the Cluster settings page
* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### New in this release

* Increased Content-Security-Policy restrictions
* Added enforcement of a minimum polling interval value for GitOps
* Fixed environment type detection for the image status indicator
* Fixed an access control bug in Custom Templates
* Fixed inaccurate display of healthy containers count in environment listing
* Implemented higher priority for interactive database transactions over background processes like edge agent polling
* Fixed a data race in the job scheduler
* Removed the password from the response of the registry update request
* Fixed a problem that prevented the deployment of stacks from private repositories when Git credentials were entered manually
* Fixed a failure when deploying a stack that referred to multiple private registries under the same provider
* Fixed the display of Edge Groups when the number of environments is high
* Fixed the network connection to containers by Standard Users
* Removed `mingit` binary from Windows images
* Added `windows-2025` builds of the Portainer image
* Fixed an inconsistency while adding new edge environments
* Fixed Helm repository validation to match the library behavior
* Improved the view for editing registry repositories
* Fixed tab swapping in the Node details view
* Fixed inconsistencies in the display of Namespace resource limits
* Fixed Helm failures when the repository contains mixed media types
* Fixed the browsing of custom registries when using public TLS certificates
* Added support for shared credentials for Git operations
* Fixed the resource request slider
* Fixed the default DB encryption secret path
* Changed the filename of the downloaded async edge stacks logs to include the date and environment name
* Moved the Observability Alerting feature out of experimental:
  * Fixed a panic error caused by attempting to re-enable the internal alert manager after it had been disabled (`duplicate metrics collector registration attempted`)
  * Fixed an issue where disabling the notification channel toggle did not apply correctly
  * Fixed a false-positive condition where a backup alert would fire even when the backup completed successfully
  * Fixed the Environment Down alert rule not triggering correctly for Edge agents

### Deprecated and removed features

* None

## Release 2.33.1 LTS

August 27, 2025

### Known issues

* On Async Edge environments an invalid update schedule date can be displayed when browsing a snapshot

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### Known issues with Talos clusters managed by Omni

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### New in this Release

* Fixed an issue where the environment status was not updating in a timely fashion for Standard Edge Agent
* Fixed an issue where the `--tlscert` and `--tlskey` CLI options did not work unless `--sslcert` and `--sslkey` were also provided
* Fixed an issue where Edge Stacks with GitOps enabled were not being updated correctly
* Fixed an issue where the container engine defaulted to Docker when associating the first Kubernetes environment
* Fixed an issue preventing updates from being scheduled when another update was already in progress
* Fixed an issue with upgrading Kubernetes version or Talos version for Omni managed environments
* Removed the requirement for authentication when using the SMTP alert notification type
* Fixed an issue where users were unable to deploy a stack from a private repository when Git credentials were entered manually
* Resolved the following CVEs:
  * CVE-2025-22871
  * CVE-2025-22868
  * CVE-2025-22869
  * CVE-2025-4673
  * CVE-2024-45341
  * CVE-2024-45336
  * CVE-2025-0913
  * CVE-2024-45338
  * CVE-2025-22872
  * CVE-2024-40635
  * CVE-2025-22870
  * CVE-2025-22866
  * CVE-2025-54410
  * GHSA-2464-8j7c-4cjm

## Release 2.33.0 LTS

August 20, 2025

### Known issues

* On Async Edge environments an invalid update schedule date can be displayed when browsing a snapshot

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### Known issues with Talos clusters managed by Omni

* It is not currently possible to upgrade either the Kubernetes or Talos versions under the Cluster settings page
* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### New in this release

* Improved the dropdown behavior when there are more than 1000 items
* Improved the YAML web editor
* Introduced the ability to add bearer token authentication support for Bitbucket Repositories
* Fixed an issue where duplicated events could be created by pending events
* Moved the kubectl shell feature to a pop-up window
* Improved performance by optimizing Edge Group endpoint relations
* Added Permissions-Policy header to improve security
* Fixed an issue where the log viewer could crash when rendering long multiline logs
* Fixed an issue where Portainer generated kubeconfig causes `kubectl exec` to fail
* Fixed an issue with custom logos not being aligned correctly
* Fixed an issue where Helm preview (dry run) errors could block some valid Helm installs
* Fixed an issue where Kubernetes environment stats were missing in the Home View
* Fixed an issue where the environment count could overlap with the other UI components in the Edge Configuration list view
* Fixed an issue with links to Secrets when there is a ConfigMap and a Secret with the same names
* Fixed an issue where edge stacks could show a status of unavailable when they were properly deployed
* Fixed an issue where Helm applications with the same workload name would get combined in the Applications page
* Fixed an issue where a standard user with access to a Helm registry could not load OCI Helm charts
* Fixed Swagger documentation
* Optimized the async edge devices snapshot processing
* Optimized the async edge device auto-onboarding process
* Improved the Kubernetes resource settings allow setting a request and no limit
* Improved server-side snapshot processing performance by filtering out noisy Docker snapshot fields for older agent versions
* Fixed an issue where Portainer failed to deploy a stack that refers to multiple private registries under the same provider
* Fixed an issue where Portainer was unable to get Helm charts (repos) from custom Helm registries with a custom TLS configuration
* Fixed an issue where the Edge Jobs page would crash at scale
* Fixed an issue where the Update and Rollback page could become unresponsive at scale
* Fixed an issue where deleting a user did not create a corresponding pending action
* Fixed an issue where a Git deployed application with a token reverted back to the basic auth type
* Fixed an issue where the edge group filter failed to fetch environments in the waiting room
* Fixed an issue where a failed async remote update could cause issues
* Fixed the time format to handle the timeout properly for the remote update
* Fixed an issue where an edge job cannot be deleted if the related endpoint is missing
* Resolved the following CVEs:
  * CVE-2025-55198
  * CVE-2025-55199
  * CVE-2025-54388
  * CVE-2020-8552
  * CVE-2025-8556
  * GHSA-fv92-fjc5-jj9h

### Deprecated and removed features

* The OpenAI integration experimental feature has been removed in this release.
* As previously announced, support for the Docker manifest list format (`application/vnd.docker.distribution.manifest.list.v2+json`) has been removed. All published container images now exclusively use the OCI image index format (`application/vnd.oci.image.index.v1+json`). Tooling that relied on Docker-specific media types should be updated to ensure compatibility with OCI-compliant image indexes.

## Release 2.32.0 STS

July 24, 2025

### Known issues <a href="#known-issues" id="known-issues"></a>

#### **Known issues with Podman support**

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### **Known issues with Talos clusters managed by Omni**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration and does not affect authentication for any other functionality in the cluster.

### New in this release

* Application rebranding
  * Updated Message of the day application banner to reflect new branding
  * Updated background colors across the application
  * Updated dark/light mode button colors
  * Updated dark/light mode colors in the nav side bar
  * Updated the logo for both narrow and wide sidebars and login screens
* Added a `--trusted-origins` flag to allow for CSRF protection in more complex setups
* Fixed error handling when creating a new Kubernetes application
* Updated the Docker binary version from v27.5.1 to v28.1.0
* Improved frontend services datatable tests
* Fixed an issue where the Kubernetes client cache was not cleared and created correctly per user
* Fixed an issue where Kubernetes namespace access changes were not reflected for API users after sign-in
* Fixed an issue where edge Kubernetes stacks were not deploying
* Fixed an issue where v3 templates were not accepting empty values in the form
* Fixed an issue where the image indicator was not displaying in swarm stacks and services page for private registries
* Replaced deprecated methods pkix.CertificateList, issuer.CheckCRLSignature, and x509.ParseCRL
* Enabled CSP by default
* Added the display of an event warning count when viewing Kubernetes resource lists
* Fixed a UI issue where table pagination was not working for edge environments
* Added basic support for viewing Kubernetes CRDs of type cloudNativePG
* Fixed an issue that prevented the use of and loading of values.yaml for Helm charts from custom registries
* Improved error handling for edge stack status when edge agent added to group
* Restructured user authorized environments for scaling and performance improvements
* UI Improvements to edge agent updates views (update and rollback)
  * New environments view for edge agents updates
  * New schedules view
* Migrated the Registries Repository page to React
* Deploying and upgrading a Helm application from an OCI Registry
  * Improved Helm chart references on install and upgrade
* Fixed an issue where the remote updater would show as successful when an unavailable updater image tag is used and the agent version remains unchanged
* Fixed an invalid date issue present when updating agents created from older versions
* Added a filter to exclude untrusted environments from edge agent updates so environments in the waiting room are not added
* Fixed an issue where the pod console was not working for users with Operator and Namespace Operator roles
* Moved endpoint relation configuration to environment creation to simplify endpoint relation workflow
* Added the display of the image creation date in the registry repository page
* Removed the display of the SHA-1 fingerprint when viewing a certificate
* Added Alerting functionality as an experimental feature
* Resolved the following CVEs:
  * CVE-2025-53547
  * CVE-2025-22874
  * CVE-2025-22781
  * CVE-2025-22871

### Deprecated and removed features

* The OpenAI integration experimental feature is deprecated in this release and will be removed in 2.33 LTS.
* As previously announced, support for the Docker manifest list format (`application/vnd.docker.distribution.manifest.list.v2+json`) has been removed. All published container images now exclusively use the OCI image index format (`application/vnd.oci.image.index.v1+json`). Tooling that relied on Docker-specific media types should be updated to ensure compatibility with OCI-compliant image indexes.

## Release 2.31.3 STS

July 3, 2025

### Known issues <a href="#known-issues" id="known-issues"></a>

#### **Known issues with Podman support**

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### **Known issues with Talos clusters managed by Omni**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration and does not affect authentication for any other functionality in the cluster.

### Changes <a href="#changes" id="changes"></a>

* Added the `--trusted-origins` CLI option and `TRUSTED_ORIGINS` environment variable to specify (in a comma-separated list) the domain(s) used to access Portainer when it is behind a reverse proxy. Use this option if Portainer is behind a reverse proxy and you are getting "Origin invalid" errors.

## Release 2.27.9 LTS

July 2, 2025

### Known issues <a href="#known-issues" id="known-issues"></a>

#### **Known issues with Podman support**

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### **Known issues with Talos clusters managed by Omni**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration and does not affect authentication for any other functionality in the cluster.

### Changes <a href="#changes" id="changes"></a>

* Added the `--trusted-origins` CLI option and `TRUSTED_ORIGINS` environment variable to specify (in a comma-separated list) the domain(s) used to access Portainer when it is behind a reverse proxy. Use this option if Portainer is behind a reverse proxy and you are getting "Origin invalid" errors.

## Release 2.31.2 <a href="#release-2.27.7" id="release-2.27.7"></a>

June 26, 2025

### Known issues

* Users with Portainer deployed behind a reverse proxy may encounter "Origin invalid" issues under some configurations. We recommend updating to 2.31.3 which provides a workaround to this issue.

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### Known issues with Talos clusters managed by Omni

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### Changes

* Fixed an issue that prevented the use of and loading of values.yaml for Helm charts from custom registries

## Release 2.27.8 <a href="#release-2.27.7" id="release-2.27.7"></a>

June 25, 2025

### Known issues <a href="#known-issues" id="known-issues"></a>

* Users with Portainer deployed behind a reverse proxy may encounter "Origin invalid" issues under some configurations. We recommend updating to 2.27.9 which provides a workaround to this issue.

#### **Known issues with Podman support**

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### **Known issues with Talos clusters managed by Omni**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration and does not affect authentication for any other functionality in the cluster.

### Changes <a href="#changes" id="changes"></a>

* Fixed an issue where the Kubernetes client cache was not cleared and created correctly per user
* Fixed an issue where Kubernetes namespace access changes were not reflected for API users after sign-in

## Release 2.31.1 <a href="#release-2.27.7" id="release-2.27.7"></a>

June 19, 2025

### Known issues

* Users with Portainer deployed behind a reverse proxy may encounter "Origin invalid" issues under some configurations. We recommend updating to 2.31.3 which provides a workaround to this issue.

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### Known issues with Talos clusters managed by Omni

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### Changes

* Added basic support for viewing Kubernetes CRDs of type cloudNativePG

## Release 2.27.7 <a href="#release-2.27.7" id="release-2.27.7"></a>

June 17, 2025

### Known issues <a href="#known-issues" id="known-issues"></a>

* Users with Portainer deployed behind a reverse proxy may encounter "Origin invalid" issues under some configurations. We recommend updating to 2.27.9 which provides a workaround to this issue.

#### **Known issues with Podman support**

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### **Known issues with Talos clusters managed by Omni**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration and does not affect authentication for any other functionality in the cluster.

### Changes <a href="#changes" id="changes"></a>

* Resolved the following CVEs:
  * CVE-2025-22871
  * CVE-2025-22874
  * CVE-2025-49593

## Release 2.31.0

June 12, 2025

### Known issues

* Users with Portainer deployed behind a reverse proxy may encounter "Origin invalid" issues under some configurations. We recommend updating to 2.31.3 which provides a workaround to this issue.

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### Known issues with Talos clusters managed by Omni

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### New in this release

* Made improvements to the Helm feature:
  * Replaced Helm logo with information about registry URL
  * Improved Helm install view to be able to select a desired chart version
  * Added registry drop down to filter Helm charts
  * Now displays more than 10 workloads under Helm expand in the Applications view
  * Improved performance for getting available versions for a release
* Added allow list of headers to send when proxying a request outside Portainer, all others are removed
* For Kubernetes config map and secret operations, make the request via the Portainer server and not directly from the browser
* Fixed an issue that caused Edge Agent mTLS certificates to be rejected incorrectly due to DNS name
* Fixed an error that could occur when associating edge agents that did not already have an edge group configured
* Fixed an error when viewing the results of an edge job with a large number of target environments
* Fixed a problem that could prevent removing an async environment from an edge group
* Improved mTLS performance by removing redundant validation step
* Upgraded dependencies to fix issue that caused Podman to redeploy all services when only one is changed
* Adjusted the behavior of the async agent to not waste effort sending compressed payloads when the compressed version is not smaller
* Added automated tests for edge update schedule
* Fixed an issue where Portainer would crash on snapshot with `--device nvidia.com/gpu=all` set
* Fixed an issue that caused the portainer-updater to get stuck in a retry loop when it failed to start the new image
* Fixed an issue where redeploying an Edge stack with a GitOps Edge configuration removed files and folders in the mounted directory
* Added a confirmation dialog with the option to re-pull the image and redeploy when using the Git repository method for Edge stack redeployment

### Deprecated and removed features

* We are transitioning our published container images to use the **OCI image index format** (`application/vnd.oci.image.index.v1+json`) instead of the traditional Docker manifest list format (`application/vnd.docker.distribution.manifest.list.v2+json`) in a future release. Any tooling relying on Docker-specific media types should be checked for compatibility, although most OCI-compliant tools already support this format.
* We are deprecating our image builds of Portainer Server CE and BE for Windows Server platform from this release. The Portainer Agent images will still be built for Windows Server - this only affects the Portainer Server container images.

## Release 2.30.1

May 20, 2025

### Known issues

* Users with Portainer deployed behind a reverse proxy may encounter "Origin invalid" issues under some configurations. We recommend updating to 2.31.3 which provides a workaround to this issue.

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### Known issues with Talos clusters managed by Omni

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### Changes

* Fixed an issue where the server rejected agent connections if the agent mTLS certificate DNS name did not match the Portainer API server URL in Edge compute settings.

## Release 2.30.0

May 15, 2025

### Known issues

* Users with Portainer deployed behind a reverse proxy may encounter "Origin invalid" issues under some configurations. We recommend updating to 2.31.3 which provides a workaround to this issue.

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### Known issues with Talos clusters managed by Omni

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### New in this release

* Made improvements to the Helm feature:
  * Added the ability to upgrade, rollback, and uninstall a Helm chart
  * Added the ability to display if a new chart version exists
  * Added the ability to show differentials with previous revision
  * Added Helm revision panel
  * Added Events tab
* Replaced the `kubectl` binary with the upstream SDK
* Added support for passing `PORTAINER_` prefixed environment variables from the edge agent to the edge stacks
* Fixed an issue where users were unable to perform a rolling restart for a deployment
* Enhanced the log collection and viewing for individual containers in async environments
* Fixed a missing `PORTAINER_EDGE_ID` variable in async environments
* Improved the visibility of errors when performing edge agent updates
* Optimized TLS validation for async environments
* Optimized the web editor performance
* Added Kerberos support for Windows AD Authentication
* Resolved the following CVEs:
  * CVE-2025-22871
  * CVE-2025-24358

### **Deprecated and removed features**

**Deprecated features**

* We are deprecating the provisioning features for Kubernetes as a service (KaaS) in this release, and the feature will be removed in a future release. You will still be able to use your existing KaaS clusters as normal.
* We are deprecating the provisioning and cluster management features for MicroK8s in this release, and the feature will be removed in a future release. You will still be able to use your existing MicroK8s clusters as normal, but additional MicroK8s management functionality will be removed in the future.

**Removed features**

None

## Release 2.27.6

May 9, 2025

### Known issues <a href="#known-issues" id="known-issues"></a>

#### **Known issues with Podman support**

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### **Known issues with Talos clusters managed by Omni**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration and does not affect authentication for any other functionality in the cluster.

### Changes <a href="#changes" id="changes"></a>

*

## Release 2.27.5

May 2, 2025

### Known issues <a href="#known-issues" id="known-issues"></a>

#### **Known issues with Podman support**

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### **Known issues with Talos clusters managed by Omni**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration and does not affect authentication for any other functionality in the cluster.

### Changes <a href="#changes" id="changes"></a>

* Fixed an issue where the PORTAINER\_EDGE\_ID variable was not being set properly

## Release 2.29.2

April 24, 2025

### Known issues

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### Known issues with Talos clusters managed by Omni

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### Changes

* Reverted the [github.com/gorilla/csrf](http://github.com/gorilla/csrf) library version bump

## Release 2.29.1

April 23, 2025

### Known issues

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### Known issues with Talos clusters managed by Omni

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### Changes

* Fixed an issue where a user with the Namespace Operator role was not able to view Git based applications and registries
* Fixed an issue on the namespace creation view when fetching services from an empty namespace
* Resolved the following CVEs:
  * CVE-2025-22871
  * CVE-2025-22872
  * CVE-2025-22870
  * CVE-2025-22866
  * CVE-2024-45338

## Release 2.29.0

April 16, 2025

### Known issues

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### Known issues with Talos clusters managed by Omni

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### New in this release

* Added code auto-completion in the Stack web editor.
* Improved the Helm details view to provide more comprehensive information about Helm releases.
* Added an informational message on the Edge Stack page regarding edge config file interpolation.
* Improved performance by skipping the processing of raw Docker snapshots when possible.
* Refactored the Helm upgrade implementation for improved stability and maintainability.
* Fixed an issue where Edge groups with more than 10k environments could not be edited.
* Fixed an issue where brackets and braces in URLs were incorrectly encoded.
* Fixed an issue where `libstack` used an incorrect working directory in some scenarios.
* Fixed an issue that prevented stack deployment when the Compose file contained profiles.
* Fixed an issue where HTTP panics were being suppressed, reducing visibility of failures.
* Fixed an issue where updating an Edge stack caused the process to get stuck.
* Fixed an issue where all ConfigMaps and Secrets in Kubernetes environments were incorrectly labeled as unused.
* Fixed an issue where Kubernetes cluster reservations were not being displayed.
* Fixed an issue where master/control plane nodes appeared as worker nodes on the cluster information page.
* Fixed a UI issue where the sub-table was misaligned compared to the main table items on the Kubernetes application list page.
* Fixed a UI alignment issue with tags in the Kubernetes ConfigMap and Secret views.
* Resolved the following CVEs:
  * CVE-2025-22868
  * CVE-2025-30204
  * CVE-2025-32386
  * CVE-2025-32387
* Implemented functionality to provide an additional method to update Team Memberships from external auth using API keys.
* Fixed an issue where user access was lost due to the `--disable-role-sync` flag in Kubernetes environments.
* Added the ability to assign a new role, Namespace Operator, for Kubernetes.
* Added support to view details of mTLS CA and server certificates in the Edge Compute settings.
* Added a feature to display mTLS certificate information for each environment on the home page.
* Added the ability to view mTLS certificate errors by hovering over the mTLS label on the home page.
* Introduced build-time validation for RBAC authorization usage in the frontend.
* Added additional options for Edge agent async check-in intervals.
* Improved performance when updating Edge groups in Edge Stacks with configured Edge configurations.
* Improved performance when resolving endpoints based on Edge groups.
* Removed redundant status updates for async Edge agents.
* Fixed an issue where remote agent updates could not be scheduled properly for large Edge groups (>10k).
* Fixed an issue where the Environment Details page could not be opened for async Edge agents.
* Fixed an issue where async Edge agents did not use the default intervals.
* Fixed an issue where the Environment Group Access page failed to render the list view in large-scale environments.
* Fixed an issue with separating CPU and memory requests and limits.
* Fixed an issue where a false error message "Endpoint is not in async mode" was displayed.
* Fixed a data loss issue when updating stacks with relative path enabled.
* Fixed an error that occurred when updating user theme settings in the profile page.
* Fixed an issue where the container image form disappeared after a hard page refresh.
* Fixed an issue where admin users encountered an error when visiting a specific page.
* Fixed an issue where updating Edge groups in Edge Stacks failed when Edge configuration was set.
* Fixed an issue where Edge configurations were not being deleted.
* Fixed an issue where the container snapshot from async agents did not display environment variable information.
* Fixed an issue where an "edge secret is not allowed to transmit over HTTP” error could appear when pushing a change to an Edge Configuration using the API
* Fixed an index-out-of-range issue resulting in a panic when using ECR registry.
* Fixed a UI issue with missing left spacing for form labels in the container details view for async Edge environments.

### **Deprecated and removed features**

**Deprecated features**

None

**Removed features**

None

## Release 2.27.4

April 15, 2025

### Known issues <a href="#known-issues" id="known-issues"></a>

#### **Known issues with Podman support**

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### **Known issues with Talos clusters managed by Omni**

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration and does not affect authentication for any other functionality in the cluster.

### Changes <a href="#changes" id="changes"></a>

* Implemented functionality to provide a method to update Team Memberships from external auth
* Fixed an issue where an "edge secret is not allowed to transmit over HTTP” error could appear when pushing a change to an Edge Configuration using the API
* Resolved the following CVEs:
  * CVE-2025-22868
  * CVE-2025-30204
  * CVE-2025-32386
  * CVE-2025-32387

## Release 2.28.1

March 20, 2025

### Known issues

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### Known issues with Talos clusters managed by Omni

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### Changes

* Fixed "unable to retrieve namespace" errors visible in Kubernetes environments using CA-signed TLS certificates

## Release 2.28.0

March 19, 2025

This is a STS (Short Term Support) release that includes all the changes added up to and including the 2.27.2 patch release as well as various fixes aimed at enhancing the stability and scalability of Portainer. For more details on what is included from the 2.27 release, refer to the [2.27 release notes](release-notes.md#release-2.27.0).

### Known issues

* We are aware of an issue in 2.28.0 for Kubernetes environments with CA-signed TLS certificates configured. A patch release is coming for this issue but we do not recommend users with this configuration update to 2.28.0 at this time.

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### Known issues with Talos clusters managed by Omni

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### New in this release

* Fixed an issue where users were unable to view details of the Portainer Server image
* Fixed an issue where Swarm stacks that had recently been stopped were unable to be restarted
* Optimized the update of endpoint relations
* Added the display of external Load Balancer information in the UI
* Fixed an issue where mTLS certs uploaded in the app were ignored on server restart
* Switched to using the official Helm SDK rather than Helm Binary
* Converted the Cluster Details view to React
* Added a mTLS status icon to environments
* Fixed an issue where the select all checkbox didn't reflect the selected state
* Fixed an issue with Kubeconfig generation when using real SSL certs
* Added the ability to view the mTLS certificate in the UI
* Converted the Helm details view to React
* Fixed an issue where the Edge stack count could be doubled
* Optimized Edge Stack performance
* Added the ability to dynamically choose env files to include in Docker Compose
* Ensured all list API calls; namespaces, applications, configMaps etc filter out system resources for all non-admin users
* Fixed an issue where invalid deployments could fail silently
* Migrated the Helm templates list to React
* Added the ability to view the mTLS CA certificate in the UI
* Fixed an issue where the namespaces dropdown could list namespaces the user did not have access to
* Optimized automatic team memberships
* Fixed an issue where adding Omni nodes wasn't showing available machines
* Fixed user access loss due to `--disable-role-sync` flag
* Fixed an issue where Edge Stacks with Edge Configurations could get stuck in a pending state when the Edge Configurations folder was not in the root of the repo

## Release 2.27.2

March 19, 2025

### Known issues

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### Known issues with Talos clusters managed by Omni

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### Changes

* Fixed an issue on Kubernetes environments where invalid deployments could fail silently
* Fixed an issue on Kubernetes environments where namespaces that the user did not have access to could be shown
* Fixed an issue where the select all checkbox didn't reflect the selected state
* Resolved CVE-2025-22869
* Optimized OAuth automatic team memberships
* Fixed an issue where adding Omni nodes wasn't showing available machines
* Fixed user access loss due to `--disable-role-sync` flag

## Release 2.27.1

February 27, 2025

### Known issues

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### Known issues with Talos clusters managed by Omni

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### **Changes**

* Security: Resolved CVE-2024-50338
* Fixed an issue where Compose files were not interpolated with .env
* Fixed an issue where team(s) added to namespace access disappeared when a new team was added to environment
* Added server certificate revalidation for mTLS connections
* Added a mTLS status indicator icon for Edge Agent environments

## Release 2.27.0

February 20, 2025

### Known issues

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### Known issues with Talos clusters managed by Omni

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

### New in this release

* Security: CVE-2025-21614, CVE-2025-21613, CVE-2024-45337, and CVE-2024-11053
* Fix: Early exit optimization does not return the correct error
* Fix: 2.19.5 - 2.21 Migration fails with "`StorageError: invalid object`"
* Optimization: Investigate the web editor slowdown while typing
* Improvement: Edge stack missing value warning improvement
* Fix: Removing an edge stack makes the backend panic
* Fix: Object not found inside the database (bucket=endpoint\_relations, key=8)
* Improvement: use an Edge Stack Status Update coordinator
* Fix: High memory usage when counting nodes and CPUs
* Fix: Unable to add environment to static Edge group
* Fix: Removing an edge stack makes the backend panic
* Fix: Error “failed to find local environment” occurs if there is at least one environment configured but no local environment
* Fix: Bitnami Helm Charts location has moved
* Fix: Edge stack "deployment received" counting is not correct with large scale deployments
* Fix: Unable to deploy a git edge stack
* Fix: RegistryList API operation returns password in clear text
* Fix: Agent Edge stack status watcher errors on Swarm
* Fix: edge\_stack folder in volume is not deleted after Edge stack is removed
* Fix: Swarm: Empty/incorrect value in Host column of Images list
* Fix: Unpopulated Volumes Dropdown in App Templates in Portainer 2.21.4
* Fix: "Select all" should select only elements of the current page
* Fix: podman doesnt appear in the option to filter by platform in the homepage
* Fix: Edge stack webhooks cannot be disabled once created
* Fix: Unable to expand application list rows to view published URLs
* Improvement: Change docs URL schema to LTS / STS
* Fix: Group membership synchronization between Portainer and Azure OAuth appears to be broken
* Fix: Adding environment variables to an application with a configmap moves the configmap to the secrets section and brings down the app
* Improvement: Kubernetes - Rename `Create from file` to `Create from code`
* Fix: Incorrect Replicated count while performing rolling restart on deployment
* Fix: Kubernetes - Broken Cluster View
* Fix: Podman - Unable to create an image from a container
* Fix: User gets duplicated in a Team for each login, once it reaches 12 duplicates user unable to use any functions in Portainer
* Improvement: Unit test the docker RBAC layer in BE
* Improvement: Associating async Edge agent based devices in the waiting room outputs tunnel error
* Optimization: Remove useless pending actions on startup
* Fix: Edge Stack update not working
* Fix: Async snapshots are discarded from the server when the agent doesn't send them
* Fix: Update & Rollback schedules are not executed on standard edge agents
* Fix: Edge Stack update not working
* Fix: Unable to successfully update async edge stack using parallel update
* Fix: Edge stack webhook does not update and pass env variables at the same time
* Fix: Unable to redeploy stack if repo ref is changed
* Fix: Edge settings don't persist when restarting Portainer
* Fix: Can't Delete Image from Swarm Cluster
* Improvement: Stabilise the overall diagnostics data collection
* Improvement: Improve validations for Omni Credentials
* Fix: RoleBinding and ClusterRoleBinding removal issues
* Improvement: Refresh available machines when switching Omni credentials

### Deprecated and removed Features

**Deprecated features**

* Reminder: `<platform>-<arch>` image tags were deprecated in 2.21

**Removed features**

The following API endpoints have been removed:

* POST /endpoints/{id}/edge/trust
* GET /edge\_templates
* POST /templates/file
* POST /endpoints/{id}/kubernetes/helm/repositories
* GET /endpoints/{id}/kubernetes/helm/repositories
* GET /kubernetes/{id}/namespaces/{namespace}/configuration
* POST /cloud/{provider}/cluster
* GET /cloudcredentials
* POST /cloudcredentials
* GET /cloudcredentials/{id}
* DELETE /cloudcredentials/{id}
* PUT /cloudcredentials/{id}
* POST /custom\_templates
* POST /edge\_jobs
* GET /cloud/microk8s/addons
* POST /stacks
* DELETE /edge\_stacks/{id}/status/{environmentId}
* POST /edge\_stacks
* GET /status/version
* GET /status/nodes

## Release 2.26.1

January 21, 2025

### Known issues

#### Known issues with Docker support

* Service pruning does not work with stacks using relative paths

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### Known issues with Talos clusters managed by Omni

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

#### Known issues with Kubernetes

* Displaying job executions of cron jobs are limited to 3.

### Changes

* Fixed issues relating to the Omni / Talos integration:
  * Implemented additional validation when adding Omni credentials in Portainer to ensure the Service Account key is correct, that it has an admin role, and that it is not expired.
  * Prevent the deletion of Omni credentials if they are still in use with an Omni environment within Portainer.
  * Do not apply Machine Config patches when ‘Override network settings’ is disabled.

## Release 2.26.0

January 15, 2025

This is a STS (Short Term Support) release that includes all the changes added up to and including the 2.25.1 patch release as well as various fixes aimed at enhancing the stability and scalability of Portainer. For more details on what is included from the 2.25 release, refer to the [2.25 release notes](release-notes.md#release-2.25.0).

### Known issues

#### Known issues with Docker support

* Service pruning does not work with stacks using relative paths

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

#### Known issues with Talos clusters managed by Omni

* Loading Omni specific information in the Cluster Details view and configuring an existing Talos cluster is currently restricted to Portainer Admins. Environment Admins will get a forbidden error when attempting to do this. This only applies to Omni configuration, and does not affect authentication for any other functionality in the cluster.

#### Known issues with Kubernetes

* Displaying job executions of cron jobs are limited to 3.

### New in this release

* Added the ability to remove associated volumes when deleting a stack
* Improved the performance for edge:
  * Optimized the server polling handler
  * Optimized the snapshot diff for async
  * Optimized AddEnvironmentToEdgeGroups()
  * Made the async polling handler work concurrently in an optimistic way to allow for more parallelism
  * Optimized the async command creation to reduce DB lookups
  * Optimized the concurrent Edge Stack retrieval by the agent
  * Optimized the Edge Stack status update by the agent
* Fixed a goroutine leak in the Agent that would exhaust the resources over time
* Fixed Edge Stack status updates so that it doesn’t cause wrong counts
* Updated compose-unpacker so it doesn’t rely on the docker-compose binary
* Fixed data races:
  * GetPlatform()
  * Docker transport
  * Agent stack manager
  * Edge auto-onboarding
* Fixed potential logic problems related to edge environment configurations
* Fixed the async snapshot diff logic for Kubernetes environments
* Fixed the router for Kubernetes requests
* Fixed a problem that prevented the assignment of multiple edge groups to async agents on association
* Fixed a problem that prevented the association of async devices without groups
* Fixed a problem that would cause for the edge stack local filesystem path to not be retained when using GitOps edge configs
* Fixed the volume list retrieval and app template deployment when the environment snapshot doesn’t exist
* Standardized the lower case string comparison method
* Fixed a problem that prevented the update of edge stacks when using webhooks with async environments
* Added a new feature to integrate with Sidero Omni
* Added a feature behind a feature flag to disable automatic sync of the built-in Kubernetes roles
* Added a 30 minutes time interval to the OAuth session timeout options
* Added a new Kubernetes view for Jobs and Cron Jobs
* Fixed update create from file option order

### Deprecated and removed features

#### Deprecated features

None

#### Removed features

None

## Release 2.25.1

December 20, 2024

### Known issues

#### Known issues with Docker support

* Service pruning does not work with stacks using relative paths

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

### Resolved CVEs

* CVE-2024-45337 \[[BE-11511](https://linear.app/portainer/issue/BE-11511/cve-2024-45337)]

### Changes

* Fixed an issue where excessive warnings were logged if agents weren’t updated to match server version \[[BE-11498](https://linear.app/portainer/issue/BE-11498/snapshots-not-forming-for-edge-agents)]

## Release 2.21.5

December 20, 2024

### Resolved CVEs <a href="#resolved-cves" id="resolved-cves"></a>

* CVE-2024-45337

### Changes <a href="#changes" id="changes"></a>

* Fixed an issue that omitted copying the IP address in container port mapping when provided during the Edit/Duplicate operation for an existing container.
* Fixed an issue with images that included files failing to build.
* Fixed a resource leak that prevented the backup process from finishing under some specific circumstances.
* Optimized the space used by Git repositories.
* Fixed aggressive image pulling retry.
* Fixed an issue where LDAP users get duplicated in a Team for each login.

## Release 2.25.0

December 16, 2024

This is a [STS (Short Term Support) release](start/lifecycle.md#sts-versus-lts) that includes all the changes added up to and including the 2.24.1 patch release as well as various fixes aimed at enhancing the stability and scalability of Portainer. For more details on what is included from the 2.24 release, refer to the [2.24 release notes](release-notes.md#release-2.24.0).

### Known issues

#### **Known issues with Docker support**

* Service pruning does not work with stacks using relative paths

#### **Known issues with Podman support**

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

### New in this release

* Added the ability to prune services while updating Compose Edge Stacks
* Updated Compose to v2.31
* Optimized the HTTP request/response compressor to reduce allocations and improve performance
* Async Edge Agent: cleaned up executed commands to improve performance
* Reduced the total locking time for the backup process and improved the error messages
* Stopped preventing the server startup when `docker_config/config.json` file is corrupted
* Added the ability for users to specify Portainer agent and updater images from their private registry when creating a remote update or rollback schedule for agents
* Fixed a problem that prevented interaction with Swarm volumes
* Fixed a problem that prevented the GitOps edge configurations from working properly
* Fixed the missing IP binding of published ports when editing a container
* Enforced timeouts for offline environments when doing parallel edge deployments
* Fixed a resource leak that prevented the backup process from finishing under some specific circumstances
* Removed incorrect persistence of filters when interacting with Services and Stack pages
* Restored the remember functionality in the filtered stacks search results
* Enforced Edge Stack naming rules
* Fixed an issue with images that included files failing to build
* Ensured proper Edge Stack removal after a power interruption in the Agent
* Fixed an issue where Git stacks using sub-directories and environment files could not be edited
* Fixed an issue where an extra network is created when deploying a stack with only external networks defined
* Fixed an issue where the `env_file` field in Compose files were being ignored
* Fixed an issue where a stack that built an image that it then referenced would fail to deploy with a "no such image" error
* Ensured that the `PORTAINER_EDGE_ID` variable is properly exposed when using Edge Configurations
* Added a new feature called Download Support Bundle
* Added a new feature to enable/disable debug logging within the Portainer UI
* Added a new button in the Licenses Page to support renewal
* Fixed an issue where Helm status was not correctly shown for deployments
* Fixed an issue where the date picker was unusable for activity logs in the dark mode
* Fixed an issue where the namespace level access not being applied to teams
* Fixed an issue where edge stack fails to be deleted when K8s job is set with TTL
* Fixed an issue where LDAP users get duplicated in a Team for each login
* Improved kapa.ai landing page
* Migrated a handful of legacy Angular based Kubernetes pages to React

### Deprecated and removed features

#### Deprecated features

* `PUT /kubernetes/{id}/namespaces` API endpoint

#### Removed features

None

## Release 2.24.1

December 3, 2024

### Known issues

#### **Known issues with Docker support**

* Service pruning does not work with stacks using relative paths

#### **Known issues with Podman support**

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

### Changes

* Fixed an issue where Git stacks using subdirectories and environment files could not be edited.
* Fixed an issue where an extra network was being created when deploying a stack with only external networks defined.
* Fixed an issue where the `env_file` field in Compose files was being ignored.
* Fixed an issue where users were unable to pull images from private registries as expected.
* Fixed an issue where a stack that built an image that it then referenced would fail to deploy with a "no such image" error.
* Fixed an infinite recursion issue in an RBAC route when switching users and connecting to an agent endpoint.
* Fixed an issue that omitted copying the IP address in container port mapping when provided during the Edit/Duplicate operation for an existing container.
* Fixed an issue with images that included files failing to build.
* Fixed an issue where activity logs shown in the Portainer UI were encoded with base64.

## Release 2.24.0

November 20, 2024

This is a [STS (Short Term Support) release](start/lifecycle.md#sts-versus-lts) that includes all the changes added up to the 2.23 release and 2.21.4 LTS patch release, as well as various fixes aimed at enhancing the stability and scalability of Portainer. For more details on what is included from the 2.23 release, refer to the [2.23 release notes](release-notes.md#release-2.23.0).

### Known issues

**Known issues with Docker support**

* Service pruning does not work with stacks using relative paths

**Known issues with Podman support**

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful

### New in this release

* Bumped Go version to 1.23
* Improved the status tracking for Kubernetes Edge Stacks
* Rewrote the stack deployment code to remove the need for the docker-compose binary
* Clean-up and compact user activity DB on start-up
* Added the ability to prune services while deploying Compose stacks
* Added a retry period to Edge Stack deployments
* Fixed user authentication log sorting
* Defaulted to descending timestamp order in the user activity log
* Fixed user activity log sorting
* Fixed aggressive image pulling retry
* Relocated the GitOps TLS toggle so it’s harder to overlook
* Added timeouts to OAuth requests
* Fixed problem that prevented environment association in the waiting room
* Fixed a problem that prevented the Docker image exporting
* Improved the Kubernetes Cluster node view to display conditions
* Migrated more Angular based pages to React
* Fixed the following Kubernetes regressions:
  * Standard user can't get cluster scoped ingress controllers
  * CPU/Memory Limit & Reservation values not multiplied by replica count on "Applications running on this node" table
  * Application rollout restart isn’t functional

### Deprecated and removed features

#### Deprecated features

None

#### Removed features

None

## Release 2.21.4 <a href="#release-2.21.4" id="release-2.21.4"></a>

October 25, 2024

### Changes <a href="#changes" id="changes"></a>

* Ported client API negotiation changes to ensure LTS can be compatible with future Docker versions.
* Improved the Edge-related API error response by including environment ID and name.
* Added the display of the missing Edge stack deployment errors on the Edge stack environment status page.
* Fixed an issue that prevented the removal of older files when updating an Edge configuration.
* Fixed an issue that prevented consecutive updates of Swarm services from reloading the page.

## Release 2.23.0

October 16, 2024

This is a [STS (Short Term Support) release](start/lifecycle.md#sts-versus-lts) that includes all the changes added up to and including the 2.22.0 release, as well as various fixes aimed at enhancing the stability and scalability of Portainer. For more details on what is included from the 2.22 release, refer to the [2.22 release notes](release-notes.md#release-2.22.0).

### Known issues

#### Known issues with Docker support

* Image export is not functioning

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful
* Unable to create an image from a container

#### Known issues with Kubernetes support

* Service accounts, Cluster Roles/Bindings, Roles/Role Bindings) show system resources when toggle is off
* Standard user can't get cluster scoped ingress controllers
* CPU/Memory Limit & Reservation values not multiplied by replica count on "Applications running on this node" table
* Application rollout restart is not functioning

### New in this release

* Improved the Home page search speed
* Improved OAuth logging to help diagnose errors
* Increased the CRL request timeout in the Agent to 30s
* Moved the webhook deploying logic to the background to avoid timeouts
* Optimized the space used by Git repositories
* Improved the Edge-related API error response by including environment ID and name
* Fixed the removal of old files when doing an Edge Config update
* Added the display of the missing Edge stack deployment errors on the Edge stack environment status page
* Fixed the Pending status getting stuck for Edge stacks when re-associating environments
* Fixed issues with Kubernetes resources not showing information correctly
* Improved the overall experience for Kubernetes

### Deprecated and removed features

#### Deprecated features

None

#### Removed features

* **Platform and Architecture-Specific Images**:
  * We have removed image tags named for various architectures using the convention `<platform>-<arch>`. These images tags were deprecated in a previous release. This change ensures further standardization and consistency across our software distribution.

## Release 2.21.3 <a href="#release-2.21.3" id="release-2.21.3"></a>

October 8, 2024

### Changes <a href="#changes-1" id="changes-1"></a>

* Improved home page search performance, addressing slow response times in certain environments.
* Fixed an issue where the Edge admin role would be removed after login when authenticating via OAuth.
* Fixed an issue where the CRL (Certificate Revocation List) request timeout may be too short, causing potential connection issues.

## Release 2.22.0

October 3, 2024

This is a [STS (Short Term Support) release](start/lifecycle.md#sts-versus-lts) that includes all the changes added up to and including the 2.21.2 release, as well as various fixes aimed at enhancing the stability and scalability of Portainer. For more details on what is included from the 2.21 release, refer to the [2.21 release notes](release-notes.md#release-2.21.2).

### Breaking changes

As part of the changes on the Kubernetes experiences, some API operations for Kubernetes management may have changed slightly.

### Known issues

#### Known issues with Podman support

* Podman environments aren't supported by auto-onboarding script
* It's not possible to add Podman environments via socket, when running a Portainer server on Docker (and vice versa)
* Support for only CentOS 9, Podman 5 rootful
* Unable to create an image from a container

#### Known issues with Kubernetes management

* Applications deployed via helm chart are no longer grouped on the App list screen
* Service accounts, Cluster Roles/Bindings, Roles/Role Bindings) show system resources when toggle is off
* Standard user can't get cluster scoped ingress controllers
* Unused label incorrectly showing on used volumes, and Used by column is blank
* NaN value on Memory & CPU used bars on Node Details screen
* CPU/Memory Limit/Reservation values on **Applications running on this node** table rounding down
* Volumes created within Portainer are incorrectly labelled as External

### New in this release

* **Podman Support**:
  * Portainer now supports Podman. It can be installed on Podman and manage Podman environments. Initial support includes Podman 5.x running on CentOS environments.
* **ACI Enhancements**:
  * Enhancements to ACI management include support for GPUs, private IPs, persistence, and the ability to start, stop, and restart container instances, among other improvements.
* **Better Kubernetes Management Experience**:
  * The Kubernetes management experience has been overhauled by relocating most of the logic from the client to the server, improving client speed and responsiveness. This update also introduces the ability to manage all Kubernetes resources via a simplified, abstracted API.
* **Security Controls for Kubernetes**:
  * New security controls allow administrators to disable access to downloading Kubeconfig files and interacting with the Kubernetes shell for non-administrator users.
* **Edge Capabilities Improvements**:
  * Enhancements to the Edge features have resulted in a more stable, performant, and reliable experience when using Edge capabilities.
* **Stability Improvements**:
  * Various fixes have been applied to increase the overall stability of Portainer.
* **Scalability Enhancements**:
  * Adjustments have been made to improve Portainer's performance and reliability at scale, especially in larger environments.
* **Security**:
  * Critical and high-security vulnerabilities (CVEs) in dependencies shipped within the Portainer images have been addressed. Key components, such as the Docker client and kubectl, have been updated to ensure a secure environment.

### Deprecated and removed features

#### Deprecated features

* **Platform and Architecture-Specific Images**:
  * We are deprecating image tags named for various architectures using the convention `<platform>-<arch>`. This change ensures further standardization and consistency across our software distribution.

#### Removed features

* **Platform and Architecture-Specific Images**:
  * We are removing images named using the convention `<platform>-<arch>-<version>`. These images were deprecated in a previous release in favor of the newer convention `<version>-<platform>-<arch>`. This change ensures standardization and consistency across our software distribution.
* **Kompose Logic**:
  * All logic related to **Kompose** has been removed, following its deprecation in a previous version.
* **Nomad Support**:
  * All logic related to **Nomad** support has been removed after it was deprecated and subsequently removed from the client in version 2.20.

## Release 2.21.2

September 24, 2024

### Changes

* Updated Linode branding to align with the new “Akamai Connected Cloud”.
* Fixed an issue with stack deployment on Docker when using a .env file from a Git Repository and referencing it in the Compose file.

## Release 2.21.1

September 10, 2024

### Changes

* Fixed an issue where Portainer would crash when cloning a large Git repository
* Introduced a JWT revocation mechanism to revoke JWTs after logout
* Fixed an issue when re-creating a container on Docker 24
* Fixed an issue with stack deployment on Docker when using environment variables in the volumes section of the Compose file

## Release 2.21.0

August 27, 2024

This is our first Long-Term Support (LTS) release, which includes all the changes that have been added up to the 2.20.3 release, as well as various fixes aimed at enhancing the stability and scalability of Portainer.

### What’s Included

* **Changes from 2.20.x**:
  * This LTS release incorporates all the features, improvements, and bug fixes from the 2.20.x series of releases.
  * For detailed information about the changes included in the 2.20.x releases, please refer to the [2.20.x release notes](release-notes.md#release-2.20.0).

### New in this Release

* **Stability Improvements**: Various fixes have been applied to increase the overall stability of Portainer.
* **Scalability Enhancements**: Specific adjustments have been made to improve the usage of Portainer at scale, ensuring better performance and reliability in larger environments.
* **Security**: Critical and high security vulnerabilities (CVEs) associated with dependencies shipped within the Portainer images have been addressed. This includes updates to key components like the Docker client and kubectl to ensure a secure environment.

### Deprecated Capabilities and Features

* We’re deprecating the platform and architecture-specific images named using the convention `<platform>-<arch>-<version>` in favor of the newer convention `<version>-<platform>-<arch>`. This change ensures standardization and consistency across our software distribution. In the future, we’ll only build and publish images using the new tag convention.

## Release 2.20.3

May 21, 2024

This is an STS (Short-Term Support) release. Read more in our ["Portainer 2.20 STS" blog post](https://www.portainer.io/blog/portainer-2.20-release).

### Important Notice

On update to this Portainer version, stacks and edge stacks will have their containers restarted after updating them. This is caused by the use of Docker Compose 2.26.1, which requires this restart. Note: If you already updated to 2.20.0, 2.20.1 or 2.20.2 previously, stacks and edge stacks that DO NOT use relative paths may already have had their containers restarted on update of them, and you would not then see a restart again.

### Edge

* Resolved an issue where edge configuration files were not being backed up.
* Resolved an issue where device registration via the waiting room was extremely slow during large-scale edge deployment.
* Resolved an issue where users were unable to remove or update an edge configuration that was pending deployment on a device.

### Docker

* Resolved an issue introduced in 2.20.0 where stopped Docker containers were incorrectly shown with an Unused badge. [portainer/portainer#11797](https://github.com/portainer/portainer/issues/11797)

### Swarm

* Resolved an issue where the Edit Container page on Swarm environments was not loading properly. [portainer/portainer#11830](https://github.com/portainer/portainer/issues/11830)

### Kubernetes

* Resolved an issue introduced in 2.20.0 where, when a placement rule was created for a Kubernetes application, if it was not met for a node, then it would not show up in the expand rows of the Application Details Placement constraints/preferences table. [portainer/portainer#11826](https://github.com/portainer/portainer/issues/11826)
* Resolved an issue when creating a MicroK8s cluster where using a hyphen to specify an IP range had stopped working in 2.19.
* Resolved an issue where the "More resources" views in Kubernetes would redirect to the Dashboard upon refresh.
* Resolved an issue in the Kubernetes Applications List page where the namespace filter selection of a system namespace did not persist on refresh or revisit. [portainer/portainer#11798](https://github.com/portainer/portainer/issues/11798)
* Introduced a tooltip to the 'Rollback to previous configuration' button in the Kubernetes Application Details screen to explain how rollback works. [portainer/portainer#11804](https://github.com/portainer/portainer/issues/11804)
* Prevented a panic from occurring when mistakenly attempting to deploy a Kubernetes application and supplying a docker-compose.yaml instead of a Kubernetes manifest. [portainer/portainer#11796](https://github.com/portainer/portainer/issues/11796)

### MicroK8s

* Applied updates and ensured confirmed Kubernetes 1.30 support with creation of MicroK8s clusters.
* Introduced an offline mode for creation of a MicroK8s Kubernetes cluster on air-gapped nodes.

### Portainer

* Resolved an issue where pending actions to be run on environments could end up in a panic state. [portainer/portainer#11818](https://github.com/portainer/portainer/issues/11818)
* Resolved an issue where the subpath of an image tag was incorrectly truncated. [portainer/portainer#11831](https://github.com/portainer/portainer/issues/11831)
* Resolved an issue around excessive GitHub API Portainer version checking on page loads. [portainer/portainer#11795](https://github.com/portainer/portainer/issues/11795)
* Resolved an issue where loading a large number of volumes took an unreasonable amount of time [portainer/portainer#11829](https://github.com/portainer/portainer/issues/11829)
* Resolved an issue in the agent where removing an undeployed stack resulted in errors. [portainer/portainer#11828](https://github.com/portainer/portainer/issues/11828)
* Corrected the title wording and some UI styling in the Authentication Logs and Activity Logs screens. [portainer/portainer#11807](https://github.com/portainer/portainer/issues/11807)
* Resolved an issue with deploying of containers via Portainer running on Windows Server 2022, where an error regarding CAP\_AUDIT\_WRITE was occurring. [portainer/portainer#11805](https://github.com/portainer/portainer/issues/11805)

### API Changes

<details>

<summary>New endpoints: 1</summary>

* `POST /endpoints/edge/trust` Associate one or more Edge environments in the waiting room to environments

</details>

<details>

<summary>Deprecated endpoints: 1</summary>

* `POST /endpoints/{id}/edge/trust` Associate an Edge environment in the waiting room to an environment
  * Use `POST /endpoints/edge/trust` instead

</details>

## Release 2.20.2

May 1, 2024

This is an STS (Short-Term Support) release. Read more in our ["Portainer 2.20 STS" blog post](https://www.portainer.io/blog/portainer-2.20-release).

### Resolved CVEs

* Resolved CVE vulnerabilities for Windows images [portainer/portainer#11716](https://github.com/portainer/portainer/issues/11716)
* Updated kubectl to resolve CVEs. [portainer/portainer#11741](https://github.com/portainer/portainer/issues/11741)
* Resolved CVE vulnerabilities for docker binary [portainer/portainer#11717](https://github.com/portainer/portainer/issues/11717)
* Resolved CVE vulnerabilities for protobuf [portainer/portainer#11718](https://github.com/portainer/portainer/issues/11718)
* Resolved CVE vulnerabilities for crypto [portainer/portainer#11719](https://github.com/portainer/portainer/issues/11719)
* Updated [k8s.io/apiserver](http://k8s.io/apiserver) and Helm to resolve CVEs. [portainer/portainer#11740](https://github.com/portainer/portainer/issues/11740)
* Resolved CVE vulnerabilities for containerd
* Updated Docker client library to resolve CVEs. [portainer/portainer#11738](https://github.com/portainer/portainer/issues/11738)
* Resolved CVE vulnerabilities for otelgrpc
* Resolved CVE vulnerabilities for stdlib [portainer/portainer#11720](https://github.com/portainer/portainer/issues/11720)
* Resolved CVE-2024-29296 by creating uniform response time for login attempts. [portainer/portainer#11736](https://github.com/portainer/portainer/issues/11736)
* Resolved a CVE regarding data encryption. [portainer/portainer#11737](https://github.com/portainer/portainer/issues/11737)
* Updated Docker Compose to resolve CVEs. [portainer/portainer#11739](https://github.com/portainer/portainer/issues/11739)
* Updated OPA Gatekeeper for Pod security constraints feature in order to resolve CVEs.

### Edge

* Resolved an issue with the edge post initiation migration runner to ensure it runs migrations at the appropriate time, when connection between an edge environment and Portainer server has been established. [portainer/portainer#11733](https://github.com/portainer/portainer/issues/11733)

### Docker

* Resolved an issue that caused errors when users attempted to connect to their Docker environment via API using HTTPS [portainer/portainer#11721](https://github.com/portainer/portainer/issues/11721)
* Provided info text in the UI to clearly explain environment variables stack.env file usage when deploying Docker stacks via Git vs. other methods. [portainer/portainer#11732](https://github.com/portainer/portainer/issues/11732)

### Kubernetes

* Ensured confirmed support of vanilla Kubernetes 1.30 clusters. [portainer/portainer#11730](https://github.com/portainer/portainer/issues/11730)
* Fixed a bug with 2.20 migrating of Kubernetes secrets ownership to an improved model where the migration was not being flagged as complete.
* Resolved an issue with Kubernetes environments that have a significant number of services where the Dashboard services panel never completed loading and the loading spinner was indefinitely displayed. [portainer/portainer#11734](https://github.com/portainer/portainer/issues/11734)

### KaaS

* Ensured Kubernetes 1.29 is supported with Azure Kubernetes Service (AKS) provisioning of KaaS clusters.
* Ensured Kubernetes 1.29 is supported with Linode Kubernetes Engine (LKE) provisioning of KaaS clusters.

### Portainer

* Fixed an issue introduced in 2.20.0 where a user logged in using external SSO could no longer create a Portainer API access token. [portainer/portainer#11731](https://github.com/portainer/portainer/issues/11731)
* Resolved an issue where pending actions to be run on environments would still be considered for deleted environments (although not actually run). [portainer/portainer#11735](https://github.com/portainer/portainer/issues/11735)
* Resolved issue where containers that exited with code 0 were incorrectly marked as failed deployments [portainer/portainer#11724](https://github.com/portainer/portainer/issues/11724)
* Introduced an additional option to automatically detect the authentication style for OAuth [portainer/portainer#11725](https://github.com/portainer/portainer/issues/11725)

### API Changes

* Fixed the content type for responses from the API endpoint used for token generation [portainer/portainer#11723](https://github.com/portainer/portainer/issues/11723)

<details>

<summary>Modified endpoints: 4</summary>

* `PUT /settings` Update Portainer settings
  * Parameters
    * Added: `body.OAuthSettings.AuthStyle`
  * Return Type
    * Added: `OAuthSettings.AuthStyle`
* `GET /settings` Retrieve Portainer settings
  * Return Type
    * Added: `OAuthSettings.AuthStyle`
* `PUT /settings/default_registry` Update Portainer default registry settings
  * Return Type
    * Added: `OAuthSettings.AuthStyle`
* `POST /users/{id}/tokens` Generate an API key for a user
  * Return Type
    * Added: `apiKey`
    * Added: `rawAPIKey`

</details>

## Release 2.19.5

April 22, 2024

### Portainer

* Resolved CVE-2024-29296 by creating uniform response time for login attempts

## Release 2.20.1

April 5, 2024

This is an STS (Short-Term Support) release. Read more in our ["Portainer 2.20 STS" blog post](https://www.portainer.io/blog/portainer-2.20-release).

### Important Note Regarding Docker 26 Support

Please be aware that support for Docker 26 is provided on an "as-is" basis and is primarily driven by best-effort principles. Minimal regression testing has been conducted to ensure basic functionality. Users should proceed with caution and report any issues they encounter.

### Docker

* Resolved an issue where Docker 25/26 API changes affected container-related pages and image size display [portainer/portainer#11504](https://github.com/portainer/portainer/issues/11504)

### Kubernetes

* Resolved an issue where deploying GitOps edge stacks on a Kubernetes edge device resulted in error [portainer/portainer#11503](https://github.com/portainer/portainer/issues/11503)
* Resolved an issue where the secret owner migration process could lead to a deadlock, preventing the HTTP(S) server from starting. [portainer/portainer#11501](https://github.com/portainer/portainer/issues/11501)

### Portainer

* Fixed an issue where local stacks were being overwritten by orphaned stacks with the same name in the regular stack listing page [portainer/portainer#11502](https://github.com/portainer/portainer/issues/11502)

## Release 2.20.0

March 19, 2024

### Overview of changes

Introducing the new Portainer BE 2.20.0 release. This is an STS (Short-Term Support) release.

As you gear up for the transition to Portainer BE 2.20.0, our latest STS (Short-Term Support) installment, ensuring a smooth upgrade is key. We urge you to [back up your configurations](admin/settings/general.md#back-up-portainer) via the Portainer UI beforehand. This backup acts as your safety net, ensuring you can gracefully revert to the prior version or state if the new frontier proves too wild. Additionally, pore over the release notes for catching any compatibility issues, understanding deprecated functionalities, and identifying essential tweaks to your current setup. Your diligence will pave the way for a seamless update.

A Short-Term Support release can be considered as "bleeding-edge" as it will contain the latest features and functionality we've developed. The STS releases (including this one) will go through a significant amount of pre-release testing, but there may be changes that could cause regressions and features that might see further iterations. As such, if stability is a crucial concern for your setup we wouldn't recommend deploying STS releases on production environments.

Read more in our ["Portainer 2.20 STS" blog post](https://www.portainer.io/blog/portainer-2.20-release).

### Breaking changes

* Discontinued Nomad support in this release. Users won't be able to create new Nomad environments from the UI, and existing Nomad environments are hidden, ceasing their management through Portainer
* Introduced a requirement to specify the current user's password when adding an API token via the UI or the POST /users/{id}/tokens API endpoint.
* Fixed issue when deploying Docker stacks from Git-based custom templates where a user could edit the content via the web editor, when they should only have been able to deploy the content from Git.

### Deprecation notice

* DEPRECATED API endpoint `GET /kubernetes/{id}/namespaces/{namespace}/configuration`. Following Portainer 2.19 split of K8s ConfigMaps and Secrets to two UI tabs and K8s API proxy use, the original endpoint combining both resource types is marked deprecated.
* DEPRECATED API endpoint `GET+POST /endpoints/{id}/kubernetes/helm/repositories`, MOVED Helm UI option to Advanced Deployment/Create from Manifest screen + now allow users to delete their Helm repos. New endpoint `GET+POST /users/{id}/helm/repositories` added.

### Resolved CVEs

* Updated various packages to resolve CVEs. [portainer/portainer#9224](https://github.com/portainer/portainer/issues/9224)
* Resolved CVEs for Portainer Agent
* Resolved CVEs for Portainer CE and BE

### Edge

* Addressed CVEs affecting Nomad, enhancing security and stability
* Fixed an issue where edge stacks deployed with retry policy and failing to deploy would remain stuck indefinitely after 1 hour of retries
* Fixed issue where edge stacks with GitOps enabled, would stop polling after restarting the server.
* Fixed issue where confirmation modal was missing when user was trying to update edge stacks.
* Resolving an issue where newer versions of images were not being pulled from the registry as expected when re-pull option was turned on.
* Fixed issue where pre-pull image and retry deployment options were missing after edge stack was deployed
* Fixed an issue where clicking to filter ascending/descending by a column on the waiting room page did not result in any sorting.
* Fixed issue where admin users were unable to update a Git-based edge stack created by another user.
* Fixed an issue where, upon disabling the waiting room feature, existing devices in the waiting room are now automatically associated to prevent them from remaining unassociated
* Implemented a new "Edge Admin" role, enabling users to administer the edge compute feature without altering Portainer settings.
* Fixed issue where the "Retry deployment" toggle did not persist when editing an edge stack.
* Improved UX of making "GitOps Edge Configuration" stand independently, simplifying access and allowing users to effortlessly enable relative paths during configuration.
* Resolved an issue where the count of configurations pushed to edge devices was inaccurately displayed. We now prevent double counting and ensure accurate representation
* Updated app template version to 3.0, now supporting edge apps in templates.
* Corrected the incorrect icon style for edge groups in the UI
* Enhanced the tooltips in the auto onboarding page to provide clear instructions on how to use the "Edge ID" field. Users will now receive guidance on the specific command to run in the script for generating the edge ID
* Resolved an issue where the waiting room remained visible in the sidebar menu despite being disabled by the administrator. The waiting room now correctly hides when disabled.
* Simplified scheduler time settings by removing seconds, providing users with a more straightforward configuration experience.
* Fixed issue where searching for edge groups in the waiting room returned no results
* Fixed issue where non-trusted environments were incorrectly counted for static edge groups
* Implemented the ability for users to upload and manage edge configurations grouped by folders, allowing seamless deployment based on matching edge group names rather than individual devices.
* Resolved an issue by implementing timeouts for the agent during snapshot building, preventing it from getting stuck indefinitely or taking excessive time in unresponsive Docker daemon scenarios
* Fixed an issue where the Edge Agent was resetting EndpointId to 0 and polling global-key incorrectly when disconnected from Portainer server, even with disabled edge compute features
* Introduced Edge App Templates and Custom Templates to address the absence of app and custom templates for edge stacks in Portainer
* Fixed an issue where a dynamic edge group would erroneously create a stack even if no environment was present
* Decoupled the display of Portainer API server URL and tunnel server address from the Edge Compute feature toggle, ensuring clear visibility regardless of the Edge Compute setting, addressing potential user confusion.

### Swarm

* Resolved an issue with the Docker Swarm Service List screen where image up to date indicators were not always correct.
* Fixed issue where relative path volumes in Docker Swarm environments did not update when new commits were pushed to the upstream repository and the user clicked "Pull and redeploy" in stacks with GitOps updates enabled.
* Updated the documentation link for Swarm agent setup in the UI to ensure it directs users to the correct documentation.
* Updated the Quick Setup wizard to provide a more accurate message, eliminating misleading connection failure notifications when adding the local environment via Agent deployment.
* Resolved an issue where deleting a Docker Swarm agent stack caused continuous error messages in logs [portainer/portainer#7937](https://github.com/portainer/portainer/issues/7937)
* Resolved an issue where a Swarm stack failed to restart after being stopped when using private images. [portainer/portainer#8262](https://github.com/portainer/portainer/issues/8262)

### Docker

* Introduced the ability to trigger reload of image up to date indicators in the UI.
* Fixed issue where Docker Images List breaks when an image has no tags.
* Resolved inconsistencies between image up to date indicators of Docker Container List, Stack List and Stack Details screens.

### Kubernetes

* Introduced warning that Civo KaaS provisioning for a Kubernetes 1.27+ cluster on Extra Small node size may no longer complete as the compute resources are now too limited for required workloads.
* Ensured that, when enabling addons on a MicroK8s cluster during initial set-up of that cluster, any errors that arise are now shown in the UI.
* Ensured that, when enabling addons on a MicroK8s cluster post set-up of that cluster, any errors that arise are now shown in the UI.
* Disabled GKE functionality's Google API client telemetry.
* Updated the version of the kubectl client in the kubectl shell console. [portainer/portainer#11303](https://github.com/portainer/portainer/issues/11303)
* Fixed the stripping of labels from certain Kubernetes resources - Ingress, ConfigMap or Secret - when form-editing them. [portainer/portainer#11147](https://github.com/portainer/portainer/issues/11147)
* Resolved inconsistency in Kubernetes deployment behavior between standard and async agents regarding the 'Use namespace(s) specified from manifest' switch
* Fixed an issue where namespaces 'set to system' from within Portainer weren't being detected as system. [portainer/portainer#11146](https://github.com/portainer/portainer/issues/11146)
* Fixed 'Unable to determine which association to use to convert form' error when adding a service to a Kubernetes pod that had been deployed external to Portainer. [portainer/portainer#11136](https://github.com/portainer/portainer/issues/11136)
* Fixed an issue introduced in 2.19.0 where a Kubernetes application deployed from Git required re-entry of Git credentials when changing the deployment.
* Corrected a minor UI issue introduced in 2.19.0, where, on create of Kubernetes application, if the user scrolled down and clicked 'Add persisted folder' without populating name and image fields, the focus would jump up to the first empty required field. [portainer/portainer#11155](https://github.com/portainer/portainer/issues/11155)
* Fixed an issue introduced in 2.19 in the ConfigMaps and Secrets lists where a check was no longer made against them for deployments of type Pod and hence an 'Unused' badge in those instances was then not shown. [portainer/portainer#11145](https://github.com/portainer/portainer/issues/11145)
* Fixed a 'this.formValues.Services is undefined' error that was shown when editing a pod created via manifest. [portainer/portainer#11152](https://github.com/portainer/portainer/issues/11152)
* Resolved an issue where ConfigMaps and Secrets created via manifest were incorrectly shown with the 'External' badge. [portainer/portainer#11169](https://github.com/portainer/portainer/issues/11169)
* Fixed issues that occurred when creating a Kubernetes namespace after disabling cluster's over-commit setting, including "Value must be between 0 and -x." warning that was incorrectly shown.
* Introduced a per-user option to enable five-minute data caching for non-edge Kubernetes environments - to improve performance. [portainer/portainer#11118](https://github.com/portainer/portainer/issues/11118)
* Resolved an issue with deploying of an edge stack to a Kubernetes async device failing.
* Fixed the Kubernetes Application details screen not showing referenced resources for an app that had used 'envFrom:' in its manifest to load an entire ConfigMap or Secret as environment variables instead of referencing individual values via 'valueFrom:'. [portainer/portainer#11144](https://github.com/portainer/portainer/issues/11144)
* Introduced a setting to turn off the Stacks functionality within the Kubernetes side of Portainer. [portainer/portainer#11119](https://github.com/portainer/portainer/issues/11119)
* Renamed the Kubernetes Advanced Deployment screen to be 'Create from Manifest'. [portainer/portainer#11128](https://github.com/portainer/portainer/issues/11128)
* Corrected display of a very high 'CPU used' value in the Kubernetes Cluster details screen when micro-CPU units were being used. [portainer/portainer#11154](https://github.com/portainer/portainer/issues/11154)
* DEPRECATED API endpoint `GET+POST /endpoints/{id}/kubernetes/helm/repositories`, MOVED Helm UI option to Advanced Deployment/Create from Manifest screen + now allow users to delete their Helm repos. New endpoint `GET+POST /users/{id}/helm/repositories` added. [portainer/portainer#11127](https://github.com/portainer/portainer/issues/11127)
* Introduced an option to enforce admin-only viewing/editing of Kubernetes Secret contents in the UI (where the user did not create that Secret).
* Resolved issues that occurred around editing a Kubernetes application when a namespace had resource quotas set, where the application's (pre-edit) existing resource usage was not being taken into account. [portainer/portainer#11143](https://github.com/portainer/portainer/issues/11143)
* Introduced a change so that, on deletion of an ECR or other registry, any related Kubernetes registry secret will now be removed. Note that this type of secret is auto created when assigning a registry to a namespace in a Kubernetes environment. [portainer/portainer#11158](https://github.com/portainer/portainer/issues/11158)
* Migrated the Kubernetes Application Details screen's YAML, Events and Containers sections plus any of the screen's remaining code from Angular to React. [portainer/portainer#11121](https://github.com/portainer/portainer/issues/11121)
* Fixed an issue around the display of incorrect search results for Kubernetes applications that are exposed via an ingress. [portainer/portainer#11160](https://github.com/portainer/portainer/issues/11160)
* Corrected the Kubernetes Volume Details screen to show the Shared Access Policy of the Volume rather than (erroneously) of the StorageClass. [portainer/portainer#11163](https://github.com/portainer/portainer/issues/11163)
* Corrected the deploying of a Kubernetes Daemonset with shared storage so that RWX access is granted to the Persistent Volume Claim, as relevant. [portainer/portainer#11168](https://github.com/portainer/portainer/issues/11168)
* Migrated the Kubernetes Cluster Setup screen from Angular to React and improved loading of its elements. [portainer/portainer#11122](https://github.com/portainer/portainer/issues/11122)
* Introduced a change so that, on assigning a user access to a Kubernetes environment that is down, the access is enabled when the environment next connects. [portainer/portainer#11157](https://github.com/portainer/portainer/issues/11157)
* Fixed a console error that could arise in the Kubernetes Add/Edit Application screen when updating resource sliders. [portainer/portainer#11159](https://github.com/portainer/portainer/issues/11159)
* Resolved error shown on editing a Kubernetes namespace when the cluster's 'Allow resource over-commit' setting had been turned off where the namespace had originally been created when the cluster's setting was on.
* Corrected the labelling of the Stack field in the Kubernetes Advanced Deployment (now 'Create from Manifest') screen. Also clarified the labelling of Namespace and Name concepts. [portainer/portainer#11120](https://github.com/portainer/portainer/issues/11120)
* Introduced new screen for listing, searching and deleting Kubernetes Cluster Roles and their Bindings.
* Introduced new screen for listing, searching and deleting Kubernetes Roles and their Bindings.
* Updated the Ingress list screen to indicate system resources correctly. [portainer/portainer#11162](https://github.com/portainer/portainer/issues/11162)
* Fixed incorrect display of an error message when adding a Kubernetes secret under certain circumstances. [portainer/portainer#11156](https://github.com/portainer/portainer/issues/11156)
* Made changes to allow stopping of a replicated Kubernetes application by scaling it to zero instances. [portainer/portainer#11117](https://github.com/portainer/portainer/issues/11117)
* Introduced new screen for listing, searching and deleting Kubernetes Service Accounts.
* Migrated most of the components of the Kubernetes Create and Edit application screens from Angular to React. [portainer/portainer#11123](https://github.com/portainer/portainer/issues/11123)
* Migrated the Kubernetes Add Namespace screen from Angular to React. [portainer/portainer#11124](https://github.com/portainer/portainer/issues/11124)

### KaaS

* Ensured Kubernetes 1.28 is supported with Linode Kubernetes Engine (LKE) provisioning of KaaS clusters.
* Ensured Kubernetes 1.29 is supported with DigitalOcean Kubernetes (DOKS) provisioning of KaaS clusters.
* Applied updates and ensured Kubernetes 1.29 is supported with Amazon Elastic Kubernetes Service (EKS) provisioning of KaaS clusters.
* Ensured Kubernetes 1.28 is supported with Civo Kubernetes provisioning of KaaS clusters.
* Ensured Kubernetes 1.28 is supported with Google Kubernetes Engine (GKE) provisioning of KaaS clusters.
* Ensured Kubernetes 1.27 is supported with Civo Kubernetes provisioning of KaaS clusters.
* Ensured Kubernetes 1.27 is supported with Linode Kubernetes Engine (LKE) provisioning of KaaS clusters.
* Ensured Kubernetes 1.28 is supported with Azure Kubernetes Service (AKS) provisioning of KaaS clusters.
* Ensured Kubernetes 1.28 is supported with DigitalOcean Kubernetes (DOKS) provisioning of KaaS clusters.
* Applied updates and ensured Kubernetes 1.28 is supported with Amazon Elastic Kubernetes Service (EKS) provisioning of KaaS clusters.
* Corrected access to Add Shared Credentials screen to prevent standard users from navigating to it (although note that it was already correctly disallowing add or view of credentials).
* Removed the possibility of a race condition occurring on use of the eksctl binary for Amazon EKS KaaS cluster provisioning.
* Ensured confirmed support of vanilla Kubernetes 1.29 clusters. [portainer/portainer#11129](https://github.com/portainer/portainer/issues/11129)

### MicroK8s

* Applied updates and ensured confirmed Kubernetes 1.29 support with creation of MicroK8s clusters.
* Corrected the grammar of a MicroK8s version retrieval error message.
* Ensured confirmed Kubernetes 1.28 support with creation of MicroK8s clusters.
* Introduced the ability for admins to enable the mayastor addon (that has prerequisites) for a MicroK8s cluster, and for admins and environments admins to enable or disable the mayastor addon for a MicroK8s cluster, after is has been provisioned.
* Introduced the ability for admins to enable the minio addon (that has prerequisites) for a MicroK8s cluster, and for admins and environments admins to enable or disable the minio addon for a MicroK8s cluster, after is has been provisioned.
* Resolved a Portainer and MicroK8s issue where, on installing Portainer Agent, the microk8s status command incorrectly shows Portainer Server as enabled. Note, this is fixed in fresh MicroK8s 1.29 installs (and is unrelated to the Portainer version).

### Portainer

* Fixed an issue where the "Force HTTPS only" toggle in the SSL certificates section was not functioning as expected.
* Fixed an issue that caused local stacks to be overwritten by orphaned stacks with the same name on the regular stack listing page
* Added version path to in-app documentation links to support long-term support (LTS) vs. short-term support (STS) releases. [portainer/portainer#11375](https://github.com/portainer/portainer/issues/11375)
* Fixed issue where users could erroneously edit web editor content in Git-based custom templates.
* Improved logging of in-app Kubernetes CE to BE upgrade.
* Resolved an issue with restoring from backup where portainer\_data was stored on a network volume. [portainer/portainer#11150](https://github.com/portainer/portainer/issues/11150)
* Fixed web editor errors when selecting between templates with identical Mustache variables and default values.
* Added experimental feature (behind a feature flag) to stream Syslog-formatted user activity and authentication logs to an external Security Information and Event Management (SIEM) system.
* Fixed issue where Bitbucket commit links were broken due to incorrect URL formatting.
* Resolved 'Unable to download backup' error that sometimes occurred when initiating database backup if portainer\_data was sited on a network volume. [portainer/portainer#11153](https://github.com/portainer/portainer/issues/11153)
* Fixed an issue where a webhook error occurred during the redeployment of a stack created from a private Git repository with relative path enabled.
* Fixed an issue where the cursor would jump to the end of the field after entering a character while editing environment variables for a stack.
* Fixed issue where sorting images by tags in the Images view of a Docker/Swarm environment had no effect, ensuring that images are now sorted in tag order when clicking on the Tags column header.
* Fixed an issue where users were unable to edit the YAML provided by a selected Custom template when deploying a stack.
* Improved GitOps auto updates to prevent piling up when the deployment time exceeds the polling interval.
* Resolved an issue with the upgrade and rollback process where the database was being backed up to a name that the rollback was not expecting. [portainer/portainer#10751](https://github.com/portainer/portainer/issues/10751)
* Fixed an issue with the Log viewer where lines that only contained numerical values were not shown.
* Fixed a minor typo in the 'Back up Portainer' settings section. [portainer/portainer#11138](https://github.com/portainer/portainer/issues/11138)
* Fixed a UI issue in Backup settings where, on reopening, they would revert to the default view after saving as S3.
* Fixed an invalid commit link in the Stack details screen that could occur if the original copy/pasted Git URL of the stack was a GitHub repo URL with an extension of .git. [portainer/portainer#11140](https://github.com/portainer/portainer/issues/11140)
* Fixed an issue where triggering a non-admin container's webhook changed the permission to admin-only.
* Resolved repository reference display discrepancy on deployed Environment Stacks details page
* Fixed inconsistency in container counting between the environment tile on the home page and the containers tile on the environment's Dashboard.
* Introducing 'Auto-Complete' branch selection for Git repositories in stack creation
* Introduced a UI fix to show a 'disabled input' cursor on hover of a toggle that's disabled for change (similar to existing disabled fill-ins, etc.). [portainer/portainer#11165](https://github.com/portainer/portainer/issues/11165)
* Provided information text to notify users that the GPU feature supports only Nvidia graphics cards, addressing any potential confusion
* Changed the "Upgrade Licenses" button to "Buy more nodes" for accurate representation of the action, as it reflects the purchase of additional licenses for expanding the number of nodes.
* Resolved an issue in GitLab registry handling, ensuring that Portainer continues loading images seamlessly despite errors such as deleted repositories, preventing 401 errors from affecting the display.
* Discontinued Nomad support in this release. Users won't be able to create new Nomad environments from the UI, and existing Nomad environments are hidden, ceasing their management through Portainer
* Enhanced version details popup to display the current Git commit hash and specific server environment variables for improved transparency and troubleshooting.
* Resolved an issue where an invalid IP address caused an error when the PORT environment variable was used during stack deployment
* Fixed a minor UI issue with the Environment -> Manage access screen enabling the 'Create access' button even though no changes had been made. [portainer/portainer#11141](https://github.com/portainer/portainer/issues/11141)
* Fixed issue where editing stacks or edge stacks didn't display relative path information. We now ensure clarity on the mounting point used, despite users being unable to modify the relative path during the editing process
* Adjusted license check-in.
* Enlarged a too-small font used in the Web editor's search/replace feature. [portainer/portainer#11175](https://github.com/portainer/portainer/issues/11175)
* Improved authentication and activity logs exported content.
* Improved security by storing sensitive JWT tokens in a more secure manner, enhancing protection for user authentication in the local browser storage
* Implemented improvements to restrict access to specific environment group details
* Enhanced measures to prevent global admins from accessing each other's tokens through direct HTTP requests. This ensures data privacy and aligns with intended access levels in the User Interface.
* Fixed an issue where the "Save Settings" button remained disabled after changing Advanced Options for a Git stack
* Disabled ability to edit orphaned stacks, ensuring consistency and preventing unintended modifications from the UI.
* Fixed issue where sorting by the "Updated" column in the Stacks view of a Docker environment incorrectly sorted based on the "Created" column instead.
* Implemented displaying of the exit code for containers in the Portainer UI.
* Improved Portainer navigation so all submenus now have their top-level option moved down to be the first option within their submenu and they always open to that. Implemented several other small menu improvements. [portainer/portainer#11116](https://github.com/portainer/portainer/issues/11116)
* Fixed an issue where the client secret field appeared blank when editing an OAuth configuration under 'Settings - Authentication'.
* Improved the functionality around changing a linked environment's IP address so Portainer Server no longer needs restarting for the update to apply. [portainer/portainer#11151](https://github.com/portainer/portainer/issues/11151)
* Improved security by adding a dropdown to hide environment variables in the stack UI on the details page, preventing potential exposure of sensitive information in public or share environments.
* Resolved an issue where information was missing on the registry tag view due to certain registry servers not providing manifest v1 json
* Resolved an issue where hiding a container would incorrectly label the associated container image as Unused. We now ensure accurate representation and address potential user confusion and unintended image deletion.
* Introduced 'noindex' meta-tag to the Portainer login page to denote to search engines that the page should not be indexed and served in search results. [portainer/portainer#11164](https://github.com/portainer/portainer/issues/11164)
* Fixed a console error that occurred when resizing the browser window on the containers page, particularly during an active exec console session.
* Improved styling and layout of headings and sub-headings throughout the user interface to improve legibility and hierarchy within pages. [portainer/portainer#11166](https://github.com/portainer/portainer/issues/11166)
* Resolved an issue in Container Logs with the Wrap Lines toggle on, where the log display could be mangled and end up unreadable.
* Introduced success notification that was missing when adding a user to a team. [portainer/portainer#11170](https://github.com/portainer/portainer/issues/11170)
* Improved styling of toggles throughout the user interface to make it clearer whether they are on or off, both when they are enabled for change or disabled for change. [portainer/portainer#11167](https://github.com/portainer/portainer/issues/11167)
* Improved high contrast mode so that field borders, box selector text and expiry banners are easier to make out. [portainer/portainer#11173](https://github.com/portainer/portainer/issues/11173)
* Improved high contrast mode to introduce a border around modals and tooltips so they are easier to distinguish from the rest of the screen. [portainer/portainer#11174](https://github.com/portainer/portainer/issues/11174)
* Resolved an issue where adding an environment to a newly created group didn't move it from 'available environment' to 'associated environment'; this now functions correctly.
* Introduced support for input, copy and paste of extended Unicode characters in Docker container and Kubernetes kubectl shell consoles. [portainer/portainer#5780](https://github.com/portainer/portainer/issues/5780)

### Development

* Updated Chisel to version 1.9 to facilitate the upgrade of Golang to version 1.20 for improved performance and compatibility
* Updated the logging library to restore colored console logs from the Portainer binary, enhancing readability and improving visibility for users.

### API Docs

* Corrected Swagger API documentation for the Stack image status endpoint, which should be `/stacks/{id}/images_status` (rather than `/docker/{environmentId}/stacks/{id}/images_status`).
* Corrected Swagger API documentation for the `GET+POST /users/{id}/tokens` endpoint so the example response describes the digest format correctly as a string, rather than (erroneously) as a list of integers. [portainer/portainer#11172](https://github.com/portainer/portainer/issues/11172)
* Corrected Swagger API documentation for the Docker container, service and stack image status endpoints so they now include example responses and a status explanation.
* Corrected Swagger API documentation for various /cloud (KaaS) endpoints and around an edge generate key endpoint.
* Corrected Swagger API documentation for the `GET /edge_update_schedules` endpoint so it now describes the includeEdgeStacks parameter, and the `/edge_update_schedules/active` endpoint which is a POST request but was (erroneously) described as a GET request.
* Corrected Swagger API documentation which listed creation of custom template POST endpoints as `/custom_templates/file` (or repository or string), but should have listed them as `/custom_templates/create/file` (or repository or string). [portainer/portainer#11149](https://github.com/portainer/portainer/issues/11149)
* Corrected API endpoint GET /webhooks documentation to describe filters parameter as a JSON string. [portainer/portainer#11148](https://github.com/portainer/portainer/issues/11148)
* Resolved further Swagger API documentation problems including issues definition of `GET /edge_stacks/{id}/logs/{endpoint_id}/file`, `GET /kubernetes/{id}/max_resource_limits` and `GET /kubernetes/{id}/namespaces/{namespace}/role_bindings`. [portainer/portainer#11171](https://github.com/portainer/portainer/issues/11171)
* Fixed Swagger API documentation to accurately reflect the path where the 'environmentId' should be passed, addressing inconsistencies between the documentation and the actual implementation.
* Updated Swagger API documentation to ensure consistency in property naming conventions by using PascalCase instead of camelCase.
* Fixed Swagger API documentation issue where the kaas version and system version APIs erroneously shared the same swaggo ID.

### REST API Changes

* Introduced a requirement to specify the current user's password when adding an API token via the UI or the `POST /users/{id}/tokens` API endpoint. [portainer/portainer#11126](https://github.com/portainer/portainer/issues/11126)
* Enhanced the system version API endpoint's response to now include the Portainer version type, distinguishing between Community Edition and Business Edition.

<details>

<summary>Deprecated Endpoints: 8</summary>

* `POST /custom_templates/file` Create a custom template
* `POST /custom_templates/repository` Create a custom template
* `POST /custom_templates/string` Create a custom template
* `GET /docker/{environmentId}/stacks/{id}/images_status` Fetch image status for stack
* `POST /cloud/credentials/{id}/delete` delete a cloud credential by ID
* `PUT /edge_configurations` Update an Edge Configuration
* `GET /edge_update_schedules/active` Fetches the list of Active Edge Update Schedules
* `POST /kubernetes/{id}/namespaces/{namespace}` Create a kubernetes namespace

</details>

<details>

<summary>New Endpoints: 33</summary>

* `POST /custom_templates/create/file` Create a custom template
* `POST /custom_templates/create/repository` Create a custom template
* `POST /custom_templates/create/string` Create a custom template
* `POST /docker/{environmentId}/containers/image_status/clear` Clear container image status cache
* `GET /docker/{environmentId}/images` Fetch images
* `POST /docker/{environmentId}/services/image_status/clear` Clear service image status cache
* `GET /edge_stacks/{id}/logs/{endpoint_id}/file` Downloads the available logs for a given edge stack and endpoint
* `POST /edge_stacks/parse_registries` Parse registries from a stack file
* `GET /kubernetes/{id}/cluster_role_bindings` Get a list of cluster role bindings
* `POST /kubernetes/{id}/cluster_role_bindings/delete` Delete the provided cluster role bindings
* `GET /kubernetes/{id}/cluster_roles` Get a list of cluster roles
* `POST /kubernetes/{id}/cluster_roles/delete` Delete the provided cluster roles
* `GET /kubernetes/{id}/max_resource_limits` Get max unused CPU and memory limits of all nodes within k8s cluster
* `GET /kubernetes/{id}/namespaces/{namespace}/configuration` Get ConfigMaps and Secrets
* `GET /kubernetes/{id}/namespaces/{namespace}/role_bindings` Get a list of role bindings
* `GET /kubernetes/{id}/namespaces/{namespace}/roles` Get a list of roles
* `GET /kubernetes/{id}/namespaces/{namespace}/service_accounts` Get a list of service accounts
* `POST /kubernetes/{id}/role_bindings/delete` Delete the provided role bindings
* `POST /kubernetes/{id}/roles/delete` Delete the provided roles
* `POST /kubernetes/{id}/service_accounts/delete` Delete the provided service accounts
* `PUT /settings/default_registry` Update Portainer default registry settings
* `GET /stacks/{id}/images_status` Fetch image status for stack
* `POST /stacks/image_status/clear` Clear stack image status cache
* `DELETE /stacks/name/{name}` Remove Kubernetes stacks by name
* `POST /templates/{id}/file` Get a template's file
* `GET /users/{id}/helm/repositories` List a users helm repositories
* `POST /users/{id}/helm/repositories` Create a user helm repository
* `DELETE /users/{id}/helm/repositories/{repositoryID}` Delete a users helm repository
* `GET /users/me` Inspect the current user user
* `DELETE /cloud/credentials/{id}` Delete a cloud credential
* `PUT /edge_configurations/{id}` Update an Edge Configuration
* `POST /edge_update_schedules/active` Fetches the list of Active Edge Update Schedules
* `POST /kubernetes/{id}/namespaces` Create a kubernetes namespace

</details>

<details>

<summary>Modified Endpoints: 19</summary>

* `POST /auth` Authenticate
* `POST /auth/oauth/validate` Authenticate with OAuth
* `POST /cloud/{provider}/cluster` Provision a new KaaS cluster and create an environment
* `GET /cloud/{provider}/info` Get information about the provisioning options for a cloud provider.
* `GET /custom_templates` List available custom templates
* `POST /custom_templates` Create a custom template
* `PUT /custom_templates/{id}` Update a template
* `GET /custom_templates/{id}` Inspect a custom template
* `GET /docker/{environmentId}/containers/{containerId}/image_status` Fetch image status for container
* `GET /docker/{environmentId}/services/{serviceId}/image_status` Fetch image status for service
* `GET /edge_configurations` List available Edge Configurations
* `POST /edge_configurations` Create an Edge Configuration
* `GET /edge_configurations/{id}` Inspect an Edge configuration
* `GET /edge_groups` list EdgeGroups
* `GET /edge_jobs` Fetch EdgeJobs list
* `GET /edge_jobs/{id}` Inspect an EdgeJob
* `POST /edge_jobs/{id}` Update an EdgeJob
* `GET /edge_stacks` Fetches the list of EdgeStacks
* `POST /edge_stacks` Create an EdgeStack

</details>

## Release 2.19.4

December 6, 2023

### Swarm

* Resolved the inability to change the replica set for a swarm service, addressing errors related to invalid CredentialSpec (A refresh of your browser cache may be required) [portainer/portainer#10702](https://github.com/portainer/portainer/issues/10702)

## Release 2.19.3

November 22, 2023

### Portainer

* Resolved an issue where polling and webhook methods failed to update the Stack [portainer/portainer#10673](https://github.com/portainer/portainer/issues/10673)

## Release 2.19.2

November 13, 2023

### Breaking changes

* Deprecation notice of Nomad support in next minor release.

### Edge

* Fixed bug around Update and Rollback menu showing when Edge Compute feature is disabled.
* Resolved an issue where edge group details were missing from the update and rollback table.
* Resolved an issue where searching on the Update & Rollback page caused the screen to go blank
* Resolved an issue where users were unable to delete any failed remote update scheduler entries.
* Resolved an issue where edge stack rollback and pause updates remained stuck in the pending state
* Resolved an issue where the update scheduler would stay in a "pending" state indefinitely, even when some edge agents were already running the latest version in the target edge group.
* Added a deprecation notice to inform users about the upcoming removal of Nomad support in next minor release.

### Swarm

* Resolved an issue where the Docker service page could not load correctly when the deployment was created using the GMSA credential spec parameter. [portainer/portainer#10571](https://github.com/portainer/portainer/issues/10571)

### Kubernetes

* Introduced the ability for Helm chart repository searching and registry browsing to operate behind a forward proxy. [portainer/portainer#10432](https://github.com/portainer/portainer/issues/10432)

### Portainer

* Improved security around non-admin user environment information access. [portainer/portainer#10434](https://github.com/portainer/portainer/issues/10434)
* Fixed 'unable to upgrade' error that could potentially occur when upgrading from CE to BE.
* Resolved an issue where stacks that were initially deployed from a template could not be modified. [portainer/portainer#10563](https://github.com/portainer/portainer/issues/10563)
* Resolved an issue where users couldn't define a proxy for the agent and edge agent when their network relied on a proxy for internet access. [portainer/portainer#10564](https://github.com/portainer/portainer/issues/10564)
* Resolved an issue where pulling and redeploying Git stacks took longer than expected. [portainer/portainer#10565](https://github.com/portainer/portainer/issues/10565)
* Resolved an issue where stacks triggered from webhooks were marked as inactive status, even though they were running as expected [portainer/portainer#10567](https://github.com/portainer/portainer/issues/10567)
* Improved storage efficiency by retaining only one copy of Git repositories for versioning, preventing excessive disk usage.
* Fixed an issue where authentication failures occurred when editing stacks deployed from Git repositories created with version 2.19.0 or 2.19.1.
* Fixed an issue introduced in 2.19.0 when deploying from a custom template that was set up via API, where defined mustache variables are not always being prompted for.
* Resolved an issue where users could interact with a console even after logging out from another tab in the browser [portainer/portainer#10568](https://github.com/portainer/portainer/issues/10568)
* Resolved an issue where there was no warning for version mismatch between the server and edge agent, now UI clearly indicates matching server and edge agent versions are required for feature availability. [portainer/portainer#10569](https://github.com/portainer/portainer/issues/10569)
* Resolved an issue where containers were not deleted when users removed them from asynchronous environments by browsing snapshots.

### REST API Changes

* Improved security around non-admin users and their permissions. [portainer/portainer#10434](https://github.com/portainer/portainer/issues/10434)

<details>

<summary>New Endpoints: 1</summary>

* POST `/edge_update_schedules/{id}`

</details>

<details>

<summary>Modified Endpoints: 3</summary>

* POST `/auth/logout`
  * Description changed from '**Access policy**: authenticated' to '**Access policy**: public'
* POST `/edge_update_schedules`
  * Responses changed
    * New response: `200`
    * Deleted response: `204`
* GET `/edge_update_schedules/previous_versions`
  * New query param: `environmentIds`
  * Deleted query param: `skipScheduleID`

</details>

## Release 2.19.1

September 20, 2023

### Breaking changes

* Changes to API format and checking of some requests - See [REST API Changes](release-notes.md#rest-api-changes) below for more details.

### Edge

* Resolved an issue with snapshots between Edge Agent versions 2.18.2 and Portainer Server 2.19.0, which caused dropping of remote commands in async mode due to mismatches.
* Database migration for edge URLs now includes a check to verify if the edge feature is enabled. This fix ensures a more accurate and controlled upgrade process.
* Fixed an issue where the migration of Edge Tunnel URLs was broken when the Portainer API URL did not contain a port.
* We've improved the transparency of Edge Agent update scheduler and rollback statuses. Now, you'll have clear explanations for each status, simplifying monitoring and management.
* We've added a info notice to clarify that the option to update edge agent from a private registry is exclusively available in Edge Agent version 2.18.1 or newer.
* Fixed an issue where edge devices in the waiting room were incorrectly counted as part of the dynamic edge group.

### Kubernetes

* Fixed an issue introduced in 2.19.0 where standard and read-only users could no longer view node stats on a Kubernetes cluster.
* Fixed an issue introduced in 2.19.0 where the Kubernetes Create Application screen no longer showed in the bottom of page summary when a Deployment would be created.

### MicroK8s

* Fixed an issue introduced in 2.19.0 where MicroK8s cluster creation would fail if the SSH access used a passworded login and sudo access required the password.

### Portainer

* Fixed an issue where backup files were missing the Chisel private key. This could have disrupted communication between the Portainer server and agent after a restoration from backup. [portainer/portainer#10335](https://github.com/portainer/portainer/issues/10335)
* Improved the upgrade process for the Portainer server, upgrade process now halts on database migration errors, preventing database version mismatches for a more stable environment. [portainer/portainer#10336](https://github.com/portainer/portainer/issues/10336)
* Fixed an issue when chatbot integration was enabled globally, where a user who then set a chatbot key could not subsequently clear out their key to turn off the feature for themselves.
* Fixed an issue introduced in 2.19.0 when the chatbot integration feature was enabled for a user, where container logs did not display in the log viewer unless in full-screen mode.
* Fixed an issue where webhooks were failing when updating a stack deployed from a private Git repository.
* We've added a backup reminder for in-app updates, ensuring data safety during the update process.
* Resolved issue where failed stack status persists after incorrect compose from Git. Now auto-recovers with the next successful update.
* Fixed an issue where usernames and passwords were being stored along with Git stack configurations when Git credentials were used.
* Fixed an issue where using spaces in an Organizational Unit (OU) or Common Name (CN) name caused incorrect data to be displayed in the Active Directory configuration.
* Fixed an issue where toggles could be activated outside of their intended component area, potentially leading to inadvertent toggling. [portainer/portainer#10324](https://github.com/portainer/portainer/issues/10324)

### REST API Changes

* Fixed API endpoints that were broken in the 2.19.0 release, ensuring that they retain their previous functionality. [portainer/portainer#10337](https://github.com/portainer/portainer/issues/10337)
* Fixed an issue introduced in 2.19.0 when Kubernetes environment metrics API features were enabled, where these features would return an 'Unable to reach metrics API' error.
* Introduced new format around the change of a user's password via API. [portainer/portainer#10326](https://github.com/portainer/portainer/issues/10326)
* Updated the checking around change of a user via API. [portainer/portainer#10326](https://github.com/portainer/portainer/issues/10326)

## Release 2.19.0

August 31, 2023

### Breaking changes

* Introduced the ability for admins and environment admins to enable/disable community addons on a MicroK8s cluster created via Portainer. Note: On upgrade to this release, existing MicroK8s clusters created via Portainer are set to allow community addons.
* A number of components/views have been migrated from Angular to React.
* Helm, eksctl, and docker-compose have been updated to newer versions.
* Internal versioning on stacks feature has introduced file structure changes in 2.19.
* We have addressed an API issue in which an incorrect parameter was being used for API endpoint `/edge_groups`. Users relying on the HasEdgeGroup parameter should now use HasEdgeJob to achieve the intended functionality.
* Select API endpoints are broken and will be restored in the next release:- see [REST API changes](release-notes.md#rest-api-changes) for specific details.

### Resolved CVEs

* Updated the Docker Compose binary to v2.20.2, to resolve CVEs. [portainer/portainer#10099](https://github.com/portainer/portainer/issues/10099)
* Updated the Helm binary to v3.12.2, to resolve CVEs. [portainer/portainer#10100](https://github.com/portainer/portainer/issues/10100)
* Resolve identified CVEs.
* Updated various packages to resolve CVEs. [portainer/portainer#9224](https://github.com/portainer/portainer/issues/9224)
* Updated various packages in the agent, to resolve CVEs.

### Edge

* Fixed an issue where the edge agent was getting disconnected due to user updates to their remote update scheduler.
* Resolved an issue where users were unable to create a rollback and subsequently edit it from the scheduler.
* Introduced visual enhancement of dynamic progress bar for clearer edge stack status tracking. Get real-time deployment progress at a glance.
* Fixed an issue where deploying a large volume edge stack triggered a 'URI too large' error. [portainer/portainer#10128](https://github.com/portainer/portainer/issues/10128)
* Resolved an issue where edge devices were not fully shown in the waiting room when the total amount exceeded 100
* Introducing new statuses - 'Running', 'Deploying', and 'Partially running' - for increased transparency in edge stack monitoring.
* Introduced staggered deployment & rollback for edge stacks. Update in stages, reduce risks & revert failed updates seamlessly.
* Introduced internal versioning & Git commit ID as edge stack version. Clearer version tracking for Git-deployed stacks.
* Added support for relative paths in Git-deployed edge stacks.
* Resolved an issue where the 'change windows setting' option was shifting outside of the div when a user was using a smaller screen
* Fixed an API issue where the incorrect parameter HasEdgeGroup was being used instead of HasEdgeJob for endpoint /edge\_groups. Users relying on the HasEdgeGroup parameter should now use HasEdgeJob to achieve the intended functionality.
* Introducing the ability to use environment variables for edge stack.
* Introducing a new feature: [GitOps Edge Configurations](user/edge/stacks/add/#gitops-edge-configurations), which simplify edge device configurations with GitOps. Effortlessly manage settings via version-controlled Git repositories for enhanced configuration control.
* Introducing the latest commit ID display in edge stacks. Perfect for GitOps updates, this feature lets you easily track your running version. Stay informed and up-to-date effortlessly.
* Introduced ability to push per-device configurations effortlessly. Bundle settings in a zip package, Portainer matches and delivers to edge devices. Simplify management, enhance precision.
* Fixed an issue where the count of edge stack deployments was incorrect when dealing with asynchronous devices exceeding 100.
* Fixed an issue where the order of the list changed while logs were being retrieved, and where previously cleared logs were reappearing after retrieving logs for a different environment.
* Improved logging for edge agent when polling fails. This enhancement provides more informative and detailed logs when polling encounters failures, aiding in quicker identification and resolution of issues. [portainer/portainer#10143](https://github.com/portainer/portainer/issues/10143)
* Introduced a feature that empowers you to associate edge devices with newly selected or dynamically generated meta values. Enhance flexibility and precision in device management with this innovative addition.
* Introduced an informative enhancement to the waiting room experience. With the addition of the 'Last Check-In' field, users now have valuable insights into when edge devices last communicated with the Portainer server.
* Introduced ability to remove edge devices that you no longer want sitting in the waiting room. This feature empowers you with streamlined waiting room management, enabling you to maintain a dynamic and optimised edge environment.
* Resolved an issue where editing an existing scheduler caused an error due to a missing edge stack on a related endpoint.
* Resolved an issue where users were able to create schedulers with an empty edge group, which is no longer allowed to ensure proper functionality and avoid potential errors [portainer/portainer#10149](https://github.com/portainer/portainer/issues/10149)
* Resolved an issue with Portainer tunnel server address validation error during migration. This fix ensures that when migrating, tunnel server addresses are validated correctly.
* Fixed an issue where Edge groups were incorrectly marked as 'in use' after a scheduler was executed.
* Addressed an issue where snapshot information was not reliable when the environment was offline. This fix ensures that snapshot information is now accurately presented even when the environment is offline.
* Resolved an issue where the count for acknowledged edge stacks was dropping after deployment.
* Resolved an issue where the edge agent default poll frequency selector was not lining up correctly [portainer/portainer#10150](https://github.com/portainer/portainer/issues/10150)
* Resolved an issue where users were unable to create an edge group when there were no members present in that group. Edge groups can now be created without requiring initial members, offering greater flexibility in edge device and configuration management. [portainer/portainer#10153](https://github.com/portainer/portainer/issues/10153)
* Introduce an enhancement to our snapshot creation process for edge devices which streamlines the snapshot creation experience, providing users with a more efficient and user-friendly way to capture snapshots on edge devices. [portainer/portainer#10154](https://github.com/portainer/portainer/issues/10154)
* Introduced ability to seamlessly browse snapshots for your asynchronous environment and access detailed stack information.
* Fixed an issue where environment files were not functioning properly in Git deployments for edge stacks. [portainer/portainer#10171](https://github.com/portainer/portainer/issues/10171)
* Introduced webhooks for edge stack, you can now set up webhooks for your edge stacks, enabling automated polling for GitOps updates. [portainer/portainer#10178](https://github.com/portainer/portainer/issues/10178)

### Docker

* Addressed an issue where the Docker client was not utilizing version negotiation. [portainer/portainer#10125](https://github.com/portainer/portainer/issues/10125)
* Resolved an issue where the image name was displayed incorrectly when a user tried to duplicate or edit a container [portainer/portainer#10126](https://github.com/portainer/portainer/issues/10126)
* Fixed an issue in the API where sending files to a Docker endpoint resulted in a panic. [portainer/portainer#10129](https://github.com/portainer/portainer/issues/10129)
* Resolved an issue with Docker Proxy's performance, resulting in improved overall performance and responsiveness when using the Docker Proxy feature. [portainer/portainer#10131](https://github.com/portainer/portainer/issues/10131)
* Resolved an issue in the Docker Container List where searching by published ports was no longer working. [portainer/portainer#6656](https://github.com/portainer/portainer/issues/6656)
* Resolved an issue where '.' was not allowed in the image name (but should be) when building a Docker image via the UI. [portainer/portainer#8047](https://github.com/portainer/portainer/issues/8047)
* Resolved some minor UI issues in Docker Services-related screens. [portainer/portainer#10117](https://github.com/portainer/portainer/issues/10117)

### Swarm

* Fixed an issue in Docker Swarm version 24.0.0 where image tags were not being displayed. [portainer/portainer#10134](https://github.com/portainer/portainer/issues/10134)
* Resolved an issue where clicking into the details page of a Swarm stack would redirect users to the service section instead of the top of the page [portainer/portainer#10151](https://github.com/portainer/portainer/issues/10151)

### Kubernetes

* Resolved an issue around Operator role users not being able to perform rolling restart, redeploy and rollback to previous version for Deployment, DaemonSet and StatefulSet resources.
* Resolved an issue introduced in 2.18 that prevented the use of Amazon EKS provisioning of a Kubernetes as a Service (KaaS) cluster.
* Fixed a Kubernetes environment issue when restricting access to the default namespace, where any other namespace with a resource quota may have the resource reservations of its apps incorrectly calculated, preventing standard users from editing the apps.
* Amended the path for the eksctl binary (used by Amazon EKS KaaS cluster provisioning functionality) to a new expected location.
* Adjusted Kubernetes Cluster setup screen's ingress settings to be clearer and to give info on ingress defaults. [portainer/portainer#10101](https://github.com/portainer/portainer/issues/10101)
* Resolved an issue with Kubernetes ECR image pull where the secret token was not updating on manifest deployment. [portainer/portainer#10119](https://github.com/portainer/portainer/issues/10119)
* Resolved an issue on use of the 'Restrict Proc Mount Types' Kubernetes pod security constraint where the restriction was not being applied.
* Resolved an issue in the Kubernetes Advanced deployment screen, where a backend panic could occur when deploying some invalid YAML manifests.
* Updated the link to Portainer documentation (following docs reorganization) for Kubernetes Add Environment via kubeconfig Import.
* Resolved an issue where Node stats for a Google Kubernetes Engine (GKE) cluster gave an error 'unable to retrieve node metrics'.
* Migrated the Kubernetes Add/Edit Application screen's Services section from Angular to React. [portainer/portainer#9235](https://github.com/portainer/portainer/issues/9235)
* Reintroduced the ability to specify and use (via Add/Edit Application) ingress defaults (hostname and annotations). [portainer/portainer#10030](https://github.com/portainer/portainer/issues/10030)
* Reintroduced the ability to publish via ingress from the Add/Edit Application screen. [portainer/portainer#10103](https://github.com/portainer/portainer/issues/10103)
* Introduced the ability to force setting of a note when creating/editing a Kubernetes application (via form), so it can immediately be labelled with its intended use.
* Introduced correct redirecting of the user, following deployment of a Kubernetes manifest. Previously the user was always returned to the Applications List but will now arrive back at the screen from which they accessed the Advanced Deployment function. [portainer/portainer#10115](https://github.com/portainer/portainer/issues/10115)
* Migrated the Kubernetes Application Details screen's Summary and Details sections from Angular to React. [portainer/portainer#10102](https://github.com/portainer/portainer/issues/10102)
* Introduced a loading spinner to the Add/Edit ingress screen's ingress class dropdown, to indicate that available options are still being retrieved. [portainer/portainer#10000](https://github.com/portainer/portainer/issues/10000)
* Resolved an issue that was occurring on the exposing of Portainer over a subpath, where Kubernetes Cluster Setup and other screens failed to load and reported an error. [portainer/portainer#10112](https://github.com/portainer/portainer/issues/10112)
* Resolved an issue around limiting of Kubernetes pod security constraints updates.
* Split the Kubernetes ConfigMaps & Secrets functionality in order to provide better performance and a clearer user experience. We now have separate tabs in the list screen and separate add/edit functions. [portainer/portainer#9222](https://github.com/portainer/portainer/issues/9222)
* Introduced the ability to set annotations against Kubernetes Services, so they can be configured for service meshes and other tools.
* Resolved an issue with Kubernetes pages where a warning showed in the browser console ('findDOMNode is deprecated in StrictMode') when resource assignment was first toggled on for the namespace. [portainer/portainer#10111](https://github.com/portainer/portainer/issues/10111)
* Updated BE Kubernetes Add/Edit Ingress screen to allow use of NodePort or LoadBalancer service types (in addition to existing ClusterIP).
* Updated Kubernetes ConfigMaps & Secrets terminology that was previously shown as Configurations, so as to align more clearly with Kubernetes. [portainer/portainer#10025](https://github.com/portainer/portainer/issues/10025)
* Introduced the ability to specify a manifest to be auto deployed to a Kubernetes cluster when connecting or provisioning one. This allows the environment to be initialized with users, namespaces, secrets, etc., as required.
* In the Dashboard screen of Kubernetes environments, Ingresses and Services panels have now been introduced, providing a count of these resources and an easy means to click through and access their list screens. [portainer/portainer#9223](https://github.com/portainer/portainer/issues/9223)
* Introduced showing of the error that occurs when a Kubernetes deployment is prevented by any pod security constraints that have been enabled.
* Migrated Kubernetes Application console page from Angular to React. [portainer/portainer#9177](https://github.com/portainer/portainer/issues/9177)
* Resolved a Node details issue where nodes showed incorrect role of 'Worker' due to deprecated 'node-role.kubernetes.io/master' K8s label (now 'control-plane'). Also where MicroK8s cluster nodes were incorrectly identified (though not due to labels). [portainer/portainer#10104](https://github.com/portainer/portainer/issues/10104)

### KaaS

* Ensured Kubernetes 1.27 is supported with Google Kubernetes Engine (GKE) provisioning of KaaS clusters.
* Ensured Kubernetes 1.26 is supported with Google Kubernetes Engine (GKE) provisioning of KaaS clusters.
* Ensured Kubernetes 1.27 is supported with Azure Kubernetes Service (AKS) provisioning of KaaS clusters.
* Ensured Kubernetes 1.27 is supported with Digital Ocean Kubernetes (DOKS) provisioning of KaaS clusters.
* Ensured Kubernetes 1.26 is supported with Linode Kubernetes Engine (LKE) provisioning of KaaS clusters.
* Applied updates and ensured Kubernetes 1.27 is supported with Amazon Elastic Kubernetes Service (EKS) provisioning of KaaS clusters.

### MicroK8s

* Added Beta support for MicroK8s version 1.28 when creating and managing MicroK8s clusters. Note that 1.27 is still the default option for now, as only limited testing of 1.28 has been performed.
* Introduced the ability for admins to enable the nfs addon (that has prerequisites) for a MicroK8s cluster, and for admins and environments admins to enable or disable the nfs addon for a MicroK8s cluster, after is has been provisioned.
* Introduced the ability for admins to enable the openebs addon (that has prerequisites) for a MicroK8s cluster, and for admins and environments admins to enable or disable the openebs addon for a MicroK8s cluster, after is has been provisioned.
* Introduced the ability for admins and environment admins to retrieve a status report on each control plane node of a MicroK8s cluster.
* Introduced the ability for admins and environment admins to enable and disable addons that require arguments and generally specify arguments for addons for a MicroK8s cluster.
* Introduced the ability for admins and environment admins to connect via SSH console to nodes in a MicroK8s cluster.
* Introduced the ability for admins and environment admins to enable/disable community addons on a MicroK8s cluster created via Portainer. Note: On upgrade to this release, existing MicroK8s clusters created via Portainer are set to allow community addons.
* Introduced the ability for admins and environment admins to enable or disable addons for a MicroK8s cluster, after it has been provisioned.
* Introduced the ability for admins, when removing a MicroK8s environment, to also delete the cluster on the nodes, leaving them in a fresh state, ready to begin again.
* Introduced the ability for admins and environment admins to horizontally scale up or down a MicroK8s cluster (i.e. add or remove nodes), after it has been provisioned.
* Introduced the ability for admins and environment admins to upgrade the version of a MicroK8s cluster.
* Added support for MicroK8s version 1.27 when creating MicroK8s clusters and removed warnings in the UI around a Metrics Server issue with MicroK8s 1.25 and 1.26, now that they've been patched to resolve the issue.
* Fixed an issue in Environment and Cluster Details screens for a MicroK8s cluster that failed to provision via Portainer. In this scenario, the display of enabled addons no longer triggers (whereas, it would previously still attempt it, causing a problem).
* Added info text to Kubernetes MicroK8s functionality to inform that nodes must be internet routable and open on certain ports.

### Portainer

* Fixed an issue where a bad gateway response occurred when updating an environment with an empty URL. [portainer/portainer#10123](https://github.com/portainer/portainer/issues/10123)
* Resolved an issue where users were unable to deploy a stack when utilising an image from a private GitLab registry. [portainer/portainer#10124](https://github.com/portainer/portainer/issues/10124)
* To identify Portainer submenus more clearly, their sub-options are now indented. [portainer/portainer#9216](https://github.com/portainer/portainer/issues/9216)
* Added a link to the Portainer Assistant/Chatbot settings taking you to an explanatory blogpost.
* Fixed an issue where the Portainer Assistant/Chatbot icon could eclipse list table screens' pagination.
* Introducing a new feature that enhances version tracking and clarity for stacks deployed from Git repositories.
* Resolved an issue around orphaned environments being included in the total count of nodes.
* Renamed "Automatic updates" in Git deployment section to "GitOps Updates" to clarify the feature at first glance for users. Please note this is a name change only and no functionality has been altered. [portainer/portainer#10175](https://github.com/portainer/portainer/issues/10175)
* Resolved an issue with the App Templates screen, where a Kubernetes icon was incorrectly showing for Docker Swarm stacks. Also updated the Swagger API documentation to detail the existence of a 'Compose edge stack' App Template (numbered 4) type. [portainer/portainer#10028](https://github.com/portainer/portainer/issues/10028)
* Fixed an issue where saving Git credentials and subsequently redeploying a stack resulted in an error.
* Resolved a minor UI issue where warning icons were smaller in size in multi-line warning messages. [portainer/portainer#10118](https://github.com/portainer/portainer/issues/10118)
* Fixed an issue where standard users were unable to create Azure Container Instances (ACI) resources. [portainer/portainer#10152](https://github.com/portainer/portainer/issues/10152)
* Fixed an issue where line break HTML tags were showing in some pop-up dialogs instead of actual line breaks. [portainer/portainer#9226](https://github.com/portainer/portainer/issues/9226)
* Improved App Templates page with enhanced cursor icon and tile highlighting [portainer/portainer#10136](https://github.com/portainer/portainer/issues/10136)
* Improved rolling back to CE from a CE to BE migration, by providing better logging and performing a check that the db file exists. [portainer/portainer#9225](https://github.com/portainer/portainer/issues/9225)
* Fixed an issue where edge devices were incorrectly counted as nodes while in the waiting room. Now, waiting room devices are excluded from node count, ensuring accurate resource allocation and adherence to policy.
* Fixed an issue where the primary environment remained permanently down after restoring from backup. [portainer/portainer#10137](https://github.com/portainer/portainer/issues/10137)
* Introduced validation to prevent the use of invalid names when creating or editing Kubernetes or Docker Custom Templates. [portainer/portainer#10113](https://github.com/portainer/portainer/issues/10113)
* Fixed an issue where the 'Skip TLS Verification' option was not functioning properly for custom templates. [portainer/portainer#10138](https://github.com/portainer/portainer/issues/10138)
* Resolved a minor UI issue where multi-line text-tip and form-error icons were incorrectly vertically center-aligned rather than top-aligned. [portainer/portainer#10118](https://github.com/portainer/portainer/issues/10118)
* Fixed an issue where the hover interaction for the environment tile on the homepage was missing [portainer/portainer#10136](https://github.com/portainer/portainer/issues/10136)
* Fixed a security issue where usernames and passwords were displayed in responses. [portainer/portainer#10140](https://github.com/portainer/portainer/issues/10140)
* Improved error logging in libhttp to provide more useful context. [portainer/portainer#10142](https://github.com/portainer/portainer/issues/10142)
* Addressed an issue where TLS handshake error messages were being logged, which should only occur when using the DEBUG log level. [portainer/portainer#10144](https://github.com/portainer/portainer/issues/10144)
* Fixed an issue where using spaces in an Organizational Unit (OU) or Common Name (CN) name caused incorrect data to be displayed in the Active Directory configuration.
* Fixed an issue where Git deployment did not synchronize authentication status.
* Resolved an issue where unnecessary snapshots were being loaded on the home page, leading to improved loading times and a smoother user experience [portainer/portainer#10147](https://github.com/portainer/portainer/issues/10147)
* Resolved an issue where users were not being notified about the proper referencing of their uploaded .env files, requiring them to now utilize "stack.env" for appropriate referencing [portainer/portainer#10148](https://github.com/portainer/portainer/issues/10148)
* Introduced a 'copy to clipboard' button to web editors within the Portainer UI. [portainer/portainer#10116](https://github.com/portainer/portainer/issues/10116)
* Introduced the ability to manage time in seconds or milliseconds for container logs, expanding your time management options beyond seconds for more insightful troubleshooting. [portainer/portainer#10176](https://github.com/portainer/portainer/issues/10176)
* Resolved a logging issue with database migrations, where, if an error occurred causing a rollback to the pre-upgrade version of the database, that error was no longer output to the console. [portainer/portainer#10110](https://github.com/portainer/portainer/issues/10110)
* Provided icons for 'image up to date' indicators (in place of the previous colored circles) shown in Docker Stacks, Services and Containers list screens. This improves accessibility for color-blind users.
* Resolved an issue that prevented users from stopping stacks with invalid project names during their upgrade from versions 2.6 or 2.7 to 2.13, 2.14, 2.15, 2.16, and subsequent versions. [portainer/portainer#10163](https://github.com/portainer/portainer/issues/10163)
* Resolved an issue that prevented users from deleting stacks with invalid project names during their upgrade from versions 2.6 or 2.7 to 2.13, 2.14, 2.15, 2.16, and subsequent versions. [portainer/portainer#10164](https://github.com/portainer/portainer/issues/10164)
* Resolved an issue where users were unable to browse image tags in a private Sonatype registry.
* Resolved an issue where mouse clicks were not functioning within the "Display Users" section of Active Directory under authentication settings.
* Resolved an issue where users were encountering difficulties when attempting to push images using a service principal account on Azure Registry. [portainer/portainer#10155](https://github.com/portainer/portainer/issues/10155)
* Fixed an issue where delete confirmation modals were absent for edge stacks, Docker images, environment groups, and tags. [portainer/portainer#10156](https://github.com/portainer/portainer/issues/10156)
* Fixed an issue where the creation of manifest file paths slice was incorrect. [portainer/portainer#10170](https://github.com/portainer/portainer/issues/10170)
* Resolved a minor grammatical issue with a log line recorded when the Docker image up to date indicator check runs but there are no registries defined.
* Community contribution - The enhancement ensures that the response rewrite operation is properly wrapped with a valid status check, contributing to a more robust and reliable system behavior. [portainer/portainer#2705](https://github.com/portainer/portainer/issues/2705)
* Fixed an issue where enabling GPU support on existing containers resulted in errors. [portainer/portainer#10174](https://github.com/portainer/portainer/issues/10174)
* Addressed an issue where users were unable to update the TLS certificate for the Docker API environment. [portainer/portainer#10166](https://github.com/portainer/portainer/issues/10166)
* Resolved an issue where incorrect AWS ECR icon was used when creating registry [portainer/portainer#10162](https://github.com/portainer/portainer/issues/10162)
* Added a feature that allows users to update to the latest Portainer Business Edition version directly from within the app
* Improved the way ANSI escape codes are handled in logs. With this enhancement, logs will now provide clearer and more readable information by effectively stripping out ANSI escape codes.
* Fixed a user interface issue where only up to 100 groups were being displayed. [portainer/portainer#10160](https://github.com/portainer/portainer/issues/10160)
* Addressed an issue where using incorrect Azure registry credentials resulted in errors, even after updating with correct credentials, the issue persisted. [portainer/portainer#10159](https://github.com/portainer/portainer/issues/10159)
* Resolved an issue where custom templates created from Git were not being pulled again at deploy time. This improvement has also been extended to Kubernetes custom templates. [portainer/portainer#10157](https://github.com/portainer/portainer/issues/10157)

### Development

* Resolved an issue with new React version list screens where filter icons were not positioned next to the correct column heading but were abutting the next heading along. [portainer/portainer#10098](https://github.com/portainer/portainer/issues/10098)
* Applied changes to the helper-reset-password utility to prevent it being accidentally used with the Docker Desktop Extension version of Portainer (where it could break access to the Portainer instance). [portainer/portainer#10109](https://github.com/portainer/portainer/issues/10109)
* Replaced archived gorilla/securecookie library with just the function that we need extracted out. [portainer/portainer#10008](https://github.com/portainer/portainer/issues/10008)
* Transitioned Edge stack environments table to React, delivering a more dynamic user experience with modernized interface, improved performance, and interactive management. [portainer/portainer#10210](https://github.com/portainer/portainer/issues/10210)

### REST API Changes

* Corrected API method from 'GET' to 'POST' and path for generate edge key in Swagger API docs
* Documented 'excludeSnapshots' in Swagger API docs [portainer/portainer#10130](https://github.com/portainer/portainer/issues/10130)
* Documented webhook types in Swagger API docs [portainer/portainer#9121](https://github.com/portainer/portainer/issues/9121)
* Resolved a 2.0 validation error in our Swagger API documentation [portainer/portainer#10135](https://github.com/portainer/portainer/issues/10135)
* Corrected an error in our Swagger API documentation where 'EdgeTunnelServerAddress' was marked as required. It is now correctly marked as optional
* We have updated the response for /endpoint to correctly reference 'EdgeCheckinInterval' in line with the accurate API Swagger documentation [portainer/portainer#10139](https://github.com/portainer/portainer/issues/10139)
* Corrected missing type and 'file' to 'File' in Swagger API documentation for custom templates [portainer/portainer#10141](https://github.com/portainer/portainer/issues/10141)
* Added descriptions to the Swagger API documentation for Kubernetes API endpoints that were previously missing from the docs. [portainer/portainer#10106](https://github.com/portainer/portainer/issues/10106)
* Fixed an API issue where requests to create edge stacks with invalid deployment types were erroneously accepted [portainer/portainer#10168](https://github.com/portainer/portainer/issues/10168)
* Addressed an issue in the 'edgeStackCreate' API where sending an incorrect request resulted in a 500 error response instead of the expected 400 error. [portainer/portainer#10169](https://github.com/portainer/portainer/issues/10169)
* Fixed an issue in Swagger API documentation where 'endpointId' was incorrectly marked as optional. It is now correctly set as a required field [portainer/portainer#10173](https://github.com/portainer/portainer/issues/10173)
* Removed the incorrect documentation for the DELETE method on the license API, as it is not supported. Documented the correct way to perform the operation using the POST method on the license API in Swagger API documentation.
* Corrected Swagger API documentation for starting or stopping stacks [portainer/portainer#8001](https://github.com/portainer/portainer/issues/8001)
* Corrected 'ResourceId' and 'endpointId' as required instead of optional in Swagger API documentation for webhooks [portainer/portainer#9121](https://github.com/portainer/portainer/issues/9121)
* Fixed the Swagger API documentation to require 'endpointId' when updating a stack [portainer/portainer#10161](https://github.com/portainer/portainer/issues/10161)
* Corrected 'Endpoints' to be listed in alphabetical order in Swagger API docs [portainer/portainer#10158](https://github.com/portainer/portainer/issues/10158)

<details>

<summary>Broken endpoints: 10</summary>

* GET `/cloud/microk8s/addons`
* POST `/cloud/{provider}`
* GET `/cloudcredentials`
* POST `/cloudcredentials`
* PUT `/cloudcredentials`
* POST `/custom_templates`
* POST `/edge_jobs`
* POST `/edge_stacks`
* GET `/endpoints/{id}/edge/generate-key`
* POST `/stacks`

</details>

<details>

<summary>New endpoints: 70</summary>

* GET `/cloud/credentials`
* POST `/cloud/credentials`
* PUT `/cloud/credentials`
* GET `/cloud/endpoints/{endpointid}/nodes/nodestatus`
* GET `/cloud/endpoints/{environmentid}/addons`
* POST `/cloud/endpoints/{environmentid}/addons`
* POST `/cloud/endpoints/{environmentid}/nodes/add`
* POST `/cloud/endpoints/{environmentid}/nodes/remove`
* POST `/cloud/endpoints/{environmentid}/upgrade`
* GET `/cloud/endpoints/{environmentid}/version`
* POST `/cloud/testssh`
* POST `/custom_templates/file`
* POST `/custom_templates/repository`
* POST `/custom_templates/string`
* PUT `/custom_templates/{id}/git_fetch`
* GET `/edge_configurations`
* POST `/edge_configurations`
* PUT `/edge_configurations`
* DELETE `/edge_configurations/{id}`
* GET `/edge_configurations/{id}`
* GET `/edge_configurations/{id}/files`
* PUT `/edge_configurations/{id}/{state}`
* POST `/edge_jobs/create/file`
* POST `/edge_jobs/create/string`
* POST `/edge_stacks/create/file`
* POST `/edge_stacks/create/repository`
* POST `/edge_stacks/create/string`
* POST `/edge_stacks/webhooks/{webhookID}`
* PUT `/edge_stacks/{id}/git`
* GET `/edge_stacks/{id}/stagger/status`
* POST `/endpoints/edge/generate-key`
* PUT `/endpoints/relations`
* POST `/gitops/repo/file/preview`
* GET `/kubernetes/{endpointId}/opa`
* GET `/kubernetes/{id}/ingresscontrollers`
* PUT `/kubernetes/{id}/ingresscontrollers`
* POST `/kubernetes/{id}/ingresses/delete`
* GET `/kubernetes/{id}/metrics/nodes`
* GET `/kubernetes/{id}/metrics/nodes/{name}`
* GET `/kubernetes/{id}/metrics/pods/{namespace}`
* GET `/kubernetes/{id}/metrics/pods/{namespace}/{name}`
* GET `/kubernetes/{id}/namespaces`
* DELETE `/kubernetes/{id}/namespaces/{namespace}`
* GET `/kubernetes/{id}/namespaces/{namespace}`
* POST `/kubernetes/{id}/namespaces/{namespace}`
* PUT `/kubernetes/{id}/namespaces/{namespace}`
* GET `/kubernetes/{id}/namespaces/{namespace}/ingresscontrollers`
* PUT `/kubernetes/{id}/namespaces/{namespace}/ingresscontrollers`
* GET `/kubernetes/{id}/namespaces/{namespace}/ingresses`
* POST `/kubernetes/{id}/namespaces/{namespace}/ingresses`
* PUT `/kubernetes/{id}/namespaces/{namespace}/ingresses`
* GET `/kubernetes/{id}/namespaces/{namespace}/services`
* POST `/kubernetes/{id}/namespaces/{namespace}/services`
* PUT `/kubernetes/{id}/namespaces/{namespace}/services`
* PUT `/kubernetes/{id}/opa`
* POST `/kubernetes/{id}/services/delete`
* POST `/stacks/create/kubernetes/repository`
* POST `/stacks/create/kubernetes/string`
* POST `/stacks/create/kubernetes/url`
* POST `/stacks/create/standalone/file`
* POST `/stacks/create/standalone/repository`
* POST `/stacks/create/standalone/string`
* POST `/stacks/create/swarm/file`
* POST `/stacks/create/swarm/repository`
* POST `/stacks/create/swarm/string`
* POST `/system/update`
* POST `/webhooks/{id}`
* DELETE `/webhooks/{token}`
* PUT `/webhooks/{token}`
* GET `/websocket/microk8s-shell`

</details>

<details>

<summary>Modified endpoints: 56</summary>

* GET `/cloud/{provider}/info`
  * New path param: provider
  * Deleted query param: credentialId
* PUT `/custom_templates/{id}`
* GET `/docker/{environmentId}/containers/{containerID}/image_status`
  * New path param: containerId
  * New path param: environmentId
* GET `/docker/{environmentId}/services/{serviceID}/image_status`
  * New path param: environmentId
  * New path param: serviceId
* GET `/docker/{environmentId}/snapshot/containers/{containerId}`
  * New path param: containerId
* GET `/docker/{environmentId}/stacks/{id}/images_status`
  * New path param: environmentId
  * New path param: id
* PUT `/edge_stacks/{id}`
* GET `/edge_stacks/{id}/file`
  * New query param: commitHash
  * New query param: version
* PUT `/edge_stacks/{id}/status`
* DELETE `/edge_stacks/{id}/status/{endpoint_id}`
  * New path param: environmentId
  * Deprecated changed from false to true
* GET `/edge_update_schedules/previous_versions`
  * New query param: skipScheduleID
* DELETE `/edge_update_schedules/{id}`
  * New path param: id
* GET `/edge_update_schedules/{id}`
  * New path param: id
* GET `/endpoints`
  * New query param: edgeCheckInPassedSeconds
  * New query param: edgeStackStatus
  * New query param: excludeSnapshots
* POST `/endpoints`
* POST `/endpoints/edge/async`
  * Deleted path param: id
* DELETE `/endpoints/{id}`
  * Responses changed
    * New response: 403
* PUT `/endpoints/{id}`
* GET `/endpoints/{id}/edge/stacks/{stackId}`
  * New query param: version
* PUT `/endpoints/{id}/pools/{rpn}/access`
  * Description changed from 'update the access on the resource pool in the current environment **Access policy**: restricted' to 'update the access on the namespace in the current environment **Access policy**: restricted'
* POST `/fdo/configure/{guid}`
  * New path param: guid
* DELETE `/fdo/profiles/{id}`
  * New path param: id
* GET `/fdo/profiles/{id}`
  * New path param: id
* PUT `/fdo/profiles/{id}`
  * New path param: id
* POST `/fdo/profiles/{id}/duplicate`
  * New path param: id
* POST `/gitops/repo/files/search`
* GET `/kubernetes/config`
  * Description changed from 'Generates kubeconfig file enabling client communication with k8s api server **Access policy**: authenticated' to 'Generate a kubeconfig file enabling client communication with k8s api server **Access policy**: authenticated'
* PUT `/kubernetes/{endpointId}/opa`
  * New path param: environmentId
  * Deleted path param: id
* GET `/kubernetes/{id}/namespaces/{namespace}/applications`
  * New path param: namespace
  * Deleted query param: namespace
* GET `/kubernetes/{id}/opa`
  * Modified path param: id
    * Description changed from 'Environment(Endpoint) identifier' to 'Environment identifier'
* GET `/nomad/endpoints/{endpointID}/allocation/{id}/events`
  * New path param: environmentId
  * New path param: id
* GET `/nomad/endpoints/{endpointID}/allocation/{id}/logs`
  * New path param: environmentId
  * New path param: id
* GET `/nomad/endpoints/{endpointID}/dashboard`
  * New path param: environmentId
* GET `/nomad/endpoints/{endpointID}/jobs`
  * New path param: environmentId
* DELETE `/nomad/endpoints/{endpointID}/jobs/{id}`
  * New path param: environmentId
  * New path param: id
* GET `/nomad/endpoints/{endpointID}/leader`
  * New path param: environmentId
* POST `/open_amt/{id}/activate`
  * Modified path param: id
    * Description changed from 'Environment(Endpoint) identifier' to 'Environment identifier'
* POST `/open_amt/{id}/devices/{deviceId}/action`
  * New path param: deviceId
  * New path param: id
* POST `/open_amt/{id}/devices_features/{deviceId}`
  * New path param: deviceId
  * New path param: id
* GET `/open_amt/{id}/info`
  * New path param: id
* DELETE `/registries/{id}/ecr/repositories/{repositoryName}/tags`
  * New path param: repositoryName
* PUT `/settings`
* PUT `/ssl`
* POST `/stacks/webhooks/{webhookID}`
* DELETE `/stacks/{id}`
  * Modified query param: endpointId
    * Description changed from 'Environment(Endpoint) identifier used to remove an external stack (required when external is set to true)' to 'Environment identifier'
    * Required changed from false to true
* PUT `/stacks/{id}`
  * Modified query param: endpointId
    * Description changed from 'Stacks created before version 1.18.0 might not have an associated environment(endpoint) identifier. Use this optional parameter to set the environment(endpoint) identifier used by the stack.' to 'Environment identifier'
    * Required changed from false to true
* PUT `/stacks/{id}/associate`
  * Modified query param: endpointId
    * Description changed from 'Stacks created before version 1.18.0 might not have an associated environment(endpoint) identifier. Use this optional parameter to set the environment(endpoint) identifier used by the stack.' to 'Environment identifier'
* GET `/stacks/{id}/file`
  * New query param: commitHash
  * New query param: version
* POST `/stacks/{id}/start`
  * New query param: endpointId
* POST `/stacks/{id}/stop`
  * New query param: endpointId
* POST `/tags`
* GET `/webhooks`
  * Modified query param: EndpointID
    * Required changed from false to true
  * Modified query param: ResourceID
    * Required changed from false to true
* POST `/webhooks`
* PUT `/webhooks/{id}`
  * New path param: id
* PUT `/webhooks/{id}/reassign`
  * New path param: id
* POST `/webhooks/{token}`
  * Modified path param: token

</details>

## Release 2.18.4

July 7, 2023

This release includes an experimental ChatGPT integration. Although it promises exciting possibilities, it's in the early stages of development. We recommend its use for testing and development, and urge caution in production environments. We greatly appreciate your feedback and understanding during this phase. [portainer/portainer#9116](https://github.com/portainer/portainer/issues/9116)

### Resolved CVEs

<details>

<summary>Portainer dependencies</summary>

* CVE-2023-28840 [portainer/portainer#9058](https://github.com/portainer/portainer/issues/9058)

</details>

### Docker

* Upgraded Docker Compose version to v2.17.2 for Portainer Agent. [portainer/portainer#9095](https://github.com/portainer/portainer/issues/9095)
* Resolve a problem building Portainer due to an issue with v1.53.0 of golangci-lint. [portainer/portainer#9057](https://github.com/portainer/portainer/issues/9057)

### Swarm

* Resolved an issue where users were unable to migrate or duplicate their swarm stack. [portainer/portainer#9097](https://github.com/portainer/portainer/issues/9097)

### Portainer

* Resolved an issue where the static IP addresses in a macvlan were unexpectedly changed. [portainer/portainer#9101](https://github.com/portainer/portainer/issues/9101)
* Enhanced the user experience of the 'Skip TLS Verification' feature by adding a confirmation modal. [portainer/portainer#9098](https://github.com/portainer/portainer/issues/9098)
* Resolved an issue where recreate containers fail when it has a shared and external volumes. [portainer/portainer#9102](https://github.com/portainer/portainer/issues/9102)
* Fixed issue where registry credential does not sync between registry configuration page and registry details page.
* Fixed an issue around prompting for a new license.
* Improved the way node count shows for trial licenses.
* Resolved an issue where update or rollback was only executed when connection was re-established.
* Introduced a change to allow removal of all Portainer licenses.
* Fixed an issue where a warning banner was not always showing in the Homepage or Licenses page when licenses were close to expiring.

### REST API Changes

* Resolved an issue where the response from the API was inconsistent when querying all endpoints and a specific endpoint. [portainer/portainer#9096](https://github.com/portainer/portainer/issues/9096)
* Corrected 'container' to 'containers' in Swagger API docs (Business Edition).

## Release 2.18.3

May 22, 2023

In this release, we introduce an experimental ChatGPT integration. Although it promises exciting possibilities, it's in the early stages of development. We recommend its use for testing and development, and urge caution in production environments. We greatly appreciate your feedback and understanding during this phase.

### Edge

* Fixed issue preventing configuration of Portainer authentication settings with an alternative mTLS certificate
* Resolved issue causing edge agent to skip command processing during full snapshot resend

### Kubernetes

* Restored options and wording in the Kubernetes Advanced deployment screen's Automatic updates section, following regression from changes in 2.17. ([portainer/portainer#8950](https://github.com/portainer/portainer/issues/8950))

### Docker

* Resolved issue preventing correct display of network details when containers are running on an unexpected Docker swarm node. ([portainer/portainer#8981](https://github.com/portainer/portainer/issues/8981))

### Portainer

* Introduced ChatGPT integration as an experimental feature, currently not recommended for production environment use
* Fixed issue preventing LDAP server from creating a connection when using TLS 1.2. ([portainer/portainer#8980](https://github.com/portainer/portainer/issues/8980))
* Implemented minor UI changes to clarify existing experimental and beta features, ensuring accurate icon and wording display. ([portainer/portainer#8951](https://github.com/portainer/portainer/issues/8951))
* Corrected an issue causing the polling indicator to float incorrectly in UI when pulling Git repo list on the stack creation page. ([portainer/portainer#8982](https://github.com/portainer/portainer/issues/8982))
* Resolved syntax styling display issue in web editor. ([portainer/portainer#8984](https://github.com/portainer/portainer/issues/8984))
* Improved button color contrast in web editor. ([portainer/portainer#8985](https://github.com/portainer/portainer/issues/8985))
* Fixed visual hierarchy in web editor selection behavior. ([portainer/portainer#8986](https://github.com/portainer/portainer/issues/8986))

### REST API Changes

* Corrected 'team' to 'teams' in Swagger API docs. ([portainer/portainer#8983](https://github.com/portainer/portainer/issues/8983))

## Release 2.18.2

May 1, 2023

### Upgrade notice

* Users upgrading from 2.16.x should note that a bug was introduced then which prevented enforcing of TLS verifications. This has now been fixed but, in circumstances where certificates were not set up correctly and appeared to work due to the bug, you may now need to resolve the certificate issue or deliberately set the new ‘Skip verification’ toggle.

### Edge

* Fixed issue where users were unable to update their Edge Agent to the latest version because the corresponding option was not available when creating a scheduled update

### Kubernetes

* Increased potential success rate of updating Portainer with larger databases by changing Kubernetes manifest and Helm chart for Portainer to have `initialDelaySeconds` of 45 (sec) and `failureThreshold` of 3. [portainer/portainer#8860](https://github.com/portainer/portainer/issues/8860)

### Docker

* Fixed issue where users were unable to pull the latest image from the image details page [portainer/portainer#8847](https://github.com/portainer/portainer/issues/8847)

### Portainer

* Fixed issue where the option to skip TLS verification was missing when editing a stack created from git. Additionally, to adhere to security best practices, the option’s default value has been corrected to be set to off during migration [portainer/portainer#8853](https://github.com/portainer/portainer/issues/8853)
* Fixed issue where TLS verification was being skipped when creating / editing stacks created from git in version 2.16.x [portainer/portainer#8853](https://github.com/portainer/portainer/issues/8853)
* Fixed issue where the port number in the displayed webhook link was incorrect when Portainer was running behind a reverse proxy
* Resolved an issue with the updated web editor component, where it was not loading long YAML files correctly [portainer/portainer#8848](https://github.com/portainer/portainer/issues/8848)

## Release 2.18.1

April 18, 2023

Please note 2.18.0 is not publicly available. This release is 2.18.1 and is our next GA release since "2.17.x". This was done due to the need to provide an upgradeable preview image to a customer.

### Breaking changes

* For breaking changes in the API, please see the [REST API changes](release-notes.md#rest-api-changes) section.
* The Kompose functionality in Kubernetes has been removed since 2.17.0. Compose yaml can no longer be deployed on Kubernetes.
* Moved edge devices to the homepage view and removed edge devices menu option under edge compute.
* Add devices button is replaced with new UX in environment wizard.

### Resolved CVEs

<details>

<summary>Portainer dependencies</summary>

* SNYK-JS-BOOTBOX-174704
* SNYK-JS-FASTJSONPATCH-3182961
* SNYK-JS-MINIMATCH-3050818
* SNYK-JS-SANITIZEHTML-2957526
* SNYK-JS-XMLDOMXMLDOM-3042243
* SNYK-JS-XMLDOMXMLDOM-3092934
* CVE-2022-23471
* CVE-2021-41092
* CVE-2022-41717
* CVE-2022-32149
* CVE-2022-27664
* SNYK-GOLANG-GOLANGORGXNETHTTP2-3160322

</details>

<details>

<summary>Agent dependencies</summary>

* CVE-2022-41717
* SNYK-GOLANG-GOLANGORGXNETHTTP2-3160322

</details>

### Upgrade notice

* Since release 2.17.x we have added the ability to upgrade Edge Agents from Portainer when running on Docker Standalone / Docker Swarm / Nomad. Before using this feature we strongly advise to test this on a non-production environment first and have an alternative method available to connect to the Edge Device.
* Any clusters connected to Portainer of version 1.23 Kubernetes and above will have their Pod Security Policies (if they have any and are using the pod security constraints feature) updated to the Pod Security Standards

### Edge

* Introduced a retry policy for edge stack deployment to improve success rate
* Fixed issue where browse snapshot button was clickable for Kubernetes and Nomad edge agents in async mode
* Fixed issue where upgrading edge agent from ECR private registry using certificates failed
* Fixed issue when browsing async edge agents before first snapshot is received.
* Provide feature flag for FDO feature to be shown in UI [portainer/portainer#8696](https://github.com/portainer/portainer/issues/8696)
* Fixed issue when browsing non-existent async agent snapshot cause backend panic
* Fixed issue for remote update schedules error incorrectly displaying for non admin users
* Fixed the issue where the edge stack is not removed from edge agent when it has been deleted while edge agent is offline
* Fixed issue where live connect button is clickable for async environment when it shouldn't be [portainer/portainer#8697](https://github.com/portainer/portainer/issues/8697)
* Fixed issue where edge agent panics with malformed edge key
* Introduced ability to view container's environment variable when browsing snapshot
* Removed "Add Edge devices" from Edge Compute and introduced to Environment wizard by renaming Edge Agent to Edge Agent Standard and introduced Edge Agent Async UI options [portainer/portainer#8783](https://github.com/portainer/portainer/issues/8783)
* Fixed an issue where "copy token" button was missing from edge agent environment wizard [portainer/portainer#8554](https://github.com/portainer/portainer/issues/8554)
* Introduced remote updating edge agent from a private registry for docker standalone environment
* Introduced ability to assign group, edge groups and tags to edge environment when using AEEC script
* Fixed issue where live connect button is clickable for async environment when it shouldn't be [portainer/portainer#8697](https://github.com/portainer/portainer/issues/8697)
* Fixed issue where edge job logs was not retrieved correctly when edge groups contain async devices
* Changed default value for async check-in intervals from disabled to 1 minute to improve success rate of initial edge agent connection
* Renamed AEEC to "Auto onboarding" for better user understanding

### Kubernetes

* Introduced a new feature to allow creating of a MicroK8s Kubernetes cluster on existing machines.
* Improved performance of Kubernetes screens by adjusting rate limiting of Kubernetes go client. [portainer/portainer#8682](https://github.com/portainer/portainer/issues/8682)
* Fixed an issue when provisioning a Civo Kubernetes cluster with the Kubernetes version left as the latest, due to Civo introducing Talos as a new Kubernetes cluster type (instead of K3s on Alpine) which then only applied to the latest Kubernetes version.
* Improved Kubernetes Applications page performance by introducing a namespace filter. [portainer/portainer#8637](https://github.com/portainer/portainer/issues/8637)
* Improved Kubernetes Dashboard page performance. [portainer/portainer#8635](https://github.com/portainer/portainer/issues/8635)
* Improved the load time of various Kubernetes pages by removing existing API calls that retrieve namespace resource quota information, where they are not needed. [portainer/portainer#8571](https://github.com/portainer/portainer/issues/8571)
* Introduced the ability to set annotations against various different Kubernetes objects via the existing form pages.
* Introduced a new Services screen in Kubernetes environments to improve the visibility of all services that may exist in a cluster, and enable removing where they've inadvertently been left behind after manual removal of applications/deployments. [portainer/portainer#8613](https://github.com/portainer/portainer/issues/8613)
* Introduced the ability to upload an internal SSL/TLS certificate which can then be used to access a Helm repository hosted on a private server.
* Updated the pod security constraints feature to use newer OPA Gatekeeper 2.9 and moved the feature away from using Pod Security Policy resources with Kubernetes clusters of 1.23 and above (as they are now removed in Kubernetes 1.25 and above).
* Added migration to ensure existing pod security constraints work on environments with new Pod Security Standards of updated OPA Gatekeeper 2.9. This includes migrating edge environments on post-upgrade connect that may occur on clicking into via Homepage.
* Resolved an issue where pod security constraints were not being enforced (since 2.16).

### Docker

* Fixed issue where users are not able to re-create container with multiple networks
* Fixed issue with relative path not working when private registry is used, due to private registry credentials not passing to unpacker
* Resolved an issue where default storage detection logic that runs on Kubernetes environment connection was incorrectly running on Docker environment connection, and was therefore causing an error to be output to the logs (but was otherwise benign). [portainer/portainer#8606](https://github.com/portainer/portainer/issues/8606)
* Improved the existing UI around GPU support for Docker Standalone environments, introduced an overall toggle to turn this on or off and generally improved performance in Docker Containers and Stacks screens where GPU columns may show. [portainer/portainer#8646](https://github.com/portainer/portainer/issues/8646)
* Defaulted the image up to date indicator to on for new Docker environments added, or on upgrade from CE to BE for all Docker environments (now that caching and Ajax load performance improvements have been applied to this feature).
* Fixed an issue where stack name validation was missing, causing deployments to fail [portainer/portainer#8629](https://github.com/portainer/portainer/issues/8629)

### Nomad

* Fixed issue where Nomad Edge Agent install script causes error when using environment variables
* Introduced ability to upgrade edge agent in Nomad environment from within portainer UI

### Portainer

* Fixed issue where container log not showing when logs contain NULL value
* Added form validation for S3 compatible host field
* Resolved a minor UI issue with the Container details page's container health panel alignment and content label wrapping. [portainer/portainer#8636](https://github.com/portainer/portainer/issues/8636)
* Fixed a typo in the placeholder text for the access control component's Authorized users dropdown where it said 'teams' but should have said 'users'. [portainer/portainer#8565](https://github.com/portainer/portainer/issues/8565)
* Fixed issue where stack can not be deleted if relative path is removed from the mount point
* Fixed issue where logs in JSON format displayed incorrectly in log viewer [portainer/portainer#8787](https://github.com/portainer/portainer/issues/8787)
* Resolved an issue with slow performance of certain actions (such as bulk removing of unused container volumes or adding of Kubernetes ingresses) when a user has a long list of notifications (shown via the bell icon in the page header). [portainer/portainer#8604](https://github.com/portainer/portainer/issues/8604)
* Fixed issue where you can not connect or configure Azure private registry from Portainer while registry is empty
* Added release testing of ARM32 architecture for Portainer Agent
* Resolved an issue that occurred when updating user preferences. [portainer/portainer#8570](https://github.com/portainer/portainer/issues/8570)
* Introduced UI mechanism for automatic retrying of tunnel connection when it fails due to high latency [portainer/portainer#8784](https://github.com/portainer/portainer/issues/8784)
* Added certificate support of AWS IAM Role Anywhere authentication for Agent and Edge Agent [portainer/portainer#8789](https://github.com/portainer/portainer/issues/8789)
* Updated hide internal authentication prompt option to default to off
* Fixed issue where searching is not functional in associated edge environment when creating edge group [portainer/portainer#8589](https://github.com/portainer/portainer/issues/8589)
* Fixed issue with Docker Swarm environment where containers count weren't displaying correctly in homepage. [portainer/portainer#8695](https://github.com/portainer/portainer/issues/8695)
* Fixed issue where skipping https verification was default to true for Azure git deployment [portainer/portainer#8698](https://github.com/portainer/portainer/issues/8698)
* Fixed issue where TLS Min Version was not fully enforced [portainer/portainer#8788](https://github.com/portainer/portainer/issues/8788)
* Fixed a minor issue on restarting a container where the toaster pop-up message shown had an extraneous slash in front of the container name. [portainer/portainer#8563](https://github.com/portainer/portainer/issues/8563)
* Introduced ability to use different certificate for mTLS communication between Portainer server and agent.
* Fixed an issue while in dark mode, where, with any auto-filled text in fill-ins, the cursor completely disappeared until you started typing again. [portainer/portainer#8564](https://github.com/portainer/portainer/issues/8564)
* Resolved a minor issue in the Browse Registry screen on Kubernetes environments, where the Registries breadcrumb link would take non-admin users back to the Homepage instead of the Registries list screen.
* Provide feature flag for FDO feature to be shown in UI [portainer/portainer#8696](https://github.com/portainer/portainer/issues/8696)
* Fixed issue of missing requirement of TLS definition for endpoint creation and correct tagids parameter in swagger API [portainer/portainer#8780](https://github.com/portainer/portainer/issues/8780)
* Improved Edge Agent Health status indicator and keep consistency with API response [portainer/portainer#8781](https://github.com/portainer/portainer/issues/8781)
* Fixed issue where git deployment failed to edit or redeploy when compose path begin with slash [portainer/portainer#8782](https://github.com/portainer/portainer/issues/8782)
* Fixed an issue in the restore from backup function, where a timeout error can occur and Portainer does not restart with the backup restored. [portainer/portainer#8792](https://github.com/portainer/portainer/issues/8792)

### Development

* Improved the layering of the Portainer Dockerfile to ensure internal development-related aspects are excluded where possible. [portainer/portainer#8559](https://github.com/portainer/portainer/issues/8559)
* Migrated git deployment page form Angular to React [portainer/portainer#8785](https://github.com/portainer/portainer/issues/8785)
* Migrated code editor component from Angular to React [portainer/portainer#8786](https://github.com/portainer/portainer/issues/8786)
* Introduced Tailwind prettier which will group utility classes project-wide and order them in a recommended way, making it easier to work with them. [portainer/portainer#8560](https://github.com/portainer/portainer/issues/8560)
* Introduced replacement for bootbox with react components [portainer/portainer#8588](https://github.com/portainer/portainer/issues/8588)
* Improved the feature flag architecture to make it easier to use. [portainer/portainer#8562](https://github.com/portainer/portainer/issues/8562)
* Resolved incorrect usage of log.fatal to ensure the application exits only as necessary. [portainer/portainer#8561](https://github.com/portainer/portainer/issues/8561)

### REST API Changes

* Fixed the API Swagger/OpenAPI documentation for some IDs that were defined as strings but should be integers. [portainer/portainer#8794](https://github.com/portainer/portainer/issues/8794)
* Added to the API Swagger/OpenAPI documentation that you can upload a file to a Docker Standalone host when the host management feature is enabled. [portainer/portainer#8793](https://github.com/portainer/portainer/issues/8793)

<details>

<summary>New Endpoints: 2</summary>

* GET `/edge_update_schedules/previous_versions`
* POST `/sshkeygen`

</details>

<details>

<summary>Deleted Endpoints: 2</summary>

* GET `/system/info`
* POST `/system/upgrade`

</details>

<details>

<summary>Modified Endpoints: 39</summary>

* POST `/cloud/{provider}`
* POST `/cloudcredentials`
  * Description changed from 'Create a cloud credential **Access policy**: authenticated' to 'delete delete a cloud credential by ID **Access policy**: authenticated'
  * New query param: `id`
* POST `/custom_templates`
* PUT `/custom_templates/{id}`
* POST `/edge_groups`
* PUT `/edge_groups/{id}`
* POST `/edge_jobs`
* POST `/edge_jobs/{id}`
* POST `/edge_stacks`
* PUT `/edge_stacks/{id}`
* POST `/edge_update_schedules`
* GET `/edge_update_schedules/active`
* GET `/edge_update_schedules/agent_versions`
* POST `/endpoint_groups`
* PUT `/endpoint_groups/{id}`
* GET `/endpoints`
  * New query param: `edgeAsync`
  * Deleted query param: `edgeDevice`
  * Modified query param: `edgeDeviceUntrusted`
    * Description changed from 'if true, show only untrusted endpoints, if false show only trusted (relevant only for edge devices, and if edgeDevice is true)' to 'if true, show only untrusted edge agents, if false show only trusted edge agents (relevant only for edge agents)'
* POST `/endpoints`
* PUT `/endpoints/{id}`
* POST `/endpoints/{id}/docker/v2/browse/put`
  * Description changed from 'Upload a file under a specific path on the file system of an environment (endpoint). **Access policy**: authenticated' to 'Use this environment(endpoint) to upload TLS files. **Access policy**: administrator'
  * Responses changed
    * New response: `204`
    * Deleted response: `200`
* GET `/endpoints/{id}/kubernetes/helm`
  * Modified query param: `filter`
    * Required changed from `true` to `false`
  * Modified query param: `namespace`
    * Required changed from `true` to `false`
  * Modified query param: `selector`
    * Required changed from `true` to `false`
* DELETE `/endpoints/{id}/kubernetes/helm/{release}`
  * Modified query param: `namespace`
    * Required changed from `true` to `false`
* PUT `/endpoints/{id}/registries/{registryId}`
* PUT `/endpoints/{id}/settings`
* POST `/gitops/repo/files/search`
* POST `/gitops/repo/refs`
* POST `/ldap/admin-groups`
* POST `/ldap/check`
* POST `/ldap/groups`
* POST `/ldap/test`
* POST `/ldap/users`
* POST `/registries`
* PUT `/registries/{id}`
* POST `/resource_controls`
* PUT `/settings`
* POST `/stacks`
* POST `/team`
* POST `/webhooks`
* PUT `/webhooks/{id}`
* PUT `/webhooks/{id}/reassign`

</details>

## Release 2.17.1

February 22, 2023

### Resolved CVEs

* Resolved the false positive report of Portainer binaries from VirusTotal. [portainer/portainer#8519](https://github.com/portainer/portainer/issues/8519)

### Docker

* Fixed issue with recreating containers in the Portainer UI if they have been originally created via the CLI. [portainer/portainer#8507](https://github.com/portainer/portainer/issues/8507)

### Portainer

* Fixed an issue where upgrading to Business Edition leaves behind limited stack. [portainer/portainer#8516](https://github.com/portainer/portainer/issues/8516)
* Fixed an issue where Edge Agent updater leaves behind limited stack.
* Fixed grammar of placeholder for region field in S3 backup configuration. [portainer/portainer#8515](https://github.com/portainer/portainer/issues/8515)
* Fixed an issue where an error occurred for upgrading Portainer to 2.17.0 version when Docker engine version is 19.03. [portainer/portainer#8514](https://github.com/portainer/portainer/issues/8514)
* Fixed an issue where node enforcement message displayed incorrectly for trial license users.
* Fixed an issue where git credentials are not selected when editing stack deployed from git repository.

## Release 2.17.0

February 7, 2023

### Known issues

* Running Portainer with Docker Engine <= 19.03 (Docker API <= 1.40) will cause a fatal error similar to `failed initializing upgrade service | error="failed to determine container platform: failed to retrieve docker info: Error response from daemon: client version 1.41 is too new. Maximum supported API version is 1.40"`

### Breaking changes

* For breaking changes in the API, please see the [REST API changes](release-notes.md#rest-api-changes) section
* The Kompose functionality in Kubernetes has been removed. Compose yaml can no longer be deployed on Kubernetes.
* Moved Edge Devices to the homepage view and removed Edge Devices menu option under Edge Compute
* Add devices button is temporarily located on the Edge Compute Settings page

### Resolved CVEs

#### Portainer dependencies

* [SNYK-GOLANG-GITHUBCOMURFAVENEGRONI-1658297](https://security.snyk.io/vuln/SNYK-GOLANG-GITHUBCOMURFAVENEGRONI-1658297) - Negroni
* [CVE-2022-27191](https://nvd.nist.gov/vuln/detail/CVE-2022-27191) - golang.org/x/crypto/ssh in Go
* [GHSA-8c26-wmh5-6g9v](https://github.com/advisories/GHSA-8c26-wmh5-6g9v) - golang.org/x/crypto/ssh in Go
* [CVE-2022-27664](https://nvd.nist.gov/vuln/detail/CVE-2022-27664) - net/http in Go
* [CVE-2022-29526](https://nvd.nist.gov/vuln/detail/CVE-2022-29526) - Go
* [SNYK-JS-XMLDOMXMLDOM-3092934](https://security.snyk.io/vuln/SNYK-JS-XMLDOMXMLDOM-3092934) - javascript
* [CVE-2022-23806](https://nvd.nist.gov/vuln/detail/CVE-2022-23806) - kompose
* [CVE-2022-41720](https://nvd.nist.gov/vuln/detail/CVE-2022-41720) - kompose
* [CVE-2022-41716](https://nvd.nist.gov/vuln/detail/CVE-2022-41716) - kompose
* [CVE-2022-41715](https://nvd.nist.gov/vuln/detail/CVE-2022-41715) - kompose
* [CVE-2022-32189](https://nvd.nist.gov/vuln/detail/CVE-2022-32189) - kompose
* [CVE-2022-30635](https://nvd.nist.gov/vuln/detail/CVE-2022-30635) - kompose
* [CVE-2022-30634](https://nvd.nist.gov/vuln/detail/CVE-2022-30634) - kompose
* [CVE-2022-30633](https://nvd.nist.gov/vuln/detail/CVE-2022-30633) - kompose
* [CVE-2022-30632](https://nvd.nist.gov/vuln/detail/CVE-2022-30632) - kompose
* [CVE-2022-30631](https://nvd.nist.gov/vuln/detail/CVE-2022-30631) - kompose
* [CVE-2022-30630](https://nvd.nist.gov/vuln/detail/CVE-2022-30630) - kompose
* [CVE-2022-30580](https://nvd.nist.gov/vuln/detail/CVE-2022-30580) - kompose
* [CVE-2022-29804](https://nvd.nist.gov/vuln/detail/CVE-2022-29804) - kompose
* [CVE-2022-2880](https://nvd.nist.gov/vuln/detail/CVE-2022-2880) - kompose
* [CVE-2022-2879](https://nvd.nist.gov/vuln/detail/CVE-2022-2879) - kompose
* [CVE-2022-28327](https://nvd.nist.gov/vuln/detail/CVE-2022-28327) - kompose
* [CVE-2022-28131](https://nvd.nist.gov/vuln/detail/CVE-2022-28131) - kompose
* [CVE-2022-27664](https://nvd.nist.gov/vuln/detail/CVE-2022-27664) - kompose
* [CVE-2022-24921](https://nvd.nist.gov/vuln/detail/CVE-2022-24921) - kompose
* [CVE-2022-24675](https://nvd.nist.gov/vuln/detail/CVE-2022-24675) - kompose
* [CVE-2022-23772](https://nvd.nist.gov/vuln/detail/CVE-2022-23772) - kompose
* [CVE-2021-44716](https://nvd.nist.gov/vuln/detail/CVE-2021-44716) - kompose
* [CVE-2021-41772](https://nvd.nist.gov/vuln/detail/CVE-2021-41772) - kompose
* [CVE-2021-41771](https://nvd.nist.gov/vuln/detail/CVE-2021-41771) - kompose
* [CVE-2021-39293](https://nvd.nist.gov/vuln/detail/CVE-2021-39293) - kompose
* [CVE-2021-33198](https://nvd.nist.gov/vuln/detail/CVE-2021-33198) - kompose
* [CVE-2021-33196](https://nvd.nist.gov/vuln/detail/CVE-2021-33196) - kompose
* [CVE-2021-33195](https://nvd.nist.gov/vuln/detail/CVE-2021-33195) - kompose
* [CVE-2021-27918](https://nvd.nist.gov/vuln/detail/CVE-2021-27918) - kompose
* [CVE-2020-16845](https://nvd.nist.gov/vuln/detail/CVE-2020-16845) - kompose
* [CVE-2022-41717](https://nvd.nist.gov/vuln/detail/CVE-2022-41717) - kompose
* [CVE-2022-32148](https://nvd.nist.gov/vuln/detail/CVE-2022-32148) - kompose
* [CVE-2022-29526](https://nvd.nist.gov/vuln/detail/CVE-2022-29526) - kompose
* [CVE-2022-1962](https://nvd.nist.gov/vuln/detail/CVE-2022-1962) - kompose
* [CVE-2022-1705](https://nvd.nist.gov/vuln/detail/CVE-2022-1705) - kompose
* [CVE-2021-44717](https://nvd.nist.gov/vuln/detail/CVE-2021-44717) - kompose
* [CVE-2021-36221](https://nvd.nist.gov/vuln/detail/CVE-2021-36221) - kompose
* [CVE-2021-34558](https://nvd.nist.gov/vuln/detail/CVE-2021-34558) - kompose
* [CVE-2021-33197](https://nvd.nist.gov/vuln/detail/CVE-2021-33197) - kompose
* [CVE-2021-31525](https://nvd.nist.gov/vuln/detail/CVE-2021-31525) - kompose
* [CVE-2021-3114](https://nvd.nist.gov/vuln/detail/CVE-2021-3114) - kompose
* [CVE-2020-24553](https://nvd.nist.gov/vuln/detail/CVE-2020-24553) - kompose
* [CVE-2020-15586](https://nvd.nist.gov/vuln/detail/CVE-2020-15586) - kompose
* [CVE-2020-14039](https://nvd.nist.gov/vuln/detail/CVE-2020-14039) - kompose
* [CVE-2022-30629](https://nvd.nist.gov/vuln/detail/CVE-2022-30629) - kompose

#### Agent dependencies

* [CVE-2022-27664](https://nvd.nist.gov/vuln/detail/CVE-2022-27664) - net/http in Go

### Upgrade notice

* This release has added the ability to upgrade Edge Agents from Portainer when running on Docker Standalone. Before using this feature we strongly advise to test this on a non-production environment first and have an alternative method available to connect to the Edge Device.

### Edge

* Introduced the ability to remotely update edge agents from within Portainer
* Moved Edge Devices to the homepage view: [portainer/portainer#8333](https://github.com/portainer/portainer/issues/8333)
* Introduced the ability to browse snapshots of async edge environments from homepage view: [portainer/portainer#8336](https://github.com/portainer/portainer/issues/8336)
* Optimized performance for scaling large numbers of edge agents: [portainer/portainer#8349](https://github.com/portainer/portainer/issues/8349)
* Introduced option for pre-pull of images for edge stack deployment to increase deployment success rate
* Added edge group support in edge jobs to allow execution across many devices
* Introduce the ability to edit edge agent tunnel URL and API server URL from within Portainer
* Introduced improved environment tile layout to address consistency when edge devices moved to homepage: [portainer/portainer#8334](https://github.com/portainer/portainer/issues/8334)
* Clarified UX around polling intervals and poll frequency option in edge compute settings between async and normal edge agents.
* Added info text to waiting room view
* Fixed issue where edge stack incorrectly deployed to default namespace when there is a specified namespace defined in the manifest: [portainer/portainer#8346](https://github.com/portainer/portainer/issues/8346)
* Fixed issue where select all checkbox is missing for edge stack and edge job tables: [portainer/portainer#8029](https://github.com/portainer/portainer/issues/8029)
* Fixed issue with Edge device tags not showing on Create Edge Group screen: [portainer/portainer#7936](https://github.com/portainer/portainer/issues/7936)
* Fixed issue where delete edge device does not remove it from the edge groups mapping: [portainer/portainer#8348](https://github.com/portainer/portainer/issues/8348)
* Fixed issue where edge stack failed to deploy with private registry in async mode
* Fixed issue where actions icon under edit edge stack page is not consistent

### Kubernetes

* Introduced new log viewer to Portainer Business Edition
* Introduced the ability to edit the YAML manifest of Kubernetes objects and apply the changes via the Kubernetes patch function
* Introduced global and cluster-level options to allow enforcing of code-based deployment of Kubernetes objects, preventing the use of Portainer forms and other less easy-to-repeat workflows
* Introduced a new setting in the Cluster setup screen of a Kubernetes environment to allow enforcing of admin-only deploying of ingresses
* Introduced the ability to specify updates to existing environment variables of a deployment via query string parameters on the Kubernetes application redeploy webhook
* Added a rolling restart button to the Kube application UI
* Introduced a new rollout-restart parameter to Kube application redeploy webhooks to allow remote initiating of zero-downtime deployment rolling restarts
* Introduced an alternate means of authenticating connections to the Google Cloud platform (used by our KaaS provisioning of Google Kubernetes Engine environments), following their deprecation of the gcp auth plugin in Kubernetes v1.22 and removal in v1.26
* Introduced experimental Kubernetes functionality (behind a feature flag) to allow installing of MicroK8s to existing machines
* The Kubernetes deployment option for docker-compose format manifests and the Kompose conversion tool that enabled this have now been removed due to long-standing Common Vulnerabilities and Exposures (CVEs) in Kompose: [portainer/portainer#8355](https://github.com/portainer/portainer/issues/8355)
* Improved the explanatory tooltips and info text for Kube application automatic updates functionality: [portainer/portainer#8223](https://github.com/portainer/portainer/issues/8223)
* Updated Kubernetes as a Service (KaaS) cluster provisioning to use the latest eksctl tool for the AWS EKS platform, and support up to v1.23 of Kubernetes (use of this version was previously failing)
* Resolved an issue where Kubernetes secrets were no longer shown in an expand panel for each application listed in the Applications list screen: [portainer/portainer#8118](https://github.com/portainer/portainer/issues/8118)
* Improved config setting defaults when connecting clusters: ingress controllers (with a class) are auto detected/set as allowed, metrics API features setting is on (if metrics server is deployed), and storage classes with the 'default' annotation are on: [portainer/portainer#8240](https://github.com/portainer/portainer/issues/8240)
* The Kubernetes Operator role is not intended to have secrets update permission and hence, as a security consideration, this permission is now removed from Portainer
* Corrected the look of the fallback icon used for Helm charts that don't have their own icon: [portainer/portainer#8116](https://github.com/portainer/portainer/issues/8116)
* Made a change to default the resource quota's resource assignment setting to off for new Kubernetes namespaces but always show the toggle (although it can be disabled for change if the cluster's (BE only) allow over-commit setting is off): [portainer/portainer#8122](https://github.com/portainer/portainer/issues/8122)
* In the Kubernetes Add ingress screen, corrected the namespace selection dropdown to only show those that the user has access to: [portainer/portainer#8150](https://github.com/portainer/portainer/issues/8150)
* Added a check in Kube Cluster setup and Namespace -> Manage access to see if Kube RBAC addon is enabled in the cluster, and if not, show a warning that Portainer RBAC functionality will be limited. Warning also gives info on enabling RBAC in the cluster: [portainer/portainer#8171](https://github.com/portainer/portainer/issues/8171)
* Resolved an issue that was causing an 'Unable to get k8s environment access' error on deleting of a Kubernetes edge environment
* When connecting a Kubernetes environment to Portainer via kubeconfig import, stop deleting of any extant 'portainer' namespace in the cluster
* When using Kubernetes (KaaS) cluster provisioning and choosing the Azure Kubernetes Service (AKS) option, only node size options that are valid for provisioning now show. Previously, there was at least one option which gave an error on use
* Resolved two scenarios where importing of the kubeconfig of a Kubernetes cluster raised an error that caused a stuck 'Deploying' status
* In Kube Create namespace and Namespace details screens, made the resource assignment toggle always visible - even when the cluster's resource over-commit option is off (when it will show but be disabled for change)
* Fixed an issue introduced in 2.16, where deploying of an ingress via the Portainer Add ingress form does not label the ingress object in the cluster with a Portainer 'internal' deployment label. Any deployment of ingress via Portainer should have this: [portainer/portainer#8337](https://github.com/portainer/portainer/issues/8337)
* Fixed an issue introduced in 2.16, where, when attaching a ConfigMap to an application being deployed via the Portainer Add application form, the ConfigMap is wrongly included as a Secret in the manifest and the deployment could therefore fail: [portainer/portainer#8323](https://github.com/portainer/portainer/issues/8323)
* Fixed an incorrect mention in the UI of a 'docker-compose file' which was showing when editing a Kube application deployed from git: [portainer/portainer#8228](https://github.com/portainer/portainer/issues/8228)
* Fixed an issue preventing adding of a Helm repo that has a redirect: [portainer/portainer#7892](https://github.com/portainer/portainer/issues/7892)
* Fixed an issue where the kubectl shell does not work when Istio Proxy is installed in the cluster: [portainer/portainer#8321](https://github.com/portainer/portainer/issues/8321)
* Fixed an issue introduced in 2.16 where the Kube Create namespace screen's CPU and Memory resource allocation max limits did not have other namespaces' resource amounts subtracted when the cluster's allow resource over-commit option was turned off

### Docker

* Introduced support of relative paths for volumes when creating a Docker Standalone or Swarm stack that uses a git repository. Support in edge stacks is excluded at present: [portainer/portainer#6390](https://github.com/portainer/portainer/issues/6390)
* Introduced new log viewer to Portainer Business Edition
* Introduced pull image param for stack webhook to turn pull-image on and off
* Introduced 24 hour caching for new image notification
* Upgraded docker compose to v2.13.0: [portainer/portainer#8289](https://github.com/portainer/portainer/issues/8289)
* Provided clarification and rewording in the UI around the 'Pull latest image' toggle in Stacks, Swarm Services and Service details update and Container recreate: [portainer/portainer#8226](https://github.com/portainer/portainer/issues/8226)
* Updated embedded docker binaries in Portainer and agent from 20.10.13 to 20.10.18: [portainer/portainer#8290](https://github.com/portainer/portainer/issues/8290)
* Fixed issue of not been able to associate stack created from other docker environments: [portainer/portainer#8030](https://github.com/portainer/portainer/issues/8030)
* Fixed issue where content overlap edge of screen and left column becomes too narrow: [portainer/portainer#8161](https://github.com/portainer/portainer/issues/8161)
* Fixed issue where default option for access control is not selected when editing public resource: [portainer/portainer#8162](https://github.com/portainer/portainer/issues/8162)
* Fixed incorrect wording for private box selector under user access control: [portainer/portainer#7969](https://github.com/portainer/portainer/issues/7969)
* Fixed issue where text input jumps to the end of the input box in repository form: [portainer/portainer#8214](https://github.com/portainer/portainer/issues/8214)
* Fixed issue where scrollbar always visible in web editor form regardless contents of web editor: [portainer/portainer#7968](https://github.com/portainer/portainer/issues/7968)
* Fixed issue where number of stopped container does not display in dashboard correctly: [portainer/portainer#7925](https://github.com/portainer/portainer/issues/7925)
* Fixed an issue where deleting a network, config or secret did not show a confirmation warning modal: [portainer/portainer#7920](https://github.com/portainer/portainer/issues/7920)
* Fixed an issue where a user cannot upload a stack file as a custom template: [portainer/portainer#7921](https://github.com/portainer/portainer/issues/7921)
* Fixed an issue where the old-style UI was still being used in a Docker template-related page: [portainer/portainer#7950](https://github.com/portainer/portainer/issues/7950)
* Fixed issue where container webhook URL always changed on each recreation
* Fixed issue where new image notification only relies on checking first digest which is not always accurate: [portainer/portainer#7148](https://github.com/portainer/portainer/issues/7148)

### Portainer

* Introduced support for S3 compatible hosts for backup and restore: [portainer/portainer#6555](https://github.com/portainer/portainer/issues/6555)
* Introduced support for GitHub container registry as a registry type
* On the header context sensitive help icon, the red dot notification has been removed. This was put there to highlight the new feature in 2.16: [portainer/portainer#8167](https://github.com/portainer/portainer/issues/8167)
* Updated Portainer dependencies of Business Edition
* Upgraded version of golang.org/x/net from v0.0.0 to v0.1.0 for agent: [portainer/portainer#8073](https://github.com/portainer/portainer/issues/8073)
* Upgraded jwt version to 4.4.2: [portainer/portainer#7970](https://github.com/portainer/portainer/issues/7970)
* Improved Portainer tooltips to allow them to stay open long enough for clicking of links and selecting of text in them. Also left-justified them for better readability: [portainer/portainer#8224](https://github.com/portainer/portainer/issues/8224)
* Resolved an issue related to revoking of user permissions: [portainer/portainer#8338](https://github.com/portainer/portainer/issues/8338)
* Fixed issue where password could be leaked to the log files when errors occur: [portainer/portainer#8343](https://github.com/portainer/portainer/issues/8343)
* Fixed issue when navigating to the login page log as a unique visitor in Matomo: [portainer/portainer#8344](https://github.com/portainer/portainer/issues/8344)
* Fixed an svg attribute height error in the page (visible via the browser console): [portainer/portainer#8105](https://github.com/portainer/portainer/issues/8105)
* Fixed typo where "occured" is used in error message instead of "occurred": [portainer/portainer#8027](https://github.com/portainer/portainer/issues/8027)
* Fixed issue where long notification is pushed out of table making it hard to read: [portainer/portainer#8215](https://github.com/portainer/portainer/issues/8215)
* Fixed incorrect link for other settings and agent setup: [portainer/portainer#8347](https://github.com/portainer/portainer/issues/8347)
* Fixed issue where deleted environment does not clear in table and sidebar when deleting current selected environment: [portainer/portainer#8291](https://github.com/portainer/portainer/issues/8291)
* Fixed issue where standard users were not able to change ownership to their own team: [portainer/portainer#8216](https://github.com/portainer/portainer/issues/8216)
* Fixed issue where user encountered an error by deleting tags associated to deleted environments: [portainer/portainer#8089](https://github.com/portainer/portainer/issues/8089)
* Fixed an issue where the 'hide for all users' button styling behaves differently in dark mode: [portainer/portainer#7926](https://github.com/portainer/portainer/issues/7926)
* Fixed a minor issue where the pages and items per page elements in data table pagination controls did not quite vertically align with each other: [portainer/portainer#8227](https://github.com/portainer/portainer/issues/8227)
* Fixed issue where team lead feature is unexpectedly enabled when external authentication is enabled with team sync: [portainer/portainer#7972](https://github.com/portainer/portainer/issues/7972)
* Fixed issue where response from API when creating edge environments wasn't clearly specifying that URL is compulsory: [portainer/portainer#7997](https://github.com/portainer/portainer/issues/7997)
* Fixed issue where internal authentication setting is not saved when switch from other authentication method without refreshing browser manually: [portainer/portainer#8028](https://github.com/portainer/portainer/issues/8028)
* Fixed issue where admin users are not able to delete expired or revoked license
* Fixed issue where user unable to remove group configuration with active directory authentication: [portainer/portainer#7558](https://github.com/portainer/portainer/issues/7558)
* Fixed issue where user is not removed from team when removed from LDAP group

### Nomad

* Fixed issue around task logs not loading if they are empty
* Fixed issue where old UI components were still being used for Nomad related pages

### Development

* Replaced Feather svg icon set with Lucide, a Feather fork that is actively maintained and has a larger and improved range of icons: [portainer/portainer#8121](https://github.com/portainer/portainer/issues/8121)
* Removed Font Awesome and all remaining references to it. All icons are now svg-based: [portainer/portainer#8120](https://github.com/portainer/portainer/issues/8120)
* Redesigned Portainer database migration versioning to improve the robustness of the upgrade process: [portainer/portainer#8153](https://github.com/portainer/portainer/issues/8153)
* Replaced aws-sdk-go with aws-sdk-go-v2
* Fixed issue where random number generator is not seeded causing predictable outputs: [portainer/portainer#8342](https://github.com/portainer/portainer/issues/8342)
* Resolved issues building Portainer (caused by third-party deletion of the github.com/rkl-/digest package) by replacing the package with imported code. This provides HTTP Digest Authentication for Portainer's FIDO Device Onboard (FDO) protocol support: [portainer/portainer#8177](https://github.com/portainer/portainer/issues/8177)
* Corrected a minor UI issue around a corrupted file-code.svg icon: [portainer/portainer#8117](https://github.com/portainer/portainer/issues/8117)
* Removed the Go experimental module golang.org/x/exp, replacing the small amount of functionality that we use from it with direct code: [portainer/portainer#8176](https://github.com/portainer/portainer/issues/8176)
* Deprecated the github.com/portainer/libhelm Helm wrapper and moved the code into CE, since EE can now share from CE. This is used by Portainer's Helm functionality: [portainer/portainer#8178](https://github.com/portainer/portainer/issues/8178)
* Fixed issue where struct tag is malformed with incorrect blank space in template\_file.go: [portainer/portainer#7923](https://github.com/portainer/portainer/issues/7923)
* (swagger) fix licenses attach route

### REST API changes

#### New Endpoints

* GET `/docker/{environmentId}/containers/{containerID}/image_status`
* GET `/docker/{environmentId}/services/{serviceID}/image_status`
* GET `/docker/{environmentId}/stacks/{id}/images_status`
* GET `/kubernetes/{id}/namespaces/{namespace}/applications`
* GET `/kubernetes/{id}/namespaces/{namespace}/applications/{kind}/{name}`
* GET `/kubernetes/{id}/rbac_enabled`
* GET `/nomad/endpoints/{endpointID}/leader`
* GET `/system/info`
* GET `/system/nodes`
* GET `/system/status`
* POST `/system/upgrade`
* GET `/system/version`
* PUT `/webhooks/{id}/reassign`

#### Deleted Endpoints

* GET `/nomad/endpoints/{endpointID}/status`

#### Deprecated Endpoints

* GET `/status` - Deprecated: use the `/system/status` endpoint instead to retrieve the Portainer status.
* GET `/status/nodes` - Deprecated: use the `/system/nodes` endpoint instead.
* GET `/status/version` - Deprecated: use the `/system/version` endpoint instead to check if portainer has an update available.

#### Modified Endpoints

* POST `/backup/s3/execute`
* POST `/backup/s3/restore`
* POST `/backup/s3/settings`
* POST `/edge_jobs`
* POST `/edge_jobs/{id}`
* POST `/edge_stacks`
* PUT `/edge_stacks/{id}`
* POST `/edge_update_schedules`
* GET `/edge_update_schedules/active`
* PUT `/endpoints/{id}`
* PUT `/endpoints/{id}/settings`
* POST `/registries`
* PUT `/registries/{id}`
* PUT `/settings`
* POST `/stacks`

## Release 2.16.2

November 21, 2022

### Edge

* Fixed issue where the Git repository section is missing when creating an Edge Stack via the Git repository option. [portainer/portainer#8072](https://github.com/portainer/portainer/issues/8072)

### Portainer

* Fixed issue where the effective viewer is not showing the correct user access role of environments they have access to. [portainer/portainer#8070](https://github.com/portainer/portainer/issues/8070)

## Release 2.16.1

November 9, 2022

### Kubernetes

* Fixed an issue with view/edit of an external application (i.e. one originally added to the cluster outside of Portainer) where a 'cannot read properties' error was shown.
* Fixed an issue with view/edit of Kubernetes namespaces where memory and CPU resource limit sliders were positioned incorrectly and erroneous warnings were shown.

### Docker

* Fixed issue of update stack button being disabled when updating an existing stack.

### Portainer

* Fixed license key issue where node counts were not updated when environments are deleted.
* Fixed issue with JSON formatted logs failing in 2.16.0.

## Release 2.16.0

October 31, 2022

### Deprecation notice

* Proposing to deprecate ACI (Azure Container Instances) and remove the functionality to connect to ACI, view existing containers and deploy new containers.

### Upgrade notice

* `portainer/portainer:latest` moved to `portainer/portainer:2.16`.

### React migration

* Migrated from Angular to React: Tag selector for Environment Details view.
* Migrated from Angular to React: Teams view.

### Kubernetes

* When upgrading to 2.16, if you already have ingress controllers in a Kubernetes cluster/environment linked to Portainer and used Portainer to set them at the cluster and namespace level, and if these ingress controllers were not used by any ingresses, after the upgrade, you may end up with dummy ingresses visible in the new Ingresses screen in Portainer (that are not actually used for any deployment). This is simply an artifact of how we retained information about ingress controllers in earlier Portainer releases. If you find these kinds of dummy ingresses, you can safely delete them.
* Introduced the ability to auto-detect ingress classes in the environment. [portainer/portainer#7827](https://github.com/portainer/portainer/issues/7827)
* Added an Ingress menu option in the sidebar that lists all Ingresses in the cluster. [portainer/portainer#7839](https://github.com/portainer/portainer/issues/7839)
* Introduced the ability to set the type of a Kubernetes secret (e.g. TLS or a user-defined/custom type). Existing secrets were previously always of type Opaque (which remains the default). [portainer/portainer#7842](https://github.com/portainer/portainer/issues/7842)
* Improved ingress options on the cluster setup page, allowing admins to define ingresses without assigning them to a namespace. [portainer/portainer#7832](https://github.com/portainer/portainer/issues/7832)
* Introduce TLS and HTTPS support for ingresses. [portainer/portainer#7843](https://github.com/portainer/portainer/issues/7843)
* Moved the Ingress management from the Application details page to a new Ingress section. [portainer/portainer#7828](https://github.com/portainer/portainer/issues/7828)
* Resolved an issue when OAuth is in use and Kubernetes updates are deployed via manifest from git. The user email address used in labels/annotations for Kube objects now has disallowed characters (such as the at symbol) replaced with a dot (period symbol). [portainer/portainer#7720](https://github.com/portainer/portainer/issues/7720)
* The Homepage's kubeconfig download dialog now only includes those environments that show on the Homepage. Those with a connection error or provisioning error (these states were introduced in recent releases) are now excluded.
* Resolved an issue where Node stats would not work for Google Kubernetes Engine (GKE) clusters. [portainer/portainer#7668](https://github.com/portainer/portainer/issues/7668)
* Fixed the issue of missing Kubernetes definition for Kubernetes application deployment in the swagger API documentation. [portainer/portainer#7741](https://github.com/portainer/portainer/issues/7741)
* Fixed issue with deploying custom templates on Kubernetes that are using mustache variables.

### Docker

* Updated the Compose version to 2.10.2. [portainer/portainer#7838](https://github.com/portainer/portainer/issues/7838)
* Added support for shared memory when creating or editing a container by allowing to set --shm-size from portainer. [portainer/portainer#4992](https://github.com/portainer/portainer/issues/4992)
* Introduced support for uploading of local files to be included in a Docker image when using Portainer to build an image. [portainer/portainer#7796](https://github.com/portainer/portainer/issues/7796)
* Set notification of new image for docker default to off.
* Introduced a setting to turn on/off per host showing of out-of-date image indicators. [portainer/portainer#7219](https://github.com/portainer/portainer/issues/7219)
* Resolved an issue in Docker Services, Containers, and Stacks, where loading of the recently added out-of-date image indicator delayed showing of a row's action icons.
* Added information for rebuilding images from stacks on docker standalone environments. [portainer/portainer#7829](https://github.com/portainer/portainer/issues/7829)
* Added information to the build image from the URL page, including a link to additional documentation. [portainer/portainer#7771](https://github.com/portainer/portainer/issues/7771)
* Fixed an issue where environment variables for stacks could not be set to empty. [portainer/portainer#7780](https://github.com/portainer/portainer/issues/7780)
* Fixed an issue where assigning user access to a stack, showed users that don't have access to the Environment. [portainer/portainer#7695](https://github.com/portainer/portainer/issues/7695)
* Fixed the issue of missing agent deployment script for the docker standalone environment. [portainer/portainer#7757](https://github.com/portainer/portainer/issues/7757)
* Fixed the issue of the misconfigured stack being saved and subsequently can not be deleted. [portainer/portainer#7798](https://github.com/portainer/portainer/issues/7798)
* Fixed an issue where the Swarm secret values incorrectly were being trimmed. [portainer/portainer#7772](https://github.com/portainer/portainer/issues/7772)
* Fixed the issue where the container webhook toggle was not being saved.
* Fixed an issue where the Docker API section in the add environment wizard incorrectly was showing the docker.sock code block. [portainer/portainer#7650](https://github.com/portainer/portainer/issues/7650)
* Fixed an issue where a console error was showing for GPU when using Swarm because GPU is not supported on Swarm.
* Fixed an issue where renaming a deployed container resulted in an error. [portainer/portainer#7778](https://github.com/portainer/portainer/issues/7778)
* Fixed an issue where the image pull limits weren't being shown for standard users.
* Fixed error message when adding new docker environments with invalid CA certs for TLS. [portainer/portainer#7934](https://github.com/portainer/portainer/issues/7934)
* Adjusted the "remove" buttons as per the UI guidelines that were introduced in the 2.15 release. [portainer/portainer#7739](https://github.com/portainer/portainer/issues/7739)

### Gitops

* Introduced the offering of auto-suggestions retrieved from the git repo when entering the Compose path.
* Added the ability to store git credentials in user settings.

### Portainer

* Introduced a new section that shows past toaster notifications, which are stored in the browser's local storage. [portainer/portainer#7756](https://github.com/portainer/portainer/issues/7756)
* Introduced a context sensitive help button that links to the relevant documentation based on the current page. [portainer/portainer#7744](https://github.com/portainer/portainer/issues/7744)
* Introduced login screen banner to the login page.
* Added banner for "new version available" in portainer business edition.
* Updated dependencies of PCIDB/GHW for the portainer agent. [portainer/portainer#7705](https://github.com/portainer/portainer/issues/7705)
* Updated version of chart.js to 2.9.4 and moment to 2.29.4. [portainer/portainer#7681](https://github.com/portainer/portainer/issues/7681)
* Update golang and image dependencies for API and portainer binary ( EE ).
* Updated binary version for docker-compose and helm (to v3.9.3). [portainer/portainer#7704](https://github.com/portainer/portainer/issues/7704)
* Updated the agent library dependencies. [portainer/portainer#7420](https://github.com/portainer/portainer/issues/7420)
* Fixed an issue where the Microsoft OAuth information was not being retrieved correctly when editing the settings.
* Fixed select all behavior in environments page.
* Fixed the issue of handling images built by buildx or buildkit in the registry browser.
* Fixed an issue where the browser tab title did not update with the actually selected environment. [portainer/portainer#7651](https://github.com/portainer/portainer/issues/7651)
* Fixed issue with text color and text background color on auto-filled text.
* Fixed issue where the dropdown menu has incorrect background color in dark mode. [portainer/portainer#7678](https://github.com/portainer/portainer/issues/7678)
* Fixed styling issues in the Runtime & Resources tab. [portainer/portainer#7779](https://github.com/portainer/portainer/issues/7779)
* Fixed an issue where the new styling wasn't being applied to links. [portainer/portainer#7740](https://github.com/portainer/portainer/issues/7740)
* Adjusted the warning text color as per the UI guidelines that were introduced in the 2.15 release. [portainer/portainer#7667](https://github.com/portainer/portainer/issues/7667)
* Introduced UI info components while browsing snapshots.

### Edge

* Introduced the ability to run remote commands on edge environments connected via Async using mTLS.
* Introduced UI info components while browsing snapshots.

### Nomad

* Fixed issue around Home page loading time when you have Nomad environments connected.
* Removed extension validation from compose path field. [portainer/portainer#7652](https://github.com/portainer/portainer/issues/7652)
* Fixed an issue where the Group and Tag could not be set for Nomad environments when adding it via the wizard. [portainer/portainer#7703](https://github.com/portainer/portainer/issues/7703)
* Fixed an issue where Nomad system jobs would prevent other jobs from being shown. [portainer/portainer#7229](https://github.com/portainer/portainer/issues/7229)

### Development

* Improved unit tests by using T.TempDir to create a temporary test directory. [portainer/portainer#7675](https://github.com/portainer/portainer/issues/7675)
* Replaced the logrus logging framework with Zerolog. [portainer/portainer#7935](https://github.com/portainer/portainer/issues/7935)
* Fixed an issue where new installations that use the develop branch didn't apply the analytics setting correctly. [portainer/portainer#7584](https://github.com/portainer/portainer/issues/7584)

## Release 2.15.1

September 16, 2022

### Docker

* Fixed an issue with connecting to the local Docker environment when using Windows Container Services. [portainer/portainer#7618](https://github.com/portainer/portainer/issues/7618)
* Fixed an issue where the build image button would stay inactive when using a tar file. [portainer/portainer#7624](https://github.com/portainer/portainer/issues/7624)

### Portainer

* Fixed an issue where some colors in dark mode appeared too brown. [portainer/portainer#7616](https://github.com/portainer/portainer/issues/7616)
* Fixed an issue when using leading or trailing spaces in a password would break the login process. [portainer/portainer#7621](https://github.com/portainer/portainer/issues/7621)

## Release 2.15.0

September 6, 2022

### Deprecation notice

* Proposing to deprecate Kompose and remove the functionality to deploy compose yaml on Kubernetes. [portainer/portainer#7514](https://github.com/portainer/portainer/issues/7514)

### Breaking changes

* Breaking change in API where the endpoint filter `edgeDeviceFilter` has been replaced by `edgeDevice` and `edgeDeviceUntrusted`.

### Browser cache

* Improved caching to prepare a resolution for an issue where certain browsers need a manual browser refresh for new version assets to load. The change only takes effect for upgrades subsequent to migration to 2.15. [portainer/portainer#7443](https://github.com/portainer/portainer/issues/7443)

### React migration

* Migrated docker/containers/list views to React.
* Migrated the Docker console.
* Migrated Azure Container Instances views to React.
* Migrated the sidebar menu and adjusted the Settings page.
* Migrated the Kubectl shell window.
* Migrated tooltip into react component.
* Migrated page header into React component.

### Kubernetes

* Introduced the ability to define pod security constraints per Kubernetes cluster.
* Introduced an option to forcibly remove a Kubernetes namespace that's in a 'Terminating' state. [portainer/portainer#4580](https://github.com/portainer/portainer/issues/4580)
* Improved the kubeconfig download dialog by providing pagination (including choosing of the number of items per page), an option to 'select all in page' and selection across multiple pages. [portainer/portainer#7261](https://github.com/portainer/portainer/issues/7261)
* Resolved an issue where the link shown for an application that is exposed via an ingress was including an incorrect port (the servicePort). [portainer/portainer#7337](https://github.com/portainer/portainer/issues/7337)
* Resolved some errors and wording issues in recent KaaS cluster provisioning and import kubeconfig functionality.
* When using Kubernetes (KaaS) cluster provisioning and choosing the DigitalOcean option, only node size options that are valid for provisioning now show. Previously, there was at least one option which gave an 'invalid droplet size' error on use.

### Docker

* Added GPU support to Docker containers. [portainer/portainer#3143](https://github.com/portainer/portainer/issues/3143)
* Introduced the ability to disable use of the anonymous Docker Hub registry option via the Portainer UI for all users.
* Added support to read value from .env in subfolder for git deployment in Docker Standalone Environment. [portainer/portainer#7265](https://github.com/portainer/portainer/issues/7265)
* Added message explaining that changed env values only take effect after redeployment or auto update via webhook. [portainer/portainer#7242](https://github.com/portainer/portainer/issues/7242)
* Provided prune option for stack deployment from Git. [portainer/portainer#7224](https://github.com/portainer/portainer/issues/7224)
* Removed "Show Container Template" toggle on App templates page and introduced filter and sort by dropdown options. [portainer/portainer#7394](https://github.com/portainer/portainer/issues/7394)
* Fixed recreate of container so it pulls the image using the SHA256 hash if its tag no longer exists, and if the image is still inaccessible (as it no longer exists or the tag or name is now incorrect) warn the user and disable 'Pull latest image' option. [portainer/portainer#6566](https://github.com/portainer/portainer/issues/6566)
* Introduced support for checking images held in private registries to the recently added functionality that shows a visual image indication on stacks, services and containers that are running with an out-of-date image.
* Introduced improved validation to the Docker build image function, to prevent invalid image names. [portainer/portainer#7463](https://github.com/portainer/portainer/issues/7463)
* Fixed host info being sent when host management feature is turned off. [portainer/portainer#7277](https://github.com/portainer/portainer/issues/7277)
* Following the introduction of v2 Docker Compose, changed any front-end wording that mentions 'docker-compose' to say 'docker compose', to clarify and bring in line with official documentation. [portainer/portainer#7141](https://github.com/portainer/portainer/issues/7141)

### Portainer

* Introduced license enforcement for 5 nodes free in business edition.
* Introduced new styling for Portainer. [portainer/portainer#7528](https://github.com/portainer/portainer/issues/7528)
* Introduced Portainer UI redesign with changes for common configuration pages. [portainer/portainer#7527](https://github.com/portainer/portainer/issues/7527)
* Included build information in Portainer for easier debug. [portainer/portainer#7317](https://github.com/portainer/portainer/issues/7317)
* Introduced the ability to show/hide the password you are entering on login. [portainer/portainer#7461](https://github.com/portainer/portainer/issues/7461)
* Introduced CTRL+F (or CMD+F on MacOS) to search in web editors. [portainer/portainer#6537](https://github.com/portainer/portainer/issues/6537)
* Introduced the ability to filter connection type and agent version on the home page. [portainer/portainer#7468](https://github.com/portainer/portainer/issues/7468)
* Improved environment address entry to handle http:// or https:// prefixes when adding an environment via Docker or Kubernetes (agent) options. [portainer/portainer#7462](https://github.com/portainer/portainer/issues/7462)
* Introduced a change to the Homepage's multi-select filters to keep the dropdown open after a single selection until the user closes it themselves, or the last remaining option is selected. [portainer/portainer#7548](https://github.com/portainer/portainer/issues/7548)
* Added tips for entering Portainer license key.
* Updated the agent library dependencies [portainer/portainer#7420](https://github.com/portainer/portainer/issues/7420)
* Fixed issue where Automatic team membership did not always work for Azure.
* Fixed an issue where auto populate team admins LDAP feature didn't work on upgrade from CE to BE.
* Fixed issue of authentication logs not working behind reverse proxy. [portainer/portainer#7120](https://github.com/portainer/portainer/issues/7120)
* Fixed license expiry message flashing even license is not expired or close to expiring.
* Fixed a few typos in various locations. [portainer/portainer#7243](https://github.com/portainer/portainer/issues/7243)
* Fixed issue with environment page table losing selection on table refresh. [portainer/portainer#7395](https://github.com/portainer/portainer/issues/7395)
* Fixed missing BE feature indicators. [portainer/portainer#7396](https://github.com/portainer/portainer/issues/7396)
* Fixed issue where certificate uploading is not functional for StartTLS/TLS in LDAP configuration. [portainer/portainer#6271](https://github.com/portainer/portainer/issues/6271)
* Reworded error message for JWT token missing to more user-friendly message.

### Edge

* Introduced the ability to get logs for edge stacks of specific environments.
* Fixed connection issue ("Environment is unreachable") after deploying Nomad environment with AEEC script.
* Updated UI of Add devices page to match the Add environment page. [portainer/portainer#7393](https://github.com/portainer/portainer/issues/7393)
* Fixed issue where editing edge jobs changed the configured cron expression. [portainer/portainer#7432](https://github.com/portainer/portainer/issues/7432)
* Fixed known issue with manually adding an Edge Device environment through the edge device page when using Async mode, does not retain Async settings and needs to be manually added through the environment details page.
* Removed Beta label on Edge Jobs. [portainer/portainer#7162](https://github.com/portainer/portainer/issues/7162)
* Improved image parsing for Kubernetes Edge Stacks that use private registries so that the same parsing as Docker ones is used.

### Registry

* Improved Registry details screen with better prompting for relevant fields. [portainer/portainer#3015](https://github.com/portainer/portainer/issues/3015)
* Resolved an issue around not being able to add multiple Quay registries. [portainer/portainer#7430](https://github.com/portainer/portainer/issues/7430)
* Improved the Registry details screen to show the registry provider and made the Add registry screen default to Docker Hub as the provider. [portainer/portainer#7246](https://github.com/portainer/portainer/issues/7246)

### Nomad

* Standardized the behavior of Nomad edge environments to be the same as non-Nomad edge environments.

## Release 2.14.2

July 26, 2022

### Known issues

* Known issue with manually adding an Edge Device environment through the Edge Device page when using Async mode, does not retain Async settings and needs to be manually added through the environment details page.
* Image update notifications are currently not supported for private registries and private images in DockerHub. This is due to be fixed in our next major version.

### Kubernetes

* Fixed an issue where the kubeconfig downloadable from Portainer always had port 9443 in its URLs, even though the actual Portainer instance was being accessed via another port. [portainer/portainer#7059](https://github.com/portainer/portainer/issues/7059)

### Docker

* Fixed certificate file validation for .pem files [portainer/portainer#7183](https://github.com/portainer/portainer/issues/7183)
* Fixed an issue when using a Mustache variable (e.g. \{{service\}}) multiple times in the YAML, where the UI should prompt for it only once and then reuse it (rather than prompting for it multiple times).
* Fixed an issue when using a Mustache variable (e.g. \{{path\}}) with special characters in the value, where the resulting value would end up being HTML encoded.
* Fixed issue around access control labels being ignored.

### Portainer

* Fixed an issue where the original admin user was unable to change their password when external authentication is enabled. [portainer/portainer#7291](https://github.com/portainer/portainer/issues/7291)
* Fixed toggle state reset issue for custom logo and anonymous statistics. [portainer/portainer#7278](https://github.com/portainer/portainer/issues/7278)
* Fixed issue with not being able to add users to teams while LDAP authentication is enabled without auto teams population. [portainer/portainer#7252](https://github.com/portainer/portainer/issues/7252)
* Fixed an issue where auto populate team admins LDAP feature didn't work on upgrade from CE to BE.
* Resolved an issue where new installs of recent Portainer releases had an extraneous (although innocuous) db version update on restart.

### Edge

* Fixed pagination issue on Add edge jobs page for listed environments. [portainer/portainer#7312](https://github.com/portainer/portainer/issues/7312)

## Release 2.14.1

July 12, 2022

### Known issues

* Known issue with manually adding an Edge Device environment through the Edge Device page when using Async mode, does not retain Async settings and needs to be manually added through the environment details page.
* Image update notifications are currently not supported for private registries and private images in DockerHub. This is due to be fixed in our next major version.
* When using a Mustache variable (e.g. `{{ service }}`) multiple times in the YAML, the UI also prompts for it multiple times, rather than prompting for it a single time and then reusing it.

### Kubernetes

* Improved KaaS cluster provisioning's cluster name validation to enforce restrictions that Google GKE expects.
* Fixed issue of variable inputs not showing on deployment view when using custom templates.
* Improved Portainer logging to better record the output from eksctl, the CLI tool used for Amazon EKS (KaaS) cluster provisioning.
* Fixed an issue where, upon initiating AWS KaaS cluster/environment provisioning and subsequently restarting Portainer in a short space of time, the requested environment would become stuck and unusable in Portainer, and couldn't be deleted.

### Docker

* Resolved an issue where users running Portainer with non-root access were receiving a 'Permission denied on docker-compose' error since the recent update to Docker Compose V2. [portainer/portainer#6906](https://github.com/portainer/portainer/issues/6906)

### Portainer

* Fix to improve LDAP, etc. authentication/login speed when there are many thousands of users.
* Resolved an issue where users upgrading a Portainer install, where the portainer\_data volume is stored on a network volume, receive a 'Permission denied' error when the upgrade attempts a backup of the database. [portainer/portainer#7144](https://github.com/portainer/portainer/issues/7144)
* Fixed "Create user" button in disabled stage when external Auth enabled. [portainer/portainer#7214](https://github.com/portainer/portainer/issues/7214)

### Edge

* Fixed issue where the edge agent could not connect when running Portainer behind a reverse proxy only supporting TLS v1.2. [portainer/portainer#7167](https://github.com/portainer/portainer/issues/7167)

## Release 2.14.0

June 28, 2022

### Known issues

* Known issue with manually adding an Edge Device environment through the Edge Device page when using Async mode, does not retain Async settings and needs to be manually added through the environment details page.
* Image update notifications are currently not supported for private registries and private images in DockerHub. This is due to be fixed in our next major version.

### Breaking changes

* With the upgrade to Docker Compose V2, container names now use hyphens as separators instead of underscores. This may affect you if you are generating container names instead of explicitly defining them, then using them as references.

### Kubernetes

* Introduced ability to set up a new Kubernetes environment in Portainer via upload of a kubeconfig file for an existing on premises or on-cloud cluster.
* Fixed issue around Git clone working with Main (in addition to existing Master) branch type. [portainer/portainer#6002](https://github.com/portainer/portainer/issues/6002)
* Updated packaged components to recent stable release versions: Docker 20.10.9, Docker Compose plugin 2.5.1, kubectl 1.24.1, Helm 3.9.0. [portainer/portainer#6074](https://github.com/portainer/portainer/issues/6074)
* Administrators can now set up cloud provider settings via a list page and separate add page in a similar way to other records in Portainer.
* Introduced support for provisioning of a Kubernetes cluster on the Amazon (AWS) EKS platform from within Portainer, alleviating the need to do so in the cloud provider's portal. The AWS eksctl binary is auto downloaded when first using this functionality.
* Introduced support for provisioning of a Kubernetes cluster on the Microsoft Azure AKS platform from within Portainer, alleviating the need to do so in the cloud provider's portal.
* Introduced support for provisioning of a Kubernetes cluster on the Google Cloud GKE platform from within Portainer, alleviating the need to do so in the cloud provider's portal.
* Fixed a typo in the Kubernetes -> Namespaces -> Create from manifest (advanced deployment) page. [portainer/portainer#6968](https://github.com/portainer/portainer/issues/6968)
* Fixed an issue with cluster provisioning via Civo KaaS, where if the Civo account has an issue with its defined networks, the environment was stuck waiting to complete provisioning and never ultimately errored.
* Introduced the ability to set the group and tags against the environment in Portainer when an admin provisions a Kubernetes as a Service cluster.
* Introduced slight improvements to editing of sensitive cloud credentials values.
* Fixed an issue in the Settings -> Environments page, where an environment that was disabled or still being provisioned could be selected for removal and then removed.
* Added the ability to manually refresh pulling of Kubernetes as a Service cluster provisioning options from cloud providers.
* Improved error handling around KaaS provisioning in the environment wizard.
* Kubernetes as a Service (cloud) provisioned environments will now appear in the 'new environments' side panel in the environments wizard.

### Docker

* Introduced a visual indication of stacks, services and containers that are running with an out-of-date image. [portainer/portainer#1304](https://github.com/portainer/portainer/issues/1304)
* Fixed issue around Git clone working with Main (in addition to existing Master) branch type. [portainer/portainer#6002](https://github.com/portainer/portainer/issues/6002)
* Updated packaged components to recent stable release versions: Docker 20.10.9, Docker Compose plugin 2.5.1, kubectl 1.24.1, Helm 3.9.0. [portainer/portainer#6074](https://github.com/portainer/portainer/issues/6074)
* Fixed issue for standard user having an empty network as default when creating containers on Windows environments [portainer/portainer#6959](https://github.com/portainer/portainer/issues/6959)
* Introduced ability to pass environment variables on the webhooks in Docker stack deployment.
* Provide a stack template for dokku deployment within portainer. [portainer/portainer#7011](https://github.com/portainer/portainer/issues/7011)
* Resolved an issue when updating an application and changing its service from replicated to global, where an error occurs and the deployed application is deleted. [portainer/portainer#7056](https://github.com/portainer/portainer/issues/7056)
* Third-party developer Inedo has fixed their ProGet registry software to resolve an intermittent error admins were experiencing in Portainer on retag or delete of a tagged image. This is planned to ship 10 June 2022 in ProGet 6.0.16, before Portainer 2.14.
* Introduced support in the container webhook for pull/recreate of containers from images residing in private registries.
* Fixed an issue in the Containers page, where choosing 'Recreate' enabled the webhook for the container, even though it was not currently turned on.
* Fixed an issue where, when calling Swarm update API through Portainer, incorrect overriding of the registry authentication header occurred, preventing pull of an image. [portainer/portainer#7095](https://github.com/portainer/portainer/issues/7095)

### Portainer

* Redesigned team leader feature. [portainer/portainer#7093](https://github.com/portainer/portainer/issues/7093)
* Fixed an issue where the delete environment confirmation dialog was positioned too low on-screen. [portainer/portainer#6983](https://github.com/portainer/portainer/issues/6983)
* Fixed an issue where agent and edge agent install command instructions do not list the agent\_secret option. [portainer/portainer#6801](https://github.com/portainer/portainer/issues/6801)
* Fixed an issue where the home (environments) page no longer showed the words 'No tags' for environments without tags. [portainer/portainer#6967](https://github.com/portainer/portainer/issues/6967)
* Introduced support for provisioning of a Kubernetes cluster on the Amazon (AWS) EKS platform from within Portainer, alleviating the need to do so in the cloud provider's portal. The AWS eksctl binary is auto downloaded when first using this functionality.
* The Add environment page and Environment wizard are now consolidated into a single consistent, improved wizard-style experience. [portainer/portainer#7022](https://github.com/portainer/portainer/issues/7022)
* Introduced support for provisioning of a Kubernetes cluster on the Microsoft Azure AKS platform from within Portainer, alleviating the need to do so in the cloud provider's portal.
* Introduced support for provisioning of a Kubernetes cluster on the Google Cloud GKE platform from within Portainer, alleviating the need to do so in the cloud provider's portal.
* Fixed Go panic state for the environments list handler [portainer/portainer#7047](https://github.com/portainer/portainer/issues/7047)
* Introduced ability for admin to set required password length. [portainer/portainer#7055](https://github.com/portainer/portainer/issues/7055)
* Fixed an issue recently introduced in the environments page where the name of an environment that was down no longer linked through to its details page.
* Resolved an issue preventing migration from EE 2.12 to 2.13 (or now 2.14) for Portainer instances that had previously migrated to EE from a CE instance with Allow Volume Browser for Regular Users toggled on for an environment.
* Increased the click/touch area in expandable panels so it's easier to open/close them. [portainer/portainer#7036](https://github.com/portainer/portainer/issues/7036)
* Fixed propagation of Portainer agent polling frequency when changed before deploying via automatic edge environment creation
* Introduced the ability to paste in an existing license, revalidate with the license server and replace it in the database. This can be used to fix a corrupted license.

### Edge

* Fixed issue with status indicator on Edge Stacks not updating when removing tags from edge environments/groups [portainer/portainer#6950](https://github.com/portainer/portainer/issues/6950)
* Introduced the ability to define the 3 polling intervals for Async
* For edge agents, the URL shown in the Environment summary page (access from the Home page) has now been removed, as it caused confusion since it simply showed the Portainer Server URL. [portainer/portainer#6978](https://github.com/portainer/portainer/issues/6978)
* Fixed Data race in the operations of the edge key in the Edge Agent [portainer/portainer#7024](https://github.com/portainer/portainer/issues/7024)
* Added "goto page" to the Edge devices page view [portainer/portainer#6982](https://github.com/portainer/portainer/issues/6982)
* Added the ability to add edge agents in the environment wizard [portainer/portainer#7023](https://github.com/portainer/portainer/issues/7023)

### Nomad

* Added HTTPS support for Nomad Edge Agent.
* Added display of BE feature highlights in CE for new Nomad, KaaS provisioning and kubeconfig import functionality. [portainer/portainer#7051](https://github.com/portainer/portainer/issues/7051)

## Release 2.13.1

May 12, 2022

### Portainer

* Changed the minimum TLS version of Portainer from 1.3 to 1.2 to avoid issues with nginx reverse proxies: [portainer/portainer#6902](https://github.com/portainer/portainer/issues/6902)
* Fixed issue with the Portainer authentication settings page not being able to save: [portainer/portainer#6899](https://github.com/portainer/portainer/issues/6899)
* Changed the password policy to require 12 characters for all Portainer internal users: [portainer/portainer#6904](https://github.com/portainer/portainer/issues/6904)

## Release 2.13.0

May 9. 2022

### Known issues

* When provisioning a Civo cluster while there are multiple default networks defined on the Civo account, the environment will fail to provision and Portainer will end up waiting for the environment to be ready indefinitely. This can be resolved from the Civo console by deleting the cluster and using a non-default network for the provision.

### Breaking changes

* The minimum TLS version of Portainer was changed from 1.2 to 1.3. If you are running a proxy in front of Portainer with HTTPS you will need to ensure it is configured to support TLS 1.3.
* Standard users can browse registries including edit and delete
* Introduced the ability for non admin users to browse image registries
* Added strong password policy for all Portainer internal users. When using a weak password and logging in you will be required to update your password.

### Kubernetes

* Improve how Portainer helps you set up ingresses (especially Nginx ones), including support of regular expressions in paths - by assisting with required annotations and correcting a rewrite issue: [portainer/portainer#6854](https://github.com/portainer/portainer/issues/6854)
* Introduce support for provisioning of a Kubernetes cluster on a cloud provider's KaaS offering from within Portainer, alleviating the need to do so in the provider's own portal. Initial supported providers are Civo, DigitalOcean and Linode.
* Fixed an issue where, on setting up (on a namespace) an ingress controller for a k8s cluster and I create an app with two ingress routes on the controller, app details show only the second of the paths: [portainer/portainer#6856](https://github.com/portainer/portainer/issues/6856)
* Fixed an issue where Portainer's validation of a K8s namespace's hostnames was disallowing wildcards (e.g. \*abc.com): [portainer/portainer#6855](https://github.com/portainer/portainer/issues/6855)
* Fixed issue with default helm repo not populating in settings page: [portainer/portainer#6849](https://github.com/portainer/portainer/issues/6849)
* Created documentation around using GKE ingress with Portainer: [portainer/portainer#6848](https://github.com/portainer/portainer/issues/6848)
* Added input validation for kubernetes workload names: [portainer/portainer#5363](https://github.com/portainer/portainer/issues/5363)
* Fixed issue where changing Portainer to HTTPS crashed Portainer: portainer/portainer#6836
* Fixed issue where Helm Charts could not be deployed when using SSL certs with Portainer: [portainer/portainer#6742](https://github.com/portainer/portainer/issues/6742)
* Fixed issue of not being able to use a name previously used for kubernetes resources: [portainer/portainer#6830](https://github.com/portainer/portainer/issues/6830)
* Fixed issue where the Kube cluster resource stats had a rounding issue: [portainer/portainer#6472](https://github.com/portainer/portainer/issues/6472)
* Fixed an issue when deploying Portainer client with AGENT\_SECRET without configuring Kubernetes agent with AGENT\_SECRET where an "Failure unknown" error shows rather than "agent already paired" : [portainer/portainer#6791](https://github.com/portainer/portainer/issues/6791)

### Docker

* Standard users can browse registries including edit and delete
* Introduced the ability for non admin users to browse image registries
* Fixed issue where the Disable bind mounts for non-administrators setting would prevent existing volumes from being used: [portainer/portainer#6387](https://github.com/portainer/portainer/issues/6387)
* Fixed issue with creating a CIFS volume that uses a hostname: [portainer/portainer#6338](https://github.com/portainer/portainer/issues/6338)
* Fixed issue where webhooks for services were accepting invalid tags: [portainer/portainer#6493](https://github.com/portainer/portainer/issues/6493)
* Fixed issue with libcompose logging where error output is attempted to be included when an error did not occur: [portainer/portainer#6857](https://github.com/portainer/portainer/issues/6857)
* Fixed an issue where 'Pull and Redeploy' and 'Force redeploy' don't work on ARM: [portainer/portainer#6788](https://github.com/portainer/portainer/issues/6788)
* Documented deviation from the Docker standard when using the /docker/images/create API endpoint in conjunction with a private registry: [portainer/portainer#6712](https://github.com/portainer/portainer/issues/6712)
* Fixed issue where credentials from different registries were being used: [portainer/portainer#6087](https://github.com/portainer/portainer/issues/6087)
* Fixed issue where stack name was stated inaccurately in the message which informs users that a container/service inherited its access control settings from a specific stack: [portainer/portainer#6478](https://github.com/portainer/portainer/issues/6478)
* Fixed issue with displaying container template when connected to docker swarm in the app templates page view: [portainer/portainer#6837](https://github.com/portainer/portainer/issues/6837)
* Fixed text color on modal when updating a service: [portainer/portainer#6839](https://github.com/portainer/portainer/issues/6839)
* Fixed issue where Watchtower did not work for standalone stacks on Arm64: [portainer/portainer#5799](https://github.com/portainer/portainer/issues/5799)

### Portainer

* Enforced strong password policy for all Portainer Users: [portainer/portainer#6846](https://github.com/portainer/portainer/issues/6846)
* Improved the database migration to become more resilient: [portainer/portainer#6778](https://github.com/portainer/portainer/issues/6778)
* Introduced the ability to filter and sort environments on the Home page: [portainer/portainer#6823](https://github.com/portainer/portainer/issues/6823)
* When changing the user password the user gets redirected to the login page: [portainer/portainer#6456](https://github.com/portainer/portainer/issues/6456)
* Fixed issue where upgrading to the Business Edition and then downgrading back to the Community Edition did not work
* Improved security for custom templates when using Git repos that contain symlinks: [portainer/portainer#6847](https://github.com/portainer/portainer/issues/6847)
* Improved how the installation page times out: [portainer/portainer#6740](https://github.com/portainer/portainer/issues/6740)
* Improved file type validation when selecting multiple files when deploying from Git repository
* Removed superfluous warning message for the Enable Change Window setting
* Fixed bug relating to environment status in home page: [portainer/portainer#6047](https://github.com/portainer/portainer/issues/6047)
* Improved concurrency in agent code to prevent race conditions: [portainer/portainer#6677](https://github.com/portainer/portainer/issues/6677)
* Improved concurrency in backend code to prevent race conditions: [portainer/portainer#6677](https://github.com/portainer/portainer/issues/6677)
* Fixed duplicate naming issue for registries: [portainer/portainer#6838](https://github.com/portainer/portainer/issues/6838)
* Fixed issue around user accessing agent environment after changing an invalid environment url to a valid one: [portainer/portainer#6824](https://github.com/portainer/portainer/issues/6824)
* Fixed issue with the menu when connecting to another environment fails: [portainer/portainer#6449](https://github.com/portainer/portainer/issues/6449)
* Updated registry form wording from Password to "Dockerhub access token" : [portainer/portainer#6308](https://github.com/portainer/portainer/issues/6308)
* Fixed text color for change window warning text
* Fixed an issue where the hover-over tooltip for nav menu items always just showed 'Settings' rather than the menu item text: [portainer/portainer#6779](https://github.com/portainer/portainer/issues/6779)
* Fixed issue where the green success notification was not showing up after deleting a custom app template: [portainer/portainer#6724](https://github.com/portainer/portainer/issues/6724)
* Improved UX for setting themes by removing save button: [portainer/portainer#6840](https://github.com/portainer/portainer/issues/6840)

### Edge

* Renamed Trust on first connect to "Waiting Room"
* Introduced the ability to pass env variables from local system to edge stacks for Kubernetes environments
* Created the ability for Automatic Edge Environment Creation (AEEC) within Portainer Server
* Introduced support for using credentials with private registries for edge stacks
* Resolved data race on stack deploy for edge agents: [portainer/portainer#6677](https://github.com/portainer/portainer/issues/6677)
* Added environment variable to the agent to adjust the probe timeout and interval: [portainer/agent#293](https://github.com/portainer/agent/issues/293)
* Introduce the ability to pass env variables from a local system on edge devices to the edge stack: [portainer/portainer#6832](https://github.com/portainer/portainer/issues/6832)
* Fixed issue with edge environments having faulty heartbeat on Edge Devices page: [portainer/portainer#6825](https://github.com/portainer/portainer/issues/6825)
* Improved concurrency in edge code to prevent race conditions: [portainer/portainer#6677](https://github.com/portainer/portainer/issues/6677)
* Fixed data race in poll service on Edge Agent: [portainer/portainer#6677](https://github.com/portainer/portainer/issues/6677)
* Resolved some race conditions with the edge agent: [portainer/portainer#6677](https://github.com/portainer/portainer/issues/6677)
* Resolved data race on tunnels for edge agents: [portainer/portainer#6677](https://github.com/portainer/portainer/issues/6677)
* Resolved data race with activity timer for edge agents: [portainer/portainer#6677](https://github.com/portainer/portainer/issues/6677)
* Fixed issue with displaying AMT device table for non-activated devices: [portainer/portainer#6835](https://github.com/portainer/portainer/issues/6835)
* Fixed minor UI issues in Edge devices page view around Action buttons: [portainer/portainer#6844](https://github.com/portainer/portainer/issues/6844)
* Fixed issue when creating edge job from file returning 404: [portainer/portainer#6826](https://github.com/portainer/portainer/issues/6826)

### Development

* Updated the Go library dependencies: [portainer/portainer#6777](https://github.com/portainer/portainer/issues/6777)
* Migrated AngularJS components to ReactJS: [portainer/portainer#6031](https://github.com/portainer/portainer/issues/6031)
* Reorganized the file structure of the agent installation yaml files: [portainer/portainer#6776](https://github.com/portainer/portainer/issues/6776)
* Removed the integration with Storidge clusters: [portainer/portainer#6512](https://github.com/portainer/portainer/issues/6512)

## Release 2.12.2

April 4, 2022

### Nomad

* Introduced Nomad integration
* Allows Nomad to be added as an environment in Portainer by using the Edge Agent
* Allows Edge Stacks to be deployed on Nomad as Nomad Jobs
* Allows Nomad Jobs and Tasks to be listed
* Allows Nomad logs and events to be viewed for Tasks

### Kubernetes

* Fixed issue where changing Portainer to HTTPS crashed Portainer
* Fixed issue around deploying in default namespace via manifest using the portainer namespace instead
* Fixed bug causing domain names to not displaying correctly under publish application options
* Fixed issue with first service naming having a suffix attached.
* Improved error message being displayed when deploying a malformed Kubernetes manifest from GitOps

### Portainer

* Fixed issue with GitOps automatic update
* Fixed issues around migration path for CE to BE
* Fixed missing operator role when migrating from 1.x
* Improved concurrency in edge code to prevent race conditions: [portainer/portainer#6677](https://github.com/portainer/portainer/issues/6677)

### Edge

* Resolved some race conditions with the Edge Agent

## Release 2.12.1

March 9, 2022

### Portainer

* Fixed bug where redeploying a stack causes an error and success message at the same time.
* Fixed bug that was preventing ability to edit application with persisted folder on Kubernetes.

## Release 2.12.0

March 8, 2022

### Breaking changes

* When OAuth is enabled, Portainer users can no longer use their Portainer internal password: [portainer/portainer#5889](https://github.com/portainer/portainer/issues/5889)
* Deploying a manifest without a namespace definition and selecting the Default namespace in Portainer may deploy the application into the portainer namespace in certain circumstances

### Kubernetes

* Added input validation for kubernetes workload names: [portainer/portainer#5363](https://github.com/portainer/portainer/issues/5363)
* Fixed issue where the Kube cluster resource stats had a rounding issue: [portainer/portainer#6472](https://github.com/portainer/portainer/issues/6472)
* Migrated to use the networking.k8s.io/v1 ingress API, available from Kubernetes v1.19: [portainer/portainer#6396](https://github.com/portainer/portainer/issues/6396)
* Allow Services to be managed for Kubernetes applications, which can be deployed within Portainer or outside of it: [portainer/portainer#5941](https://github.com/portainer/portainer/issues/5941)
* Restarting Portainer will no longer result in invalid kubeconfig credentials, which would have required the user to download a new kubeconfig file again: [portainer/portainer#5940](https://github.com/portainer/portainer/issues/5940)
* Provides a single process so that users can gain access to all their environments contexts from within the Portainer UI: [portainer/portainer#5945](https://github.com/portainer/portainer/issues/5945)
* Improved how a namespace gets selected when using Advanced deployment: [portainer/portainer#5557](https://github.com/portainer/portainer/issues/5557)
* Added warning that a secret will be created when adding registry access to a namespace: [portainer/portainer#5845](https://github.com/portainer/portainer/issues/5845)
* Fixed issue where selecting a Helm chart did not scroll to the top: [portainer/portainer#6146](https://github.com/portainer/portainer/issues/6146)
* Fixed issue when clearing Helm repo in global settings and added text notification in Helm charts page: [portainer/portainer#5996](https://github.com/portainer/portainer/issues/5996)
* Fixed issue where Helm charts fail to load in ARM cloud environments: [portainer/portainer#5937](https://github.com/portainer/portainer/issues/5937)
* Fixed issue where the kubectl shell wasn't working when Portainer runs on ARM64: [portainer/portainer#5723](https://github.com/portainer/portainer/issues/5723)
* Fixed bug so that Kubernetes terminology is used when deploying through Kubernetes: [portainer/portainer#6099](https://github.com/portainer/portainer/issues/6099)
* Fixed issue where error notice was coming up when deleting an application through kubeshell: [portainer/portainer#5939](https://github.com/portainer/portainer/issues/5939)
* Fixed issue where Portainer stacks were not being removed when removing a namespace: [portainer/portainer#5897](https://github.com/portainer/portainer/issues/5897)
* Fixed issue where standard users were unable to access the pod and node stats view: [portainer/portainer#5898](https://github.com/portainer/portainer/issues/5898)
* Fixed issue where the namespace details page showed an object object error: [portainer/portainer#5802](https://github.com/portainer/portainer/issues/5802)
* Fixed issue when selecting Cluster Setup in the menu: [portainer/portainer#6033](https://github.com/portainer/portainer/issues/6033)
* Fixed order of registries to be alphabetical in the select registry dropdown in namespaces: [portainer/portainer#6175](https://github.com/portainer/portainer/issues/6175)
* Fixed issue with publishing method defaulting to Ingress when changing to Cluster IP: [portainer/portainer#6190](https://github.com/portainer/portainer/issues/6190)

### Docker

* Introduced the ability to pull latest images when redeploying: [portainer/portainer#6155](https://github.com/portainer/portainer/issues/6155)
* Fixed issue where webhooks for services were accepting invalid tags: [portainer/portainer#6493](https://github.com/portainer/portainer/issues/6493)
* When updating a Swarm service and enabling Pull latest image, it would change the tag to latest: [portainer/portainer#6352](https://github.com/portainer/portainer/issues/6352)
* Fixed issue with displaying container template when connected to docker swarm in the app templates page view
* Fixed issue where updating the Stack always recreated the containers: [portainer/portainer#6306](https://github.com/portainer/portainer/issues/6306)
* Added the ability to filter the Swarm services published ports column: [portainer/portainer#6161](https://github.com/portainer/portainer/issues/6161)
* Added a warning when the same Swarm secret is assigned multiple times to a service: [portainer/portainer#2821](https://github.com/portainer/portainer/issues/2821)
* Added the option to detach Stacks deployed from Git to make them editable: [portainer/portainer#5748](https://github.com/portainer/portainer/issues/5748)
* Removed the ability to edit the Portainer container: [portainer/portainer#5121](https://github.com/portainer/portainer/issues/5121)
* Fixed issue where an error message would not be shown when failing to pull an image: [portainer/portainer#6239](https://github.com/portainer/portainer/issues/6239)
* Fixed issue where the default user for the container console was incorrectly auto filled: [portainer/portainer#6315](https://github.com/portainer/portainer/issues/6315)
* Fixed issue where uploading large files to a volume would fail: [portainer/portainer#4453](https://github.com/portainer/portainer/issues/4453)
* Fixed issue where stacks deployed from App Templates behaved as if they were deployed from Git: [portainer/portainer#5748](https://github.com/portainer/portainer/issues/5748)
* Fixed issue where stacks with environment variables in the networks section could not be removed: [portainer/portainer#5779](https://github.com/portainer/portainer/issues/5779)
* Allow the resource settings of a container to be updated without redeploying the container: [portainer/portainer#5906](https://github.com/portainer/portainer/issues/5906)
* Added support for .bz2 and .xz compression formats when importing Docker images: [portainer/portainer#5220](https://github.com/portainer/portainer/issues/5220)
* Enhancement of the Docker image import feature to support manually adding tags to the imported image: [portainer/portainer#5944](https://github.com/portainer/portainer/issues/5944)
* Improved how to change the image when editing a Service by pre-populating the fields in the UI: [portainer/portainer#5150](https://github.com/portainer/portainer/issues/5150)
* Fixed issue where automatic updates of stacks fail after restarting Portainer: [portainer/portainer#5914](https://github.com/portainer/portainer/issues/5914)
* Fixed issue where pull and redeploy button was not functioning as expected: [portainer/portainer#5948](https://github.com/portainer/portainer/issues/5948)
* Fixed UI issue when using a personal access token to deploy from Git: [portainer/portainer#5847](https://github.com/portainer/portainer/issues/5847)
* Fixed issue where certain docker events showed as Unsupported: [portainer/portainer#2717](https://github.com/portainer/portainer/issues/2717)
* Fixed issue with stack names when migrating from Swarm to docker standalone: [portainer/portainer#6139](https://github.com/portainer/portainer/issues/6139)
* Fixed issue where migrating a stack shows up twice: [portainer/portainer#5159](https://github.com/portainer/portainer/issues/5159)
* Fixed issue where using a webhook with an image registry running on a custom port did not work: [portainer/portainer#4526](https://github.com/portainer/portainer/issues/4526)
* Fixed issue where downloading container log files added extra carriage returns: [portainer/portainer#5312](https://github.com/portainer/portainer/issues/5312)
* Fixed issue where copying container log files added trailing commas: [portainer/portainer#4318](https://github.com/portainer/portainer/issues/4318)
* Fixed issue where the scale labels of the stats graph was showing multiple times: [portainer/portainer#5843](https://github.com/portainer/portainer/issues/5843)
* Fixed issue where stats were not working on windows containers: [portainer/portainer#5826](https://github.com/portainer/portainer/issues/5826)
* Fixed UI issue with empty stack dropdown when deploying an application via the form: [portainer/portainer#5848](https://github.com/portainer/portainer/issues/5848)
* Fixed issue with Custom Template on Docker being created when the file does not exist on a git repo: [portainer/portainer#6184](https://github.com/portainer/portainer/issues/6184)

### Portainer

* Fixed issue where upgrading from CE to BE failed due to missing RBAC roles
* Fixed trivy Helm and Portainer vulnerabilities relating to direct dependencies. [portainer/portainer#6342](https://github.com/portainer/portainer/issues/6342)
* Standard users will no longer be able to remove or export images. Also, Operators, Help Desk, and ready only users will no longer be able to export images.
* When changing the user password the user gets redirected to the login page: [portainer/portainer#6456](https://github.com/portainer/portainer/issues/6456)
* Fixed issue with default helm repo not populating in settings page
* Fixed ability for a Standard User to start/stop stacks [portainer/portainer#6369](https://github.com/portainer/portainer/issues/6369)
* Removed the integration with Storidge clusters: [portainer/portainer#6512](https://github.com/portainer/portainer/issues/6512)
* Changed the default Microsoft OAuth logout URL: [portainer/portainer#6405](https://github.com/portainer/portainer/issues/6405)
* Portainer users can no longer use their Portainer internal password when OAuth is enabled: [portainer/portainer#5889](https://github.com/portainer/portainer/issues/5889)
* Option to encrypt values in Portainer database: [portainer/portainer#6412](https://github.com/portainer/portainer/issues/6412)
* Added the ability to override the "Force HTTPS only" option: [portainer/portainer#6126](https://github.com/portainer/portainer/issues/6126)
* Supporting the ability for Portainer to run inside a subpath: [portainer/portainer#3901](https://github.com/portainer/portainer/issues/3901)
* Updated the defaults for the Git authentication toggles: [portainer/portainer#6406](https://github.com/portainer/portainer/issues/6406)
* Fixed display issue for environment tags in the Home page view [portainer/portainer#6276](https://github.com/portainer/portainer/issues/6276)
* Fixed issue where scrollbars would show in confirmation dialogs: [portainer/portainer#6257](https://github.com/portainer/portainer/issues/6257)
* Fixed issue where the `--sslcert` flag was being ignored: [portainer/portainer#6021](https://github.com/portainer/portainer/issues/6021)
* The ability for users to easily interact with the Portainer API through the use of Personal Access Tokens: [portainer/portainer#813](https://github.com/portainer/portainer/issues/813)
* Automatically sync Portainer dark/light theme with the browser dark/light theme settings: [portainer/portainer#5753](https://github.com/portainer/portainer/issues/5753)
* Fixed issue where the CPU and memory were not shown on the Home screen: [portainer/portainer#6143](https://github.com/portainer/portainer/issues/6143)
* Added confirmation modal when deleting an Environment: [portainer/portainer#5952](https://github.com/portainer/portainer/issues/5952)
* Fixed issue where removing an environment did not update the tree: [portainer/portainer#6127](https://github.com/portainer/portainer/issues/6127)
* Fixed issue where the DockerHub anonymous registry was being used instead of one with an account: [portainer/portainer#5896](https://github.com/portainer/portainer/issues/5896)
* Fixed issue where environment displayed as offline after starting Portainer: [portainer/portainer#5732](https://github.com/portainer/portainer/issues/5732)
* Fixed issue where the custom logo settings showed incorrectly in the UI: [portainer/portainer#4437](https://github.com/portainer/portainer/issues/4437)
* Fixed issue where uploading a backup file could not select a file on Mac: [portainer/portainer#5357](https://github.com/portainer/portainer/issues/5357)
* Fixed issue where apple touch Portainer icon had non standard image dimensions [portainer/portainer#5887](https://github.com/portainer/portainer/issues/5887)
* Fixed issue with widget header not displaying correctly for application settings: [portainer/portainer#6191](https://github.com/portainer/portainer/issues/6191)

### Edge

* Introduce the ability to pass env variables from a local system on edge devices to the edge stack
* Fixed minor UI behavior with toggles in Edge Compute settings view
* Fixed issue with displaying AMT device table for non-activated devices
* Fixed minor UI issues in Edge devices page view around Action buttons
* Introduced the ability to control and interact with OpenAMT: devices [portainer/portainer#6444](https://github.com/portainer/portainer/issues/6444)
* Introduce the ability to add edge devices through FDO: [portainer/portainer#6445](https://github.com/portainer/portainer/issues/6445)
* Added behavior for Edge agents to reject connections if not connected to within 72hrs: [portainer/portainer#6420](https://github.com/portainer/portainer/issues/6420)
* Optimize disk performance for Edge Agent [portainer/portainer#6455](https://github.com/portainer/portainer/issues/6455)
* Fixed issues with the Edge Agent reverse tunnel timing out: [portainer/portainer#5725](https://github.com/portainer/portainer/issues/5725)
* Fixed issue where the URL of an Environment would change to localhost: [portainer/portainer#5803](https://github.com/portainer/portainer/issues/5803)

### Registry

* Fixed issue with duplicating registries during upgrade process. [portainer/portainer#6062](https://github.com/portainer/portainer/issues/6062)
* Bring users the ability to use Amazon Elastic Container Registry: [portainer/portainer#1533](https://github.com/portainer/portainer/issues/1533)

### ACI

* Fixed issue where ACI stopped working when the number of exposed ports and container ports were different: [portainer/portainer#5335](https://github.com/portainer/portainer/issues/5335)

### Development

* Upgraded golang version to 1.17 [portainer/portainer#6342](https://github.com/portainer/portainer/issues/6342)
* Updated the Swagger documentation: [portainer/portainer#6019](https://github.com/portainer/portainer/issues/6019)
* Deprecated EndpointProvider in the code and moving away from its use: [portainer/portainer#5524](https://github.com/portainer/portainer/issues/5524)
* Introduced ReactJS support in the frontend: [portainer/portainer#6031](https://github.com/portainer/portainer/issues/6031)
* Updated docker and kubernetes library dependencies: [portainer/portainer#6137](https://github.com/portainer/portainer/issues/6137)
* Updated the Swagger documentation: [portainer/portainer#5338](https://github.com/portainer/portainer/issues/5338)
* Added logging to migrations: [portainer/portainer#6183](https://github.com/portainer/portainer/issues/6183)

## Release 2.10.0

November 15, 2021

### Known issues

* Both Portainer and the Agent need to be upgraded at the same time: [portainer/agent#187](https://github.com/portainer/agent/issues/187)
* Restarting Portainer will invalidate all downloaded Kubeconfig files: [portainer/portainer#5574](https://github.com/portainer/portainer/issues/5574)
* Access can not be assigned to registries when defining multiple registries with the same URL
* Browser cache causes UI abnormalities after upgrading from a prior version. Force a cache refresh (Ctrl-Shift-R) to remedy

### Breaking changes

*   Default HTTPS support has been added: [portainer/portainer#5462](https://github.com/portainer/portainer/issues/5462)

    As a consequence the `--ssl` flag has been deprecated. If you are using the `--sslcert` and `--sslkey` flags, then after the upgrade port `9000` will serve `http` and port `9443` will serve `https` with the provided certificate. To retain the old behavior consider using the port mapping `-p 9000:9443` instead.
* The `/stacks` API has renamed from `ComposeFilePathInRepository` to `ComposeFile`, and the non-mandatory fields `AdditionalFiles` and `AutoUpdate` were added: [portainer/portainer#5461](https://github.com/portainer/portainer/issues/5461)

### Security

* It is advisable to upgrade to this version, since some security improvements have been made with regards to embedding images: [portainer/portainer#5805](https://github.com/portainer/portainer/issues/5805)

### Kubernetes

* Introduced the ability to keep the deployments of stacks and applications in sync with the definitions in Git
* Introduced the ability to open a shell in Portainer to use kubectl: [portainer/portainer#5574](https://github.com/portainer/portainer/issues/5574)
* Introduced the ability to download a kubeconfig file and use Portainer as a proxy: [portainer/portainer#5574](https://github.com/portainer/portainer/issues/5574)
* Introduced the ability to install Helm charts: [portainer/portainer#5479](https://github.com/portainer/portainer/issues/5479)
* Introduced the ability to use any public Helm repository: [portainer/portainer#5480](https://github.com/portainer/portainer/issues/5480)
* Introduced the ability to automatically sync a manifest from a git repository: [portainer/portainer#5494](https://github.com/portainer/portainer/issues/5494)
* Introduced a visual indicator for applications to see if they're fully replicated: [portainer/portainer#5718](https://github.com/portainer/portainer/issues/5718)
* Introduced the ability to filter Kubernetes applications by type: [portainer/portainer#5726](https://github.com/portainer/portainer/issues/5726)
* Introduced the ability to remove all workloads of a manifest based deployment: [portainer/portainer#5715](https://github.com/portainer/portainer/issues/5715)
* Added the ability to display Helm chart deployments in the applications list: [portainer/portainer#5478](https://github.com/portainer/portainer/issues/5478)
* Added the ability to update and redeploy an application created from a git repository: [portainer/portainer#5486](https://github.com/portainer/portainer/issues/5486)
* Added support for deploying images stored on private registries for Docker and Kubernetes: [portainer/portainer#4393](https://github.com/portainer/portainer/issues/4393)
* Introduced the ability to mark and unmark namespaces as system: [portainer/portainer#4389](https://github.com/portainer/portainer/issues/4389)
* Added functionality to define a manifest as custom template: [portainer/portainer#5489](https://github.com/portainer/portainer/issues/5489)
* Added the ability to deploy a manifest from a URL: [portainer/portainer#5556](https://github.com/portainer/portainer/issues/5556)
* Added memory and CPU usage indicators to the namespace and cluster details: [portainer/portainer#5460](https://github.com/portainer/portainer/issues/5460)
* Added status information to list of namespaces: [portainer/portainer#5555](https://github.com/portainer/portainer/issues/5555)
* Added Pod IP address information to the application details: [portainer/portainer#5713](https://github.com/portainer/portainer/issues/5713)
* Added input validation when adding an ingress: [portainer/portainer#5716](https://github.com/portainer/portainer/issues/5716)
* Improved the validation of resource allocation available on any of the nodes when adding an application: [portainer/portainer#5530](https://github.com/portainer/portainer/issues/5530)
* Improved UI so that accessing the advanced deployment functionality is similar to accessing the form: [portainer/portainer#5558](https://github.com/portainer/portainer/issues/5558)
* Renamed configuration and the networking area in the UI: [portainer/portainer#5804](https://github.com/portainer/portainer/issues/5804)
* Improved UI for the metrics API toggle in the cluster setup: [portainer/portainer#5508](https://github.com/portainer/portainer/issues/5508)
* Removed validation of any ingresses that are already in use in other namespaces: [portainer/portainer#5526](https://github.com/portainer/portainer/issues/5526)
* Introduced the ability to use Edge Stacks on Kubernetes via edge agents: [portainer/portainer#5472](https://github.com/portainer/portainer/issues/5472)
* Added warning that a secret will be created when adding registry access to a namespace: [portainer/portainer#5845](https://github.com/portainer/portainer/issues/5845)
* Fixed issue where the metrics server API was being queried when disabled: [portainer/portainer#5523](https://github.com/portainer/portainer/issues/5523)
* Fixed issue where the node events would not be showing: [portainer/portainer#5474](https://github.com/portainer/portainer/issues/5474)
* Fixed issue where applications deployed via Helm in Portainer were marked as external: [portainer/portainer#5727](https://github.com/portainer/portainer/issues/5727)
* Fixed issue where the kubectl shell would close when performing other actions: [portainer/portainer#5721](https://github.com/portainer/portainer/issues/5721)
* Fixed issue where the kubectl shell wasn't working when Portainer runs on ARM64: [portainer/portainer#5723](https://github.com/portainer/portainer/issues/5723)
* Fixed issue where the cluster status was incorrectly shown: [portainer/portainer#5293](https://github.com/portainer/portainer/issues/5293)
* Fixed issue where the application details incorrectly showed how it was deployed : [portainer/portainer#5728](https://github.com/portainer/portainer/issues/5728)
* Fixed issue where standard users were unable to access the pod and node stats view: [portainer/portainer#5898](https://github.com/portainer/portainer/issues/5898)
* Fixed issue where editing an application could not expose it via Ingress: [portainer/portainer#5915](https://github.com/portainer/portainer/issues/5915)
* Fixed issue when clearing Helm repo in global settings and added text notification in Helm charts page: [portainer/portainer#5996](https://github.com/portainer/portainer/issues/5996)
* Fixed issue where Helm charts fail to load in ARM cloud environments: [portainer/portainer#5937](https://github.com/portainer/portainer/issues/5937)
* Fixed issue where the namespace details page showed an object object error: [portainer/portainer#5802](https://github.com/portainer/portainer/issues/5802)
* Fixed issue where Environment variables with empty values are not showing when editing a Kubernetes application
* Fixed issue where standard users could not see the quota set in the namespace details page

### Docker

* Introduced the ability to keep the deployments of stacks and applications in sync with the definitions in Git
* Introduced the ability to automatically sync a stack from a git repository: [portainer/portainer#5461](https://github.com/portainer/portainer/issues/5461)
* Introduced the ability to use stacks on docker standalone on ARM64: [portainer/portainer#4776](https://github.com/portainer/portainer/issues/4776)
* Introduced the ability to use Edge Stacks on ARM64: [portainer/portainer#4776](https://github.com/portainer/portainer/issues/4776)
* Added support for deploying images stored on private registries for Docker and Kubernetes: [portainer/portainer#4393](https://github.com/portainer/portainer/issues/4393)
* Added the ability to edit a stopped stack: [portainer/portainer#4944](https://github.com/portainer/portainer/issues/4944)
* Added the ability to edit environment variables for stacks on docker standalone: [portainer/portainer#3441](https://github.com/portainer/portainer/issues/3441)
* Docker container stats graphs now support cgroups v2: [portainer/portainer#4818](https://github.com/portainer/portainer/issues/4818)
* Improved how to change the image when editing a Service by pre-populating the fields in the UI: [portainer/portainer#5150](https://github.com/portainer/portainer/issues/5150)
* Fixed issue where all images regardless of their tag would be pulled: [portainer/portainer#4870](https://github.com/portainer/portainer/issues/4870)
* Fixed issue where volumes would lose their access control settings: [portainer/portainer#4851](https://github.com/portainer/portainer/issues/4851)
* Fixed issue where standard users were unable to browse volumes created by stacks: [portainer/portainer#4929](https://github.com/portainer/portainer/issues/4929)
* Fixed issue where ports would show for IPv4 as well as IPv6: [portainer/portainer#5038](https://github.com/portainer/portainer/issues/5038)
* Fixed issue where `container_name` validation would not take stopped containers into account: [portainer/portainer#5522](https://github.com/portainer/portainer/issues/5522)
* Fixed issue where editing a stack would warn about the container name being in use: [portainer/portainer#5130](https://github.com/portainer/portainer/issues/5130)
* Fixed issue where navigating away incorrectly showed a changes not saved popup: [portainer/portainer#5512](https://github.com/portainer/portainer/issues/5512)
* Fixed issue where the stack name would contain spaces or upper case characters: [portainer/portainer#5153](https://github.com/portainer/portainer/issues/5153)
* Fixed issue where the UI would incorrectly report that an image was successfully pulled: [portainer/portainer#3123](https://github.com/portainer/portainer/issues/3123)
* Fixed issue where the Stack editor would not always load its content: [portainer/portainer#5102](https://github.com/portainer/portainer/issues/5102)
* Fixed issue where environment variables were incorrectly showing when the value contained an equals sign: [portainer/portainer#5395](https://github.com/portainer/portainer/issues/5395)
* Fixed issue where the browser console would show errors in the container and image details view: [portainer/portainer#5511](https://github.com/portainer/portainer/issues/5511)
* Fixed issue where dashes and underscores in stack names were being removed: [portainer/portainer#5759](https://github.com/portainer/portainer/issues/5759)
* Fixed UI issue where adding a Service with a mix of TCP and UDP was being prevented: [portainer/portainer#5521](https://github.com/portainer/portainer/issues/5521)
* Fixed issue where images could be used in custom templates notes: [portainer/portainer#5805](https://github.com/portainer/portainer/issues/5805)
* Fixed issue where automatic updates would keep polling when the user that created the stack is removed: [portainer/portainer#5719](https://github.com/portainer/portainer/issues/5719)
* Fixed issue where automatic updates of stacks fail after restarting Portainer: [portainer/portainer#5914](https://github.com/portainer/portainer/issues/5914)
* Fixed issue where stack names were not being validated when using custom templates: [portainer/portainer#5841](https://github.com/portainer/portainer/issues/5841)
* Fixed issue where stats were not working on windows containers: [portainer/portainer#5826](https://github.com/portainer/portainer/issues/5826)
* Fixed issue where the scale labels of the stats graph was showing multiple times: [portainer/portainer#5843](https://github.com/portainer/portainer/issues/5843)
* Fixed UI issue when using a personal access token to deploy from Git: [portainer/portainer#5847](https://github.com/portainer/portainer/issues/5847)
* Fixed UI issue with empty stack dropdown when deploying an application via the form: [portainer/portainer#5848](https://github.com/portainer/portainer/issues/5848)
* Fixed issue where migrating a stack shows up twice: [portainer/portainer#5159](https://github.com/portainer/portainer/issues/5159)
* Fixed issue where switching from docker standalone to swarm would show duplicate stacks

### Portainer

* Added automatic updates of stacks and applications to the activity logs
* Introduced the ability to define a time based change window in which automatic updates of stacks and applications can take place
* Introduced the ability to automatically set OAuth users as a Portainer Admin
* Introduced the ability to automatically set LDAP users as a Portainer Admin
* Added a Portainer and Agent Juju Charm to the Charmhub marketplace
* Introduced dark theme and high contrast mode: [portainer/portainer#5493](https://github.com/portainer/portainer/issues/5493)
* Introduced the ability to access Portainer via HTTPS: [portainer/portainer#5462](https://github.com/portainer/portainer/issues/5462)
* Renamed Endpoints to Environments in the UI: [portainer/portainer#5492](https://github.com/portainer/portainer/issues/5492)
* Improved the menu UI to indicate the existence of sub items: [portainer/portainer#5528](https://github.com/portainer/portainer/issues/5528)
* Improved UI how to add environments to Portainer when doing a new installation: [portainer/portainer#5477](https://github.com/portainer/portainer/issues/5477)
* Added functionality to copy error messages from toast notifications: [portainer/portainer#5720](https://github.com/portainer/portainer/issues/5720)
* Improved how a Portainer upgrade can be rolled back: [portainer/portainer#5482](https://github.com/portainer/portainer/issues/5482)
* Improved UI where the table background wasn't working very well in dark mode: [portainer/portainer#5714](https://github.com/portainer/portainer/issues/5714)
* Fixed issue where Git content could not be cloned when Portainer is behind a proxy: [portainer/portainer#3286](https://github.com/portainer/portainer/issues/3286)
* Fixed issue where the SSL certificates were not included in the Portainer backup: [portainer/portainer#5497](https://github.com/portainer/portainer/issues/5497)
* Fixed issue where editing an endpoint results in errors: [portainer/portainer#5318](https://github.com/portainer/portainer/issues/5318)
* Fixed upgrade issue where disconnected endpoints caused the upgrade to fail: [portainer/portainer#5764](https://github.com/portainer/portainer/issues/5764)
* Fixed issue with the layout of the add Environment Wizard: [portainer/portainer#5801](https://github.com/portainer/portainer/issues/5801)
* Fixed issue where the custom logo was not used in all places: [portainer/portainer#5447](https://github.com/portainer/portainer/issues/5447)
* Fixed issue where the DockerHub anonymous registry was being used instead of one with an account: [portainer/portainer#5896](https://github.com/portainer/portainer/issues/5896)
* Fixed issue where upgrade fails: [portainer/portainer#5969](https://github.com/portainer/portainer/issues/5969)
* Fixed issue where the Quick Setup wizard wasn't showing correctly when using the dark theme: [portainer/portainer#5842](https://github.com/portainer/portainer/issues/5842)
* Fixed issue where uploading a backup file could not select a file on Mac: [portainer/portainer#5357](https://github.com/portainer/portainer/issues/5357)
* Fixed issue where the URL of an Environment would change to localhost: [portainer/portainer#5803](https://github.com/portainer/portainer/issues/5803)
* Fixed issue where RBAC settings would be retained after removing an Environment from Portainer
* Fixed issue where certificates would end up in the activity logs
* Fixed issue when exporting activity logs as CSV without a data range set
* Added a build for Windows Server 20H2: [portainer/portainer#4971](https://github.com/portainer/portainer/issues/4971)
* Added a build for Windows Server 21H2: [portainer/portainer#5763](https://github.com/portainer/portainer/issues/5763)

### Registries

* Improved UI to provide information for correctly using a ProGet registry: [portainer/portainer#5510](https://github.com/portainer/portainer/issues/5510)
* Fixed UI issue where the registry list incorrectly showed that there's no registry available: [portainer/portainer#5731](https://github.com/portainer/portainer/issues/5731)

### ACI

* Fixed issue where ACI stopped working when the number of exposed ports and container ports were different: [portainer/portainer#5335](https://github.com/portainer/portainer/issues/5335)
* Fixed issue where ACI would show errors when a resource group had multiple containers: [portainer/portainer#5335](https://github.com/portainer/portainer/issues/5335)

### Edge

* Introduced the ability to use Edge Stacks on Kubernetes via Edge Agents: [portainer/portainer#5472](https://github.com/portainer/portainer/issues/5472)
* Introduced the ability to re-associate an edge endpoint to a new Edge Agent: [portainer/portainer#5473](https://github.com/portainer/portainer/issues/5473)
* Improved the REST API access of the Edge Agent in Docker standalone: [portainer/agent#187](https://github.com/portainer/agent/issues/187)
* Fixed issue where the heartbeat indicator was not reliable: [portainer/portainer#5569](https://github.com/portainer/portainer/issues/5569)
* Fixed issues with the Edge Agent reverse tunnel timing out: [portainer/portainer#5725](https://github.com/portainer/portainer/issues/5725)

### Development

* Added the ability to query the endpoints by type through the Portainer API: [portainer/portainer#4786](https://github.com/portainer/portainer/issues/4786)
* Integrated with Logrus for the internal logging mechanism: [portainer/portainer#5509](https://github.com/portainer/portainer/issues/5509)
* Updated the Golang version to 1.16: [portainer/portainer#5463](https://github.com/portainer/portainer/issues/5463)
* Improved the Portainer API documentation for adding users: [portainer/portainer#5136](https://github.com/portainer/portainer/issues/5136)
* Fixed inconsistencies in the Portainer API documentation: [portainer/portainer#5527](https://github.com/portainer/portainer/issues/5527)
* Updated the Swagger documentation: [portainer/portainer#5338](https://github.com/portainer/portainer/issues/5338)

## Release 2.7.0

July 29, 2021

### **Docker**

* Added the ability to update and redeploy a stack created from a git repository
* Added I/O usage to the container statistics
* Enhanced environment variables UI/UX for Docker
* sysctl options are available when creating a container
* Show the number of Swarm nodes for the endpoint on the Home page
* Show how many Docker pulls are remaining for DockerHub to avoid exceeding the quota
* Introduced support for compose version 3.8 on docker swarm environments
* Display the container IP address(es) in the list of containers
* Improved layout of the toggles on the create container setting tab
* For Docker Standalone, prevent a stack from being created if the Compose has a container\_name that already exists
* Creating a container from a DockerHub image will show a search button in the UI
* Fixed issue where deploying a stack from Git did not work for Azure DevOps
* Fixed issue where stacks with a status of 0 are hidden in the UI
* Fixed issue where pulling a large image is failing when using an Agent due to a timeout
* Fixed issue where listing the services with Auto-refresh on collapses all services after refresh
* Fixed issue where dash characters got removed from the stack name on Docker Standalone
* Fixed issue where access control management via labels was not fault tolerant
* Fixed issue where the label showing the default location of secrets was incorrect for Windows
* Fixed typo in the error message "Unable to start stack"

### **Registries**

* Added ProGet as a specific registry type when adding a registry
* Fixed issue where pushing to a quay.io registry failed due to not including the username in the quay registry URL

### **Templates**

* Fixed issue where creating a custom template from uploading a compose file failed
* Fixed issue where switching custom template in the template tab of stack create view doesn't update editor
* Fixed issue with an invalid template documentation URL in the Settings

### **Volumes**

* Added validation to prevent adding empty mount to an existing service
* Fixed issue with the MountType and nfsvers when creating NFS4 volumes
* Fixed issue where editing the properties of volumes on a service did not enable the apply button

### **Kubernetes**

* Introduced the ability to deploy a manifest from a git repository when using advanced deployment
* The advanced deployment feature has been made available to standard users
* Introduced a summary of Kubernetes actions when deploying a Kubernetes resource
* Added the ability to display realtime node metrics in Kubernetes
* Added functionality to allow multiple ingress networks per kubernetes namespace, with a differing config per ingress
* Added the ability to redeploy an externally deployed application
* Added the ability to expand the YAML tab of a Kubernetes application to full size
* Added the ability to cordon/uncordon/drain nodes
* Added a warning in the placement tab when an application can't be scheduled on the cluster
* Renamed Resource Pools to Namespaces in the UI
* Improved UI for the placement policies when creating an application
* Improved how application image names are shown
* Form validation has been added for Configuration keys
* Environment variable are sorted alphabetically to improve the readability
* Display the ImagePull policy in the details of an application
* Default to the kube-system namespace in the advanced deployment view on ARM
* Fixed minor UI inconsistency when creating an application with an ingress
* Fixed issue with the UI layout when creating an application with ingress
* Fixed issue where updating the Kubernetes endpoint URL did not get persisted
* Fixed issue where the endpoint url is not updated when updating a kubernetes local endpoint
* Fixed issue where renaming the endpoint of a kubernetes agent breaks the endpoint
* Fixed issue where environment variables with empty values are not showing when editing a kubernetes application
* Fixed issue where environment variable validation when creating an application was too restrictive
* Fixed issue where creating an application with two different ingresses incorrectly populates the hostname UI fields
* Fixed issue where an application with persisted data can't update, after the storage option is disabled in the cluster settings
* Fixed issue where adding an ingress route is not prevented when editing an application with existing ingress route and ingress is disabled
* Fixed issue where adding an application does not allow Global to be set

### **ACI**

* Fixed issue where ACI stops working after persistence or networking gets added

### **Edge**

* Added the ability to deploy Edge stacks on Docker standalone Edge endpoints
* Show the status of the edge agent check-in on the home page dashboard
* Hide the webhook UI in the service creation view of an edge endpoint, since it's not applicable
* Fixed issue where accessing a down Kubernetes Edge endpoint should redirect the user to the home view

### **Portainer**

* Added the ability to sync Portainer teams with group memberships provided via OAuth
* Added SSO support for OAuth and do not enforce a login prompt. Use `<portainer_url>/#!/internal-auth` to login with internal admin.
* Added the ability to manage orphaned stacks when Portainer has the compose file
* Added the option to specify the local socket location when adding a docker endpoint
* Search filters are retained within the browser session
* Properly expose backend error when using image management features
* Prevent web editor related views from being accidentally closed
* Improved descriptions for Portainer initialization errors
* Disable sysctl settings for non-administrators incorrectly defaults to being on
* Fixed issue where the File select windows gets shown when pressing enter in text fields
* Fixed issue where restoring Portainer from a backup file fails in certain circumstances related to the activity logs
* Fixed issue where a custom snapshot interval cannot be changed
* Fixed issue with incorrect Windows agent deployment command in the agent endpoint creation tab

### **Podman**

* Introduced initial experimental support for Podman. Known limitations are listed in https://github.com/portainer/portainer/issues/5188

### **Development**

* Introduce buildx to support Windows 1903+ Base Images
* Added the ability to debug through VSCode
* Added check for missing angularJS inject annotation
* Removed grunt-karma ang grunt-html2js dependencies
* Fixed issue where webpack complains about charset source maps
* Fixed issue where babel complains about missing core-js dependency

### **Known Issues**

* Logging into Portainer as a Standard User fails to load home page when using 'microk8s v1.21.3-3+6343a564e351b0'
* Host Management features do not work on Windows Hosts [#4450](https://github.com/portainer/portainer/issues/4450)
* Host Browser function does not work for Non-Admin users.

## Release 2.4.0

May 4, 2021

### **Kubernetes​**

* Pods without workloads are now displayed as applications
* Improved UI/UX of configurations for creation / edition
* Introduced request of confirmation upon volume removal
* Introduced the advanced deployment panel to each resource list view
* Updated validation to prevent a user from exposing an application over an external load balancer with mixed protocols
* Introduced the ability to display the access policy associated to the storage of a volume
* Clarified advanced deployment feature
* Clarified sensitive configuration creation
* Clarified ingress controller configuration in the cluster setup view
* Renamed the create entry from file button when creating a configuration
* Improved validation warnings in the application creation / edition views
* Removed extra whitespace in stacks and storage datatables
* Fixed issue with access management feature on resource pools
* Fixed issue with ability to retrieve configs when a config is a binary file
* Fixed issue with advanced deployment feature on agent and Edge agent endpoints
* Fixed an issue that would mark a sensitive configuration as external without owner after an update
* Fixed issue with access to configuration details view for a configuration containing binary data
* Fixed labels to display system labels first in the node details view
* Fixed refresh issue on the view with the YAML panel selected
* Fixed invalid display issue when accessing the load balancer panel from the application panel
* Fixed issue when accessing the cluster setup incorrectly expanding the Endpoint sidebar
* Fixed issue with exposed configuration keys over filesystem inside an application not being applied
* Fixed issue when Adding a key to existing used configuration that would throw an error when editing an application using that configuration
* Fixed an issue with the form validation in the configuration creation view
* Fixed issue with resource pool “created” attribute not showing actual creation time
* Fixed issue with ability to apply a note to a Pod type application
* Fixed issue with creating Kubernetes resources with a username longer than 63 characters
* Fixed issue with special characters in usernames when creating Kubernetes resources
* Fixed issue with ability to retrieve config map error when trying to manager newly create resource pool​

### **Activity Logging ​**

* Introduced user authentication activity logging
* Introduced user activity logging​

### **RBAC ​**

* Introduced new RBAC “Operator” Role
* Fixed issue with user in 2 team with mix of helpdesk & endpoint admin resulting in the user having permissions of endpoint admin​

### **Registries ​**

* Fixed issue causing Portainer to forget the password associated to a registry after an update
* Fixed issue preventing the registry manager feature to work properly with a ProGet registry
* Improved description for advanced mode usage with private registries​

### **Swarm ​**

* Introduced validation to prevent adding a mount with nothing filled to and exiting service
* Fixed issue in service creation, switching to bind mode from volume mode with a volume selected fills the host field with {object Object}​

### **Stacks ​**

* Introduced support for creating stacks with the same name across different endpoints
* Introduced extra stack information: creation, last update time and user who created the stack
* Minor UX change for the start/stop stack action
* Fixed issue with ability to use private registries with Standalone stacks
* Fixed issue showing editor tab on limited stacks when it should not
* Fixed issue when editing a stack, hitting backspace or delete keys with contents of web editor selected hides the entire editor UI element
* Fixed issue with stack create via API with a regular user account are incorrectly marked as administrator only
* Fixed issue of error being displayed when creating a stack on docker standalone despite the stack is created
* Fixed issue of stacks being created via API incorrectly marked private with no owner​

### **Docker ​**

* Introduced support for Compose > v2 when deploying a stack on a Docker standalone environment
* Introduced the ability to download log file from Docker container/service views
* Display labels in Image Details
* Clarify the description of the restrict external access to the network property when creating a network​

### **User Management ​**

* Automatically lowercase username when authenticating users
* Update the authentication UX to put an emphasis on OAuth when OAuth is enabled​

### **Portainer**

* Introduced the ability to backup / restore Portainer
* Fixed issue of version not being shown correctly after update
* Support starting Portainer without having to specify any endpoint​

### **ACI**

* Introduced RBAC to ACI
* Introduced UAC to ACI​

### **Minor Changes​**

* Removed the new version check
* Changed the license server errors to be a silent fail for offline environments
* Added JS source map for Portainer UI

## Release 2.0.1

February 22, 2021

### **Fixes**

* **Fix an issue preventing a user from creating Kubernetes resources if they have a `@` character in their username**\
  Users with a `@` character in their username were not able to create the following Kubernetes resources:
  * Resource pool
  * Application
  * Configuration
* **Fix platform issues with the Docker image for Portainer Business**\
  The Docker image can now be successfully deployed on the following platforms:
  * Linux ARM64
  * Linux ARM
* **Minor update to the license server mechanism**\
  The license server mechanism has been updated.

## Release 2.0.0

December 3, 2020

Initial release of Portainer Business
