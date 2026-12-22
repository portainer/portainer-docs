# Settings

Settings holds the configuration that applies to the whole installation and is only available to administrators. Portainer-IDP stores these settings in Portainer's add-on configuration, not in the Helm chart, so installing the add-on asks for no values.

## Edge Admin credential

Portainer-IDP deploys every Edge Stack and Edge Group with one Portainer account that has the Edge Administrator role. This card manages that account's access token. See [Architecture](../../architecture/overview.md#one-credential-checked-access) for why it works this way.

| Action                            | What it does                                                                                                                                                             |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Set up the Edge Admin account** | Creates a Portainer user named `portainer-idp-edge-admin` with the Edge Administrator role, creates an access token for it, checks the token works, and stores it.       |
| **Rotate credentials**            | Creates and checks a new token before revoking the old one, so deploys keep working throughout.                                                                          |
| **Save pasted key**               | Stores an access token you created yourself, pasted into **Edge Admin API key**, after checking it works. It must belong to an account with the Edge Administrator role; a full Portainer administrator's token is refused. |
| **Create a dedicated account**    | Shown when the stored key belongs to another account. Replaces it with the dedicated `portainer-idp-edge-admin` account.                                                 |
| **Test credential**               | Checks the stored credential again.                                                                                                                                      |

Versions before 0.4.0 accepted a full Portainer administrator's token. If yours is one, **Test credential** now reports it as unusable. Replace it with **Create a dedicated account**, or paste an Edge Administrator's token.

{% hint style="info" %}
When Portainer signs users in with LDAP or OAuth, it can't issue a token to a user created through its API, so the one-click setup isn't available. Create the account and its access token in Portainer, then paste the token.
{% endhint %}

## Undeployed manifests

Reports on manifest files that nothing deploys now run from [Doctor](doctor.md), only when you ask.

## System applications in Git

Where system applications, such as the Sealed Secrets controller, are committed: a Git repository, branch and folder only administrators write to. Choose **Change** to move it.

System applications already deployed keep their current file. See [Cluster Readiness](cluster-readiness.md#where-system-applications-live-in-git).

## Source hosts

The hosts [Source Deploy](../deploy.md#source-deploy) may read public repositories from, one per line. Only `https` URLs without credentials are accepted.

GitHub, GitLab and Bitbucket are read through their public APIs, and other hosts are treated as GitLab or Gitea compatible. Private and internal addresses are always refused, whatever the list says.

## Git identity hosts

People can name a self-hosted Git server as the **Host URL** of their [Git commit identity](../git-commit-identity.md#self-hosted-git-hosts) only if an administrator chose it. The host of a Git repository a deploy target uses, or of one in Portainer that only administrators can use, is allowed already, as are `github.com` and `gitlab.com`. List any others here, one per line, with the scheme, host and port, for example `http://gitea.internal:3000`. Only exact matches are allowed.

## Git hosts with an unverified certificate

Portainer-IDP checks the TLS certificate of every Git host it calls, because a personal access token is sent with each call. To use a self-hosted server with a self-signed or private certificate, list it here, one per line, with the scheme, host and port, for example `https://gitea.internal:8443`.

Versions before 0.4.0 didn't check certificates. After upgrading, calls to such a server are refused until you list it.

{% hint style="warning" %}
Anyone able to intercept traffic to a listed host can read the tokens sent to it. Prefer a certificate from a trusted authority.
{% endhint %}

## Helm chart values

These values of the add-on's Helm chart are optional. Portainer's install form has no fields for them.

{% hint style="warning" %}
If you set these on the Helm release yourself, Portainer puts them back to their defaults when it upgrades the add-on or saves its configuration. Set them again afterwards.
{% endhint %}

| Value | Default | What it does |
| --- | --- | --- |
| `resources` | Requests 50m CPU and 64Mi memory; limits 250m CPU and 512Mi memory | The pod's CPU and memory. Raise `resources.limits.memory` if the pod runs out of memory. |
| `networkPolicy.enabled` | `false` | Admits traffic to the add-on only from Portainer's pods. Needs a network plugin that enforces NetworkPolicy. |
| `networkPolicy.portainerNamespace`, `networkPolicy.portainerPodLabels` | `portainer`, `app.kubernetes.io/name: portainer` | Where Portainer's pods run. If these don't match your installation, turning the policy on cuts Portainer off from the add-on. |
| `networkPolicy.extraIngress` | Empty | Other sources to admit. |
| `trustedProxies` | Empty (trust any) | Addresses or CIDRs whose forwarded-address headers the [audit log](audit-log.md) believes. |
| `audit.*` | See [Retention](audit-log.md#retention) | How long the audit log keeps events. |

## Where other settings live

| Setting                            | Where it lives                                                                                                                                                                                   |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Encryption key**                 | Generated by the Helm chart on install, and kept across upgrades and uninstalls. It encrypts the personal access tokens users save. You never need to enter it.                                  |
| **Machine credential**             | Mounted into the add-on's pod by Portainer, as the Secret `portainer-idp-token`, whenever it installs, upgrades or repairs the add-on. It can only reach Portainer's add-on configuration store. |
| **Git commit identities**          | Each user's own, in the add-on's database with the token encrypted. See [Git commit identity](../git-commit-identity.md).                                                                        |
| **Chart hosts and curated charts** | On the [Helm Charts](helm-charts.md) page.                                                                                                                                                       |
| **Audit retention**                | Helm chart values. See [Audit log](audit-log.md#retention).                                                                                                                                      |
