# Nexus — Multi-Repo: Terraform + Helm values (chart elsewhere)

Test fixture for gen2 (KEN-1271, layout F): Terraform and the Helm values files live in this
repository; the Helm chart lives in `Nexus-Multi-Repo-Infra-Helm`.

- `main.tf`, `variables.tf`, `outputs.tf`: copied from `Nexus-Multi-Repo-Infra-TF`.
- `deploy/values-config.yaml`, `deploy/values-production.yaml`: copied from
  `Nexus-Single-Repo-Helm-TF-NoValues-Values` (`helm/values-config.yaml`, `helm/values-env.yaml`).

Fixture content only; no real infrastructure or secrets.