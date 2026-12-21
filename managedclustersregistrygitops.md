# GitOps for disconnected Kubernetes: Mirror ACM add-on images across your fleet

**Point the Red Hat Advanced Cluster Management (ACM) GitOps add-on at your private mirror using `ManagedClusterImageRegistry` and `Placement`—without maintaining manual image overrides on every cluster.**

Your remote Kubernetes cluster can reach its Git server and management hub, but the GitOps pods are stuck in `ImagePullBackOff` because the cluster cannot reach public container registries. Fixing image locations by hand works for a single site, but across a fleet, every operator upgrade turns that workaround into recurring maintenance.

With **Red Hat Advanced Cluster Management for Kubernetes (ACM) 5.0**, you can centrally redirect the GitOps add-on to a private mirror for selected managed clusters. A `ManagedClusterImageRegistry` defines the image mappings, and a `Placement` selects the clusters that need them. You can validate the setup on a single pilot cluster and then roll it out across your fleet.

This guide focuses on administrators managing **non-OpenShift Kubernetes clusters that cannot reach public image registries** (and explains the separate path for OpenShift). *Disconnected* here means restricted registry access: agent-based GitOps still requires a working connection from each managed cluster to the hub principal and your internal application Git repository.

> **New to ACM agent-based GitOps?** Start with **Scaling multicluster GitOps with argocd-agent and Red Hat Advanced Cluster Management for Kubernetes** (see Red Hat Developer) for an overview of the principal, agents, and operating modes.

---

## Choose the right mirroring path

| Managed cluster type | How to mirror the images | What to expect |
| :--- | :--- | :--- |
| **Non-OpenShift Kubernetes** | Opt a `ManagedClusterImageRegistry` into GitOps add-on image mirroring. | ACM rewrites the configured operator, Argo CD, Redis, Dex, agent, and other applicable add-on image values. |
| **OpenShift** | Use a mirrored operator catalog and cluster image-mirror rules for the operator and its operands. | Rewriting add-on image values does not replace the standard OpenShift disconnected installation path. |
| **Argo CD agent on OpenShift** | Use native image-mirror rules, or use the add-on registry mapping for the agent image. | The agent image is an exception: ACM can rewrite it on OpenShift too. Pick one strategy and verify the resulting image reference. |

> **Release scope:** ACM 5.0 introduced GitOps add-on integration with `ManagedClusterImageRegistry` (see the **ACM 5.0 announcement**). Controller behavior in this guide is checked against **upstream revision `a42bd33`** (`stolostron/multicloud-integrations`). Before applying these examples, check the **ACM GitOps documentation** for your installed versions—these snippets have not been validated against a live cluster for this article.

---

## Prerequisites

Before configuring image mirroring, verify that your environment meets these requirements:

* **Working `GitOpsCluster`:** The GitOps add-on is already enabled for your target clusters and their add-on deployment configurations exist. Mirroring updates existing configurations; it does not bootstrap the add-on.
* **Populated private mirror:** Your mirror already contains every required image (including images needed for your next upgrade), preserving the repository layout, tags, or digests used by your mappings.
* **Mirror network and auth:** Managed clusters can resolve and reach the mirror, trust its TLS certificate, and authenticate to it. Distribute mirror credentials through the pull-secret mechanism used by the GitOps add-on—creating a registry mapping alone does not distribute credentials.
* **Cluster set binding:** The target `ManagedClusterSet` is bound into the namespace containing your `Placement`, and target clusters belong to that set with the expected labels.
* **Agent connectivity:** For agent-based GitOps, managed clusters can reach the hub principal and their application Git repositories. Exclude the hub's `local-cluster` from the agent workload `Placement`.

The examples below run in the `openshift-gitops` namespace on the **hub** (adjust to match your environment). Use `kubectl` or `oc`, and double-check your current context before switching between hub and managed-cluster checks.

---

## 1. Create the mirror pull secret on the hub

Create the pull secret using your standard secret-management workflow. For an interactive setup with `MIRROR_USERNAME` and `MIRROR_TOKEN` exported:

