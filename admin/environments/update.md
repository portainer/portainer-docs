# Update & Rollback

{% hint style="info" %}
This feature is only available in [Portainer Business Edition](https://www.portainer.io/business-upsell?from=ca-file).
{% endhint %}

This feature lets you upgrade your Edge Agent deployments directly from Portainer, without the need to log into the remote environments and manually update.

{% hint style="warning" %}
This feature is currently in beta, and is only currently available for Edge Agents running on Docker Standalone environments.
{% endhint %}

To view your currently scheduled updates or schedule a new update process, from the menu expand **Environment-related** then select **Update & Rollback**.

<figure><img src="../../.gitbook/assets/2.32-environments-update.gif" alt=""><figcaption></figcaption></figure>

Here you will see a list of your pending and completed updates and rollbacks, including schedule time, edge groups included in the schedule, the create date of the schedule, and status indicators to show the amount of environments in each state for the update or rollback. You can edit or remove schedules using the respective icons to the right of each schedule.

<figure><img src="../../.gitbook/assets/2.32-environments-update-list.png" alt=""><figcaption></figcaption></figure>

Clicking on the name of a schedule will take you to a details view of that schedule. In this view you can click on the arrow next to each individual environment to display details on the status of that environment in the schedule.

<figure><img src="../../.gitbook/assets/2.32-environments-update-details.png" alt=""><figcaption></figcaption></figure>

If an update schedule fails, a **Retry** icon appears next to it in the list. Clicking it opens a new update schedule pre-filled from the failed attempt, with the same Edge Groups and, if a registry was selected, the same registry and images. Review the details and click **Create Schedule** to save it. Portainer only updates environments whose agent is still below the target version, so environments that updated the first time are skipped. Retry is only available for update schedules, not rollbacks.

An environment's update is only marked as successful when its agent reports the target version. If the update fails, the environment's details in the schedule show the reason the updater reported. If an environment stops reporting update progress, its update is marked as failed. It changes to successful if the agent later reports the target version.

If an environment is retrying its update, the schedule's details view shows a **Retrying** badge along with the step being retried and the latest error.

## Schedule an update

To add a new update schedule, click the **Schedule** **update or rollback** button, then fill out the form.

{% hint style="info" %}
To schedule an update, Portainer must have a snapshot of all the environments you wish to upgrade.
{% endhint %}

| Field/Option         | Overview                                                                                                                                                                                                      |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Name                 | Enter a name for the scheduled update.                                                                                                                                                                        |
| Edge Groups          | Select the Edge Group(s) containing the Edge devices you want to update. You can configure these groups under [Edge Groups](../../user/edge/groups.md).                                                       |
| Version              | Ensure the **Update** tab is selected, then select the version you want to upgrade to from the dropdown.                                                                                                      |
| Schedule date & time | <p>Select a date and time to schedule the update.<br>When upgrading from a version prior to 2.17, this field will be unavailable and the upgrade will take place immediately on creation of the schedule.</p> |
| Registry             | If needed, you can select the registry to pull the updated Portainer Agent and portainer-updater images from. This functionality is useful if you are running in an airgapped environment.                    |
| Agent Image          | If you need to use a different name for the Portainer Agent image you can specify it here. The image tag must exactly match the target version.                                                               |
| Updater Image        | If you need to use a different name for the portainer-updater image you can specify it here.                                                                                                                  |

When you click **Create Schedule**, Portainer checks that the agent and updater images exist in the selected registry. If no registry is selected, it checks Docker Hub anonymously. If the registry reports that an image doesn't exist, the schedule is rejected. If Portainer can't reach the registry, it logs a warning and saves the schedule, because Edge agents often pull through a registry or mirror that the Portainer server can't reach.

{% hint style="info" %}
An environment can only be part of one active update at a time. If an environment in the selected Edge Groups is still being updated by another schedule, creating the new schedule fails with an error naming those environments and the schedule updating them.

The exception is a stuck update: one where the environment has not checked in, or has not reported update progress, for 7 days after the update was due. The new schedule takes over a stuck update, and the earlier update is marked as failed with a note naming the schedule that replaced it.
{% endhint %}

<figure><img src="../../.gitbook/assets/2.32-environments-update-schedule-create.png" alt=""><figcaption></figcaption></figure>

When you're ready, click **Create Schedule** to schedule the update. You will be returned to the Update & Rollback page where you can check the status of your scheduled update.

<figure><img src="../../.gitbook/assets/2.32-environments-update-schedule-created.png" alt=""><figcaption></figcaption></figure>

## Schedule a rollback

To schedule the rollback of an update, click the **Schedule** **update or rollback** button, then fill out the form.

{% hint style="info" %}
To schedule a rollback, Portainer must have a snapshot of all the environments you wish to roll back.
{% endhint %}

| Field/Option         | Overview                                                                                                                                                                                                           |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Name                 | Enter a name for the scheduled rollback.                                                                                                                                                                           |
| Edge Groups          | Select the Edge Group(s) containing the Edge devices you want to roll back. You can configure these groups under [Edge Groups](../../user/edge/groups.md).                                                         |
| Version              | <p>Ensure the <strong>Rollback</strong> tab is selected, then select the version you want to roll back to from the dropdown.<br>This dropdown is only available when multiple rollback versions are available.</p> |
| Schedule date & time | Select a date and time to schedule the rollback.                                                                                                                                                                   |
| Registry             | If needed, you can select the registry to pull the Portainer Agent and portainer-updater images from. This functionality is useful if you are running in an airgapped environment.                                 |
| Agent Image          | If you need to use a different name for the Portainer Agent image you can specify it here. The image tag must exactly match the version you are rolling back to.                                                   |
| Updater Image        | If you need to use a different name for the portainer-updater image you can specify it here.                                                                                                                       |

As with updates, Portainer checks that the agent and updater images exist in the selected registry when you click **Create Schedule**.

<figure><img src="../../.gitbook/assets/2.32-environments-rollback-schedule-create.png" alt=""><figcaption></figcaption></figure>

When you're ready, click **Create Schedule** to schedule the rollback. You will be returned to the Update & Rollback page where you can check the status of your scheduled rollback.
