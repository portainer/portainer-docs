# Lifecycle policy

Portainer makes this policy public so customers and partners can effectively plan, deploy, and support their container management infrastructure effectively using Portainer. It is published in an effort to provide as much transparency as possible but Portainer has the discretion to make exceptions from this policy should that be in Portainer’s or our customer’s best interests.

Any release dates are provided for guidance only and the exact dates may change.

## The Portainer lifecycle

Portainer releases approximately follow a monthly cadence for minor releases (X.Y) which can introduce feature enhancements and new features but endeavor to maintain backward compatibility.

Micro or patch releases (X.Y.z) are released as needed and are limited to backward compatible bug fixes only.

Major versions (X) will be much less frequent, will include potential breaking changes, and may require an upgrade or migration process from previous versions.

All releases are cumulative - all previous enhancements and fixes are included in each release.

## Terminology

### Supported versus maintained

When we say “supported”, we are referring to the commercial support that is included with Portainer Business Edition subscriptions at the Scale and Enterprise level. This includes access to all STS and LTS releases and patches. Our [support terms](https://www.portainer.io/support-terms) have more detail on what is and isn’t covered by our support.

For Starter, Home & Student, our free Business Edition offerings, support is provided through our [community support channels](https://www.portainer.io/get-support-for-portainer).

The term “maintained” refers to the act of releasing updated versions of our releases, for example patches to resolve bugs or security issues. All editions of Business Edition will be maintained according to each release’s respective lifecycle.

Portainer always recommends updating to the latest version in the release stream to ensure you have the latest security fixes, bug fixes, and performance improvements. It is at Portainer’s discretion to backport fixes to any version outside of the supported version window.

### STS versus LTS

Portainer has two release streams, STS and LTS and it’s important you know the differences so you can choose accordingly.

#### **Short Term Support (STS) releases**

Short Term Support releases are identified with an “STS” suffix.

These are supported and maintained until the release of the next STS or LTS version. Use STS versions if you are interested in getting the latest features faster and don’t mind upgrading more frequently, and are fine with potential bugs that weren't picked up in testing.

{% hint style="info" %}
While we _do_ perform automated and manual testing on STS releases, the testing is not as intense as that done for our LTS releases.
{% endhint %}

#### **Long Term Support (LTS) releases**

Long Term Support releases are identified with an “LTS” suffix.

These releases are supported and maintained until the release of the next LTS version plus a three month migration window so are more suitable for environments where adding new features on a frequent basis is less desirable. They also undergo intense testing before release, more so than the STS releases.

{% hint style="info" %}
Portainer LTS releases focus less on new features and more on stability so Portainer recommends LTS releases for production workloads.
{% endhint %}

## Current and planned releases

Each stream (LTS and STS) will have a number of patch releases throughout its life. The current LTS release is highlighted in **bold**.

We aim to release a new version every month, with a new LTS release every 4 to 6 months. We support LTS releases for up to 9 months, but encourage you to always be on the latest LTS release to get our most up-to-date product.

{% hint style="info" %}
Portainer 2.45 LTS is an exception to the support policy - see [Extended Support for 2.45 LTS](lifecycle.md#extended-support-for-2.45-lts).
{% endhint %}

### Current releases

| Release      | Release Date    | End of support/maintenance                                           |
| ------------ | --------------- | -------------------------------------------------------------------- |
| **2.45 LTS** | **August 2026** |  **August 2027**[**\***](lifecycle.md#extended-support-for-2.45-lts) |
| 3.2 STS      | December 2026   | January 2027                                                         |

### Planned releases

We intend to release a new version every month, with a new LTS release (in bold below) every 4 to 6 months.

| Release     | Release Date      | End of support/maintenance |
| ----------- | ----------------- | -------------------------- |
| 3.3 STS     | January 2027      | February 2027              |
| **3.4 LTS** | **February 2027** | **November 2027**          |
| 3.5 STS     | March 2027        | April 2027                 |

<figure><img src="../.gitbook/assets/lifecycle-graph-202612.png" alt=""><figcaption></figcaption></figure>

Sitting on an older release that is no longer maintained or supported is strongly discouraged and users take full responsibility for doing so. Users are strongly encouraged to ensure they are running the latest patch release for a given stream.

## Extended support for 2.45 LTS

Portainer 2.45 LTS is the final release of Portainer 2.x. Portainer 3 is a major version that includes breaking changes, so we are extending support for 2.45 beyond our standard LTS lifecycle.

Support for 2.45 is tied to the release of the first Portainer 3 LTS, not to a fixed date. Standard support continues for 6 months after Portainer 3 LTS is released. Extended support then continues for a further 6 months. You will have at least 12 months on a supported 2.45 to evaluate Portainer 3 LTS before you need to upgrade.

Portainer 3 LTS is planned for February 2027, which gives the dates below. If that release moves, these dates move with it.

<table><thead><tr><th width="168">Phase</th><th>Dates (planned)</th><th>What is included</th></tr></thead><tbody><tr><td>Standard support</td><td>August 2026 to August 2027</td><td>Commercial support. Patch releases (2.45.x) with bug fixes and security fixes.</td></tr><tr><td>Extended support</td><td>September 2027 to February 2028</td><td>Commercial support. Patch releases for security vulnerabilities only.</td></tr><tr><td>End of support</td><td>From March 2028</td><td>2.45 is no longer supported or maintained.</td></tr></tbody></table>

### How we keep 2.45 secure

Throughout both support periods, we keep 2.45 patched against security vulnerabilities:

* For vulnerabilities scored CVSS 7.5 or above in Portainer's own code, we remediate within 12 weeks of being notified.
* For vulnerabilities scored CVSS 7.5 or above in a third-party dependency, within 5 business days of the upstream fix becoming generally available we either release a patch or publish our assessment, interim mitigation and expected fix date.
* Vulnerabilities scored below 7.5 in a third-party dependency are remediated in quarterly patch releases.

These commitments apply to vulnerabilities confirmed by Portainer, with severity assessed by Portainer under our <a href="../advanced/security.md" target="_blank">security policy</a>. To remediate a vulnerability, we either release a patch or publish an advisory with mitigation and hardening guidance. We publish a status instead of a patch when the dependency fix is not compatible with 2.45 or the dependency is end of life, and release the patch when it is ready. If a reported vulnerability does not affect Portainer, we say so in an advisory, the release notes, or our public documentation.

Occasionally, fixing a vulnerability may require a breaking change. This includes a change to the platform versions we test 2.45 against. When a security patch release includes a breaking change, we state it in the release notes and update our <a href="requirements-and-prerequisites.md" target="_blank">published requirements</a>, so you can assess it before upgrading.

### Not included during extended support

* Fixes for bugs that are not security issues. Where possible we provide a workaround. Otherwise the fix is to upgrade to Portainer 3.
* New features or enhancements.
* Testing against platform versions released after standard support ends (planned August 2027). The versions tested for each 2.45 release are listed in our <a href="requirements-and-prerequisites.md" target="_blank">published requirements</a>. If a security fix for a platform is only available in a later version, we will advise whether 2.45 is compatible with it and of any known issues.

{% hint style="info" %}
This extension applies only to 2.45. All other LTS releases follow the standard LTS lifecycle above.
{% endhint %}

## Older releases that are no longer supported or maintained

The following releases have passed the end of support date and are no longer maintained or supported. If you are using one of these versions (or older), we recommend that you [update](upgrade/) as soon as possible.

| Release  | Release Date | End of support/maintenance |
| -------- | ------------ | -------------------------- |
| 3.1 STS  | Nov 2026     | Dec 2026                   |
| 3.0 STS  | Oct 2026     | Nov 2026                   |
| 2.44 STS | Jul 2026     | Aug 2026                   |
| 2.43 STS | Jun 2026     | Jul 2026                   |
| 2.42 STS | May 2026     | Jun 2026                   |
| 2.41 STS | Apr 2026     | May 2026                   |
| 2.40 STS | Mar 2026     | Apr 2026                   |
| 2.38 STS | Jan 2026     | Feb 2026                   |
| 2.37 STS | Dec 2025     | Jan 2026                   |
| 2.36 STS | Nov 2025     | Dec 2025                   |
| 2.35 STS | Oct 2025     | Nov 2025                   |
| 2.34 STS | Sep 2025     | Oct 2025                   |
| 2.33 LTS | Aug 2025     | May 2026                   |
| 2.32 STS | Jul 2025     | Aug 2025                   |
| 2.31 STS | Jun 2025     | Jul 2025                   |
| 2.30 STS | May 2025     | Jun 2025                   |
| 2.29 STS | Apr 2025     | May 2025                   |
| 2.28 STS | Mar 2025     | Apr 2025                   |
| 2.27 LTS | Feb 2025     | Nov 2025                   |

## Notes

Portainer uses the [semantic versioning scheme](https://semver.org/) and while Portainer endeavors to follow best practices, we reserve the right to make exceptions should that be in Portainer’s and our user’s best interests.

For information on the available options and best practices for updating Portainer deployments, [refer to our update documentation](upgrade/).

{% content-ref url="requirements-and-prerequisites.md" %}
[requirements-and-prerequisites.md](requirements-and-prerequisites.md)
{% endcontent-ref %}
