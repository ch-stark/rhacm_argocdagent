# GitOps for disconnected Kubernetes: mirror ACM add-on images across your fleet

Your remote Kubernetes cluster can reach its Git server and management hub, but the GitOps pods are stuck in `ImagePullBackOff`. The missing connection is to the public container registry. At one site, you might fix image locations by hand. Across a fleet, every operator upgrade turns that workaround into another maintenance task.

Red Hat Advanced Cluster Management for Kubernetes (ACM) lets you point the GitOps add-on at a private mirror for a selected group of managed clusters. A `ManagedClusterImageRegistry` defines the image mappings, and a `Placement` identifies the clusters that need them. You can start with one cluster, verify the result, and expand without maintaining separate image overrides on every site.

This guide focuses on administrators managing **non-OpenShift Kubernetes clusters that cannot reach public image registries**. It also explains the different path for OpenShift. Disconnected here means restricted registry access: agent-based GitOps still needs a working connection from the managed cluster to the hub principal and access to the application Git repository, which can be hosted inside your network.

If you want to learn more about ACM agent integration, start with [Scaling multicluster GitOps with argocd-agent and Red Hat Advanced Cluster Management for Kubernetes](https://developers.redhat.com/articles/2026/11/25/scaling-multicluster-gitops-with-argocd-agent-and-red-hat-advanced-cluster-management-for-kubernetes). It explains the principal, agents, and operating modes; this guide tackles the image-pull side of that setup.

## Choose the right mirroring path

| Your managed cluster | How to mirror the images | What to expect |
| --- | --- | --- |
| Non-OpenShift Kubernetes | Opt a `ManagedClusterImageRegistry` into GitOps add-on image mirroring. | ACM rewrites the configured operator, Argo CD, Redis, Dex, agent, and other applicable add-on image values. |
| OpenShift | Use a mirrored operator catalog and cluster image-mirror rules for the operator and its operands. | Rewriting those add-on image values does not replace the OpenShift installation path. |
| Argo CD agent on OpenShift | Use native image-mirror rules, or use the add-on registry mapping for the agent image. | The agent image is an exception: ACM can rewrite it on OpenShift too. Choose one clear strategy and verify the resulting image reference. |

**Release scope:** ACM 5.0 introduced the GitOps add-on integration with the managed-cluster image registry, as described in the [ACM 5.0 announcement](https://www.redhat.com/en/blog/red-hat-advanced-cluster-management-kubernetes-5). The detailed controller behavior below is checked against [upstream revision `a42bd33`](https://github.com/stolostron/multicloud-integrations/tree/a42bd33d800bea1873b882a6d738d6939bacb2d7). Before using the examples, check the [ACM GitOps documentation](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/5.0/html/gitops/index) for your installed ACM and OpenShift GitOps versions and supported managed-cluster configuration. These examples have not been validated against a live cluster for this article.

## Prepare the mirror and the management path

Before applying the configuration, confirm that:

- A working `GitOpsCluster` has enabled the GitOps add-on for the target clusters, and their add-on deployment configurations exist. Mirroring updates that configuration; it does not bootstrap the add-on by itself.
- Your private mirror contains every required image, including images introduced by the next upgrade. Preserve the repository layout used by your mappings and the required tags or digests.
- The managed clusters can resolve and reach the mirror, trust its TLS certificate, and authenticate to it. Make the mirror credentials available through the pull-secret distribution used by the GitOps add-on; creating the registry mapping alone does not distribute credentials.
- The target `ManagedClusterSet` is bound into the namespace containing the `Placement`. The clusters belong to that set and have the labels used by the selector.
- For agent-based GitOps, the managed clusters can reach the hub principal and their application Git repositories. Exclude the hub's `local-cluster` from the agent workload Placement.

The examples use the `openshift-gitops` namespace on the **hub**. Adjust names to match your installation. Use `kubectl` or the equivalent `oc` commands, and check your current context before switching between hub and managed-cluster checks.

## Configure a mirror for selected clusters

### 1. Create the mirror pull secret on the hub

Supply the credentials through your normal secret-management process. For an interactive example, with `MIRROR_USERNAME` and `MIRROR_TOKEN` already set:

```bash
kubectl create secret docker-registry mirror-registry-pull-secret \
  -n openshift-gitops \
  --docker-server=my-mirror.example.com:5000 \
  --docker-username="${MIRROR_USERNAME:?Set MIRROR_USERNAME}" \
  --docker-password="${MIRROR_TOKEN:?Set MIRROR_TOKEN}"
```

Keep this secret in the same namespace as the registry object, and confirm the add-on's pull-secret chain includes the credentials. Image rewriting and registry authentication are separate requirements.

### 2. Select a pilot cluster

Use an existing cluster set or bind one into the namespace. This example assumes the `global` set exists. Reuse an existing binding if it is already present.

Save the following as `disconnected-placement.yaml`:

```yaml
apiVersion: cluster.open-cluster-management.io/v1beta2
kind: ManagedClusterSetBinding
metadata:
  name: global
  namespace: openshift-gitops
spec:
  clusterSet: global
---
apiVersion: cluster.open-cluster-management.io/v1beta1
kind: Placement
metadata:
  name: disconnected-clusters-placement
  namespace: openshift-gitops
spec:
  clusterSets: [global]
  predicates:
    - requiredClusterSelector:
        labelSelector:
          matchLabels:
            environment: disconnected
            gitops-mirror-pilot: "true"
```

On the hub, label **one intended remote cluster**, replacing the example name, then apply the file and inspect the decisions:

```bash
kubectl label managedcluster 'YOUR-MANAGED-CLUSTER' \
  environment=disconnected gitops-mirror-pilot=true --overwrite

kubectl apply -f disconnected-placement.yaml

kubectl get managedclustersetbinding global -n openshift-gitops
kubectl get placementdecision -n openshift-gitops \
  -l cluster.open-cluster-management.io/placement=disconnected-clusters-placement \
  -o yaml
```

Continue only when the decisions contain the intended pilot cluster. An empty decision is a selection problem, not an image-mirroring failure. The [ACM GitOps prerequisites](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/5.0/html/gitops/gitops-pull-overview) explain why the namespace needs a `ManagedClusterSetBinding`.

### 3. Create the registry mapping

Save this as `gitops-addon-mirror.yaml` and apply it on the hub:

```yaml
apiVersion: imageregistry.open-cluster-management.io/v1alpha1
kind: ManagedClusterImageRegistry
metadata:
  name: gitops-addon-mirror
  namespace: openshift-gitops
  annotations:
    apps.open-cluster-management.io/gitops-addon-image-mirroring: "true"
spec:
  pullSecret:
    name: mirror-registry-pull-secret
  placementRef:
    group: cluster.open-cluster-management.io
    resource: placements
    name: disconnected-clusters-placement
  registries:
    - source: ""
      mirror: my-mirror.example.com:5000/default
    - source: registry.redhat.io
      mirror: my-mirror.example.com:5000/redhat
    - source: quay.io
      mirror: my-mirror.example.com:5000/quay
```

```bash
kubectl apply -f gitops-addon-mirror.yaml
```

The annotation opts this object into GitOps add-on image rewriting. In `spec.registries`, an entry matches an empty `source` or an exact registry host, and the **last matching entry wins**. Put the catch-all first and specific hosts afterward. The [controller's matching logic](https://github.com/stolostron/multicloud-integrations/blob/a42bd33d800bea1873b882a6d738d6939bacb2d7/pkg/controller/gitopscluster/imageregistry_controller.go#L610-L655) preserves the rest of the image reference.

For example:

```text
registry.redhat.io/openshift-gitops-1/gitops-rhel8:<tag>
  -> my-mirror.example.com:5000/redhat/openshift-gitops-1/gitops-rhel8:<tag>
```

That destination must already contain the image. An unlisted source host uses the `default` prefix in this example. If your mirror uses a different repository layout, adjust the mappings before applying them.

If every source host uses the same destination prefix, replace `spec.registries` with `spec.registry` in the complete resource:

```yaml
spec:
  # Keep pullSecret and placementRef from the complete example.
  registry: my-mirror.example.com:5000
```

`spec.registry` is ignored whenever `spec.registries` is non-empty.

## Verify both the configuration and the running workloads

### On the hub

The GitOps-specific finalizer should appear, and the selected cluster's add-on configuration should contain mirrored image values plus annotations recording their originals:

```bash
kubectl get managedclusterimageregistry gitops-addon-mirror -n openshift-gitops \
  -o jsonpath='{.metadata.finalizers}{"\n"}'
# Look for: imageregistry.open-cluster-management.io/gitops-addon-cleanup

kubectl get addondeploymentconfig gitops-addon-config \
  -n 'YOUR-MANAGED-CLUSTER' -o yaml

kubectl get addondeploymentconfig gitops-addon-config \
  -n 'YOUR-MANAGED-CLUSTER' \
  -o jsonpath='{range .spec.customizedVariables[*]}{.name}={.value}{"\n"}{end}'
```

This verifies the hub's desired configuration. It does not prove that the managed cluster can pull from the mirror.

### On the non-OpenShift managed cluster

Switch to the pilot cluster's context. Check the operator deployment, then the GitOps pods:

```bash
kubectl get deployment openshift-gitops-operator-controller-manager \
  -n openshift-gitops-operator \
  -o jsonpath='{.spec.template.spec.containers[?(@.name=="manager")].image}{"\n"}'

kubectl get pods -n openshift-gitops \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .spec.containers[*]}{.image}{" "}{end}{"\n"}{end}'
```

Expect the configured mirror prefixes. Check pod readiness and image-pull events too; an image string alone does not establish a successful pull. Use `kubectl describe pod 'POD-NAME' -n openshift-gitops` if a pod is waiting.

An existing pod can keep its old image until its controller rolls it out. Confirm the deployment's pod template has changed before recreating a workload pod; restarting a pod from an unchanged template will not change its image.

## Keep upgrades and rollback predictable

The [image-registry controller](https://github.com/stolostron/multicloud-integrations/blob/a42bd33d800bea1873b882a6d738d6939bacb2d7/pkg/controller/gitopscluster/imageregistry_controller.go) records source values and cooperates with the GitOps add-on defaults. When those defaults change, it recomputes the mirrored values. **It does not copy the new images into your registry.** Populate the mirror before upgrading.

With agent management enabled, the default [agent version-healing behavior](https://github.com/stolostron/multicloud-integrations/blob/a42bd33d800bea1873b882a6d738d6939bacb2d7/pkg/controller/gitopscluster/agent_version_heal.go#L48-L105) reads the hub principal's image and passes it through `ARGOCD_AGENT_IMAGE` in each managed cluster's add-on configuration. The registry mapping can then rewrite that value. This assumes the principal is discoverable and `apps.open-cluster-management.io/skip-agent-version-heal` is not `"true"`. An explicit agent image in the managed Argo CD configuration can take precedence over the operator's default.

To stop GitOps mirroring, switch back to the **hub** context and remove the annotation:

```bash
kubectl annotate managedclusterimageregistry gitops-addon-mirror -n openshift-gitops \
  apps.open-cluster-management.io/gitops-addon-image-mirroring-
```

If the registry object is dedicated to this workflow and is no longer needed, deleting it is another option:

```bash
kubectl delete managedclusterimageregistry gitops-addon-mirror -n openshift-gitops
```

ACM restores recorded source values and removes its mirroring bookkeeping during reconciliation. Keep the referenced `Placement` available while cleanup completes. Recheck the add-on configuration and the workload templates; running pods do not necessarily restart immediately.

On a disconnected cluster, restoring public source references can make the next image pull fail. Test rollback where those references can resolve, or verify the configuration change and re-enable mirroring before any rollout that would require unavailable source images.

## OpenShift: separate catalog discovery from image pulls

On OpenShift, the add-on uses the operator installation path rather than the non-OpenShift bundled-chart path. Use the cluster's disconnected installation configuration for the GitOps operator and its operands:

- A mirrored `CatalogSource` provides operator catalog information to OLM Classic. It does not itself redirect every workload image pull.
- `ImageDigestMirrorSet` redirects image references that use digests. For relevant tag-based references, use `ImageTagMirrorSet`. Existing installations may use `ImageContentSourcePolicy` for digest mirroring; follow the guidance for your OpenShift version.
- Mirror the required images, configure credentials and registry trust, and apply the appropriate resources on every hub or managed cluster that needs to pull them.

The [OpenShift disconnected-environment documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/disconnected_environments/about-installing-oc-mirror-v2) explains these resources and the `oc-mirror` workflow.

For a digest-based agent image such as:

```text
registry.redhat.io/openshift-gitops-1/argocd-rhel9@sha256:<digest>
```

native digest mirroring lets the pod specification retain the source registry reference while the node pulls from the mirror. This assumes the principal uses that source reference and the mirror contains the same digest. Verify actual pull events or registry access rather than expecting the pod's image string to change.

Alternatively, the add-on registry mapping can rewrite the **agent image** on OpenShift. The [upstream platform distinction](https://github.com/stolostron/multicloud-integrations/blob/a42bd33d800bea1873b882a6d738d6939bacb2d7/docs/gitops-addon-disconnected-image-mirroring.md#L323-L350) identifies this exception. Rewriting the operator, Argo CD, Redis, or Dex values in the add-on configuration does not replace their OpenShift image configuration.

## Images pull, but the agent still cannot connect?

Registry access and agent connectivity are different problems. Once the images are running, check DNS, routing, and certificates against the actual principal endpoint. These recovery checks assume an existing agent-enabled setup; resource names below are examples.

### The principal hostname does not resolve

The controller's automatic discovery tries **Route, LoadBalancer, then NodePort**. Finding a Route does not prove that its hostname resolves from the managed cluster. Prefer a reachable, trusted endpoint; fix DNS or use a reachable LoadBalancer where appropriate.

If NodePort fits your network, the [upstream connectivity procedure](https://github.com/stolostron/multicloud-integrations/blob/a42bd33d800bea1873b882a6d738d6939bacb2d7/docs/gitops-addon-disconnected-image-mirroring.md#L375-L495) shows how to change the principal service and set `spec.gitopsAddon.argoCDAgent.serverAddress` and `serverPort` on `GitOpsCluster`. Verify node-IP reachability, firewall access to that port, and certificate coverage for the endpoint. Importing a cluster does not prove that its agents can reach a hub node's NodePort.

### The agent reports an expired certificate

On the hub, inspect the principal TLS secret and check cluster clocks as well as certificate dates:

```bash
kubectl get secret argocd-agent-principal-tls -n openshift-gitops \
  -o jsonpath='{.data.tls\.crt}' \
  | base64 -d | openssl x509 -noout -dates -subject -issuer
```

If the certificate is expired, repair its issuing or renewal process first. If the secret contains a current certificate but the principal still serves an older one, restart the affected principal deployment so it reloads the secret, then verify the served certificate and agent reconnect. Select the deployment belonging to the intended Argo CD instance if the namespace contains more than one principal.

### The principal uses a generated development certificate

A principal log containing `Using one-time generated TLS certificate for gRPC` indicates the generated-certificate path. In the operator-managed setup, the principal's `ARGOCD_PRINCIPAL_TLS_SERVER_ALLOW_GENERATE` environment variable comes from **`spec.argoCDAgent.principal.tls.insecureGenerate` on the ArgoCD resource**.

Inspect that resource on the hub:

```bash
kubectl get argocd openshift-gitops -n openshift-gitops \
  -o jsonpath='{.spec.argoCDAgent.principal.tls.insecureGenerate}{"\n"}'

kubectl get policy 'YOUR-GITOPSCLUSTER-argocd-policy' \
  -n openshift-gitops -o yaml
```

Set `insecureGenerate` to `false` or remove it from the configuration that owns the ArgoCD resource. If an enforcing Policy sets it to `true`, correct that Policy too. Editing the operator Subscription or the generated Deployment environment does not fix the source setting and can be reverted during reconciliation. The [upstream TLS procedure](https://github.com/stolostron/multicloud-integrations/blob/a42bd33d800bea1873b882a6d738d6939bacb2d7/docs/gitops-addon-disconnected-image-mirroring.md#L587-L706) details the ownership checks and recovery sequence.

After reconciliation, restart the affected principal if needed and confirm its logs show it loading the real TLS secret.

**Do not delete `argocd-agent-principal-tls` as a generic handshake fix.** First confirm that a matching, agent-enabled `GitOpsCluster` manages this principal and that its controller is healthy and can reissue the certificate. Preserve the existing secret through your normal secure backup process before any deliberate reissue. For a manually installed principal, repair the certificate through that installation's certificate-management process; automatic recreation is not guaranteed.

## Start with one site, then expand

A successful pilot proves three things: the Placement selects the right cluster, the hub delivers the intended image references, and the managed cluster can actually pull and run those images. Verify all three before changing the fleet selector.

After checking rollback and restoring the mirror configuration, expand the pilot by labeling additional eligible remote clusters or removing the `gitops-mirror-pilot` condition from the Placement. Review its decisions before proceeding. Keep new image versions in the mirror ahead of upgrades, so restricted registry access stays an infrastructure constraint your GitOps workflow can handle.

## Further reading

- [ACM agent integration: architecture, operating modes, and setup](https://developers.redhat.com/articles/2026/11/25/scaling-multicluster-gitops-with-argocd-agent-and-red-hat-advanced-cluster-management-for-kubernetes)
- [GitOps with Advanced Cluster Management 5.0](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/5.0/html/gitops/index)
- [GitOps add-on image mirroring reference](https://github.com/stolostron/multicloud-integrations/blob/main/docs/gitops-addon-disconnected-image-mirroring.md)