```bash
kubectl create secret docker-registry mirror-registry-pull-secret \
  -n openshift-gitops \
  --docker-server=my-mirror.example.com:5000 \
  --docker-username="${MIRROR_USERNAME:?Set MIRROR_USERNAME}" \
  --docker-password="${MIRROR_TOKEN:?Set MIRROR_TOKEN}"
```

Keep this secret in the same namespace as your `ManagedClusterImageRegistry` object, and confirm the add-on's pull-secret chain includes these credentials. Image rewriting and registry authentication are separate requirements.

---

## 2. Select a pilot cluster

Start with a single pilot cluster. This workflow assumes the `global` `ManagedClusterSet` is bound into `openshift-gitops` (see the **ACM GitOps prerequisites**) and uses a `Placement` (`disconnected-placement.yaml`) matching:

* `environment: disconnected`
* `gitops-mirror-pilot: "true"`

On the **hub**, label **one target remote cluster**, apply the `Placement`, and verify that the cluster appears in the placement decisions:

```bash
kubectl label managedcluster 'YOUR-MANAGED-CLUSTER' \
  environment=disconnected gitops-mirror-pilot=true --overwrite

kubectl apply -f disconnected-placement.yaml

kubectl get managedclustersetbinding global -n openshift-gitops

kubectl get placementdecision -n openshift-gitops \
  -l cluster.open-cluster-management.io/placement=disconnected-clusters-placement \
  -o yaml
```

> **Tip:** Only proceed once the `PlacementDecision` lists your pilot cluster. An empty decision is a cluster-selection issue, not an image-mirroring failure.

---

## 3. Create the registry mapping

Save the following manifest as `gitops-addon-mirror.yaml` and apply it on the **hub**:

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

The `apps.open-cluster-management.io/gitops-addon-image-mirroring: "true"` annotation opts this resource into GitOps add-on image rewriting.

> **Important — Last matching entry wins:** In `spec.registries`, an entry matches either an empty `source` (catch-all) or an exact registry host, and the **last matching entry wins**. Always place your catch-all entry first and specific registry hosts afterward. The controller's matching logic (`pkg/controller/gitopscluster/imageregistry_controller.go`) preserves the rest of the image path:
>
> ```text
> registry.redhat.io/openshift-gitops-1/gitops-rhel8:<tag>
> -> my-mirror.example.com:5000/redhat/openshift-gitops-1/gitops-rhel8:<tag>
> ```

Any unlisted source host falls back to the `default` prefix in this example. If your private mirror uses a different repository layout, adjust the prefixes before applying.

If every source host maps to the same mirror prefix, you can replace `spec.registries` with `spec.registry` (note that `spec.registry` is ignored whenever `spec.registries` is non-empty):

```yaml
spec:
  # Keep pullSecret and placementRef from the full example.
  registry: my-mirror.example.com:5000
```

---

## 4. Verify the hub configuration and running pods

### On the hub

Confirm that the GitOps cleanup finalizer is attached and that the pilot cluster's `AddOnDeploymentConfig` reflects the mirrored image variables:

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

This confirms that the hub generated the expected configuration—it does not yet prove the managed cluster can pull from the mirror.

### On the non-OpenShift managed cluster

Switch your `kubectl` context to the pilot cluster and inspect the operator deployment and GitOps pods:

```bash
kubectl get deployment openshift-gitops-operator-controller-manager \
  -n openshift-gitops-operator \
  -o jsonpath='{.spec.template.spec.containers[?(@.name=="manager")].image}{"\n"}'

kubectl get pods -n openshift-gitops \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .spec.containers[*]}{.image}{" "}{end}{"\n"}{end}'
```

Verify both the mirrored image prefixes **and** pod readiness. If a pod is stuck waiting, run `kubectl describe pod 'POD-NAME' -n openshift-gitops` to inspect image-pull events.

> **Note:** Existing pods keep their old image until their controller rolls out an updated pod template. Confirm the deployment template has changed before restarting a pod.

---

## 5. Keep upgrades and rollbacks predictable

The image-registry controller (`pkg/controller/gitopscluster/imageregistry_controller.go`) tracks source values and recalculates mirrored references whenever add-on defaults change. However, **it does not copy new images into your mirror**—always populate your mirror before upgrading.

