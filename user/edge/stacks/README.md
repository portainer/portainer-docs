# Edge Stacks

Edge Stacks is a feature that lets you deploy applications to multiple environments from a single page, regardless of their current state.

{% hint style="info" %}
This functionality requires you to [enable Edge Compute](../../../admin/settings/edge.md) features.
{% endhint %}

The Edge Stacks page displays a list of Edge Stacks deployed across your environments and devices and includes their name, the status of the deployment across the relevant environments (acknowledged, images pre-pulled, deployments received and failed, as well as a generic status) and the creation date. You can hover over each of the bars for more detail.

<figure><img src="../../../.gitbook/assets/2.19-edge-stacks-list.png" alt=""><figcaption></figcaption></figure>

You can click on an individual stack's name to view the stack's details or edit the stack. Details you can edit depend on how your stack was deployed, details on configuration can be found under [add a new Edge stack](add/).

{% hint style="info" %}
Note that **Enable relative path volumes** and **GitOps Edge configurations** options are read-only when editing an existing stack - they can only be configured at creation time. If you need to change either setting, delete and recreate the stack with the desired configuration.
{% endhint %}

<figure><img src="../../../.gitbook/assets/2.40.0-edge-stacks.png" alt=""><figcaption></figcaption></figure>

You can also view details about the stack's deployment across environments on the **Environments** tab. If available, log controls for individual edge environments appear in the **Actions** column on each row.

The **Status** and **Error** columns can also show notes that explain what an environment is waiting for:

* **Pending** environments show who they are waiting on, for example _Waiting for the agent to pick this up (last check-in 5 minutes ago)._ If the agent has never checked in, or the environment is down, the note says so. In Business Edition, for stacks using a parallel rollout, an environment that hasn't been reached yet shows _Waiting for its turn in the staggered rollout, then for the agent to pick this up._
* In Business Edition, if **Retry deployment** is on and the agent is still deploying, the **Error** column shows when a failure will be reported, for example _Retry deployment is on. If this deployment fails, the error shows here by about 14:30._ Once the retry period has ended, it shows _The retry period ended at 14:30. The error shows after the next attempt._ For retry periods longer than an hour, it adds that this can take up to an hour.

These notes refresh automatically while the page is open.

<figure><img src="../../../.gitbook/assets/2.40.0-edge-environments.png" alt=""><figcaption></figcaption></figure>
