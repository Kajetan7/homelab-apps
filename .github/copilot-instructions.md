# homelab-apps

GitOps source for the k3s homelab. ArgoCD (bootstrapped from `Kajetan7/homelab-infra`,
`k3s-lab-vm/bootstrap/argocd/homelab-apps.yaml`) syncs this repository into the cluster, so a merge
to `main` is a deployment. This repository is **public**: never commit secrets.

## Layout

- `infra/*.yaml`: ArgoCD `Application` manifests for cluster add-ons (ingress-nginx, cert-manager,
  kube-prometheus-stack, Let's Encrypt staging issuer). Helm charts are referenced by repo URL and
  pinned `targetRevision`.
- `infra/crds/`: raw manifests applied by their own Application (for example the ClusterIssuer).

## Rules

- Never contact a real cluster: no `kubectl apply/delete`, `helm install/upgrade`, or `argocd` CLI
  mutations. Validate offline with `kubeconform -strict -ignore-missing-schemas` and
  `helm template` for chart value changes.
- Pin every chart version and image tag; describe the upgrade path for major versions.
- One Application per component, namespace explicit, `CreateNamespace=true`, automated sync with
  `prune` and `selfHeal` as in existing apps. CRD-providing apps must sync before consumers.
- Size resources for a single small VM (set requests/limits, single replica unless HA is required).
- Secrets: document a manual `kubectl create secret` step or use sealed-secrets/external-secrets;
  never plain `Secret` manifests with real values.
- cert-manager: use the staging issuer until a change explicitly switches to production.
- In the PR, explain what ArgoCD will create/change/prune and how to roll back (revert the commit).