When agent management is enabled, **agent version-healing** reads the hub principal's image and passes it through `ARGOCD_AGENT_IMAGE` in each managed cluster's add-on configuration, where the registry mapping can rewrite it (assuming the principal is discoverable and `apps.open-cluster-management.io/skip-agent-version-heal` is not `"true"`). An explicit agent image in the managed Argo CD configuration can override the operator default.

### Rolling back mirroring

To stop GitOps mirroring on the **hub**, remove the mirroring annotation (or delete the `ManagedClusterImageRegistry` if it is dedicated to this workflow):

```bash
# Option A: Remove the annotation
kubectl annotate managedclusterimageregistry gitops-addon-mirror -n openshift-gitops \
  apps.open-cluster-management.io/gitops-addon-image-mirroring-

# Option B: Delete a dedicated registry object
kubectl delete managedclusterimageregistry gitops-addon-mirror -n openshift-gitops
```

Keep the referenced `Placement` intact while cleanup reconciles so ACM can restore the recorded source values.

> **Warning:** On a disconnected cluster, restoring public source references will cause future image pulls to fail. Only test rollback in an environment where public references resolve—or verify the restored configuration and re-enable mirroring before any pod rollout.

---

## OpenShift clusters: Separate catalog discovery from image pulls

On OpenShift, the GitOps add-on uses the OpenShift operator installation path rather than the non-OpenShift bundled-chart path. Use OpenShift's disconnected installation configuration (mirrored operator catalog and cluster image-mirror rules) for the GitOps operator and its operands.

The **agent image** is the one exception: as noted in the **upstream platform distinction** (`docs/gitops-addon-disconnected-image-mirroring.md`), the add-on registry mapping can still rewrite the agent image on OpenShift.

---

## Troubleshooting: Images pull, but the agent still cannot connect

If the mirrored images pull cleanly but the Argo CD agent fails to connect to the hub principal, check network exposure and TLS certificates.

### NodePort reachability

If your network uses NodePort for the hub principal, follow the **upstream connectivity procedure** to configure the principal service and set `spec.gitopsAddon.argoCDAgent.serverAddress` and `serverPort` on `GitOpsCluster`. Verify node-IP reachability, firewall rules for that port, and certificate SAN coverage—importing a cluster into ACM does not guarantee its agents can reach a hub NodePort.

### Expired principal certificate

On the **hub**, check the principal TLS secret and verify both cluster clocks and certificate dates:

```bash
kubectl get secret argocd-agent-principal-tls -n openshift-gitops \
  -o jsonpath='{.data.tls\.crt}' \
  | base64 -d | openssl x509 -noout -dates -subject -issuer
```

If the certificate is expired, fix its issuing or renewal process first. If the secret holds a valid certificate but the principal still serves an older one, restart the affected principal deployment so it reloads the secret.

### Principal uses a generated development certificate

If the principal logs `Using one-time generated TLS certificate for gRPC`, the `ARGOCD_PRINCIPAL_TLS_SERVER_ALLOW_GENERATE` setting is enabled via **`spec.argoCDAgent.principal.tls.insecureGenerate` on the `ArgoCD` resource**.

Inspect the `ArgoCD` resource and any governing `Policy` on the **hub**:

```bash
kubectl get argocd openshift-gitops -n openshift-gitops \
  -o jsonpath='{.spec.argoCDAgent.principal.tls.insecureGenerate}{"\n"}'

kubectl get policy 'YOUR-GITOPSCLUSTER-argocd-policy' \
  -n openshift-gitops -o yaml
```

Set `insecureGenerate` to `false` (or remove it) in the source configuration—and in any enforcing `Policy` that would revert it. Editing the operator `Subscription` or generated `Deployment` directly will be overwritten during reconciliation. See the **upstream TLS procedure** (`docs/gitops-addon-disconnected-image-mirroring.md`) for the full recovery sequence.

---

## Key takeaways: Start with one site, then expand

A successful pilot proves three things:
1. Your `Placement` selects the intended cluster.
2. The hub delivers the mirrored image references into `AddOnDeploymentConfig`.
3. The managed cluster can authenticate, pull, and run those images.

Once your pilot and rollback checks pass, expand across your fleet by labeling additional remote clusters or removing the `gitops-mirror-pilot` condition from your `Placement`—and keep your private mirror populated ahead of every ACM and GitOps upgrade.
