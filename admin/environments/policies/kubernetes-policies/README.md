# Kubernetes Policies

The following section describes the details of creating a policy for Kubernetes environments.

{% hint style="info" %}
Policy jobs run the kubectl-shell image in order to perform their tasks. If you are operating in an airgapped environment or don't otherwise have access to pull the kubectl-shell image from the public image repository, you can use the `--kubectl-shell-image` CLI flag to specify the image to use.
{% endhint %}

{% content-ref url="kubernetes-rbac-policy.md" %}
[kubernetes-rbac-policy.md](kubernetes-rbac-policy.md)
{% endcontent-ref %}

{% content-ref url="kubernetes-security-policy.md" %}
[kubernetes-security-policy.md](kubernetes-security-policy.md)
{% endcontent-ref %}

{% content-ref url="create-a-kubernetes-network-security-policy.md" %}
[create-a-kubernetes-network-security-policy.md](create-a-kubernetes-network-security-policy.md)
{% endcontent-ref %}

{% content-ref url="kubernetes-setup-policy.md" %}
[kubernetes-setup-policy.md](kubernetes-setup-policy.md)
{% endcontent-ref %}

{% content-ref url="kubernetes-registry-policy.md" %}
[kubernetes-registry-policy.md](kubernetes-registry-policy.md)
{% endcontent-ref %}

{% content-ref url="create-a-kubernetes-observability-policy.md" %}
[create-a-kubernetes-observability-policy.md](create-a-kubernetes-observability-policy.md)
{% endcontent-ref %}

{% content-ref url="create-a-kubernetes-pod-security-standards-policy.md" %}
[create-a-kubernetes-pod-security-standards-policy.md](create-a-kubernetes-pod-security-standards-policy.md)
{% endcontent-ref %}
