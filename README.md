# argocd-sample-app

Minimal NGINX app for Argo CD GitOps demo with Kustomize overlays for `staging` and `prod`.

## Structure
```
base/
  deployment.yaml
  service.yaml
  kustomization.yaml
overlays/
  staging/
    kustomization.yaml
    deployment-replicas.yaml
  prod/
    kustomization.yaml
    deployment-replicas.yaml
```

## Notes
- Base sets a simple Deployment + Service (port 80).
- Overlays set namespace `demo`, name prefixes, and replicas (staging=1, prod=2).

