# What's new in version 3.2

Portainer version 3.2 includes a number of new features, fixes and updates. For a full list of changes, please refer to our [release notes](release-notes.md).

### Short Term Support (STS) <a href="#short-term-support-sts" id="short-term-support-sts"></a>

3.2 is a Short Term Support, or "STS", release of Portainer. STS releases are intended to be an introduction of new features and functionality in Portainer, and while we do perform significant testing prior to release are not recommended for production use. For production, we recommend staying with the Long Term Support (LTS) releases. The features that appear in STS releases will, once refined and stable, be implemented in the next LTS release.&#x20;

You can read more about our release principles in our [lifecycle policy](https://docs.portainer.io/sts/start/lifecycle).

## New in this release <a href="#new-in-this-release" id="new-in-this-release"></a>

### See what's happening when Edge Stack deployments retry

When an Edge Stack has "Retry deployment" turned on and a deployment fails, the environment now shows a new Retrying status instead of staying Pending. The Environments tab shows the step that is failing and the latest error. The Edge Stacks list shows how many environments are retrying, and you can hover to see their errors.

Pending environments now show when the agent last checked in and whether the environment is down. This makes it easier to tell a slow deployment from a device that is offline. Integrations that poll Edge Stack status through the API should handle the new `Retrying` status value (14).

### More reliable remote Edge agent updates

A failed Edge update schedule now has a Retry action. It fills in a new schedule with only the environments that didn't update.

Schedules are also checked more closely before and after they run:

* A schedule is rejected if the agent or updater image doesn't exist in the selected registry.
* A schedule is rejected if the image tag doesn't match the target version.
* An update is only marked successful once the agent reports the target version.
* A slow image pull no longer causes an update to be marked failed.
* An environment with no update progress for 7 days no longer blocks new schedules for the rest of its group.

### Progress details for add-on operations

When you install, upgrade or uninstall an add-on, Portainer now shows what is happening and how long the operation has been running. It also warns you when the operation is taking longer than expected.

### Drag folders onto GitOps workflow artifacts

In 3.1 you could drag a single file onto a workflow artifact. You can now drag a whole folder from a source's file tree onto an existing artifact, or onto the artifacts column to create a new artifact.

### Cryptography aligned with CNSA 1.0

Portainer now uses stronger algorithms in several places:

* Session and kubeconfig tokens are signed with HMAC-SHA384 (previously HMAC-SHA256).
* Newly created API keys use a SHA-384 digest.
* The self-signed TLS certificates that Portainer and the Agent generate now use ECDSA P-384 keys. Previously Portainer used P-256 and the Agent used RSA-2048.

### Security hardening

This release includes a large number of security fixes, listed in full in the release notes. The Portainer UI's Content-Security-Policy is now tighter. The UI only loads scripts and fonts from the Portainer server, only sends network requests to it, and no longer loads any third-party scripts. Portainer and the Agent also log a warning at startup when `AGENT_SECRET` is not set.

{% hint style="warning" %}
**Before you upgrade:** 3.2 includes two breaking changes, one to custom template access control and one to Edge ID format. Review the Breaking Changes section of the [release notes](release-notes.md#release-3.2.0-sts) before upgrading.
{% endhint %}
