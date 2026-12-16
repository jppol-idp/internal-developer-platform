---
title: Working with Secrets
nav_order: 38
parent: How to...
domain: public
layout: last-reviewed
last_reviewed_on: 2026-06-29
review_in: 6 months
---
# Working with Secrets

We use GitHub Actions and External Secrets to sync secrets from AWS Secrets Manager into the Kubernetes cluster.

Within each namespace in your IDP apps repository, you'll find a context-specific README.

Example
`https://github.com/jppol-idp/apps-<team>/blob/main/apps/<team>-dev/secrets.md`

## Seeing which secrets exist

Each namespace has a GitHub Actions workflow named `generate list of secrets in <namespace> namespace in cluster <cluster>`. The summary of each run lists the secret names and when they were last set.

The workflow runs every morning and after each run of the action that sets secrets. You can also start it manually from the **Actions** tab in your apps repository.

## Sync fails with "target is owned by another ExternalSecret"

This section applies if an ArgoCD sync fails with `target is owned by another ExternalSecret`, or if an ExternalSecret shows the status `SecretOwnedByOther`. It usually happens after you change `secretsmanager_name` or add `property` to an existing entry under `external_secrets`.

In the `idp-advanced` chart, each entry under `external_secrets` becomes an ExternalSecret in the cluster. The entry's `property` field decides how that ExternalSecret is named:

| Entry | ExternalSecret name | Kubernetes Secret name |
|-------|---------------------|------------------------|
| without `property` | `<app>-env-<secretsmanager_name>` | `<app>-env-<env_name>` |
| with `property` | `<app>-env-<env_name>` | `<app>-env-<env_name>` |

The ExternalSecret gets a new name if you change an existing entry in one of these ways, while the Kubernetes Secret keeps its name:

- you change `secretsmanager_name` on an entry without `property`, for example to point it at another secret in AWS Secrets Manager
- you add `property` to an entry whose `env_name` and `secretsmanager_name` differ

The chart then creates a new ExternalSecret, and both the old and the new one point at the same Kubernetes Secret.

Example with `property`:

```yaml
external_secrets:
  - env_name: AZURE_OPENAI_API_KEY
    secretsmanager_name: echo-azure-openai-api-key
    property: AZURE_OPENAI_API_KEY   # added
```

The ExternalSecret `<app>-env-echo-azure-openai-api-key` is replaced by `<app>-env-azure-openai-api-key`.

The sync in ArgoCD then fails with:

```
target is owned by another ExternalSecret
```

ArgoCD only deletes the old ExternalSecret after a sync has succeeded, and the sync cannot succeed while the old one is still there. Delete the old ExternalSecret yourself:

1. Open the application in ArgoCD and click **Sync**.
2. Clear all resources except the old ExternalSecret. It is the one with the old name, and it is marked for pruning with a trash can icon.
3. Tick **Prune** and click **Synchronize**.

The Kubernetes Secret is then recreated by the new ExternalSecret within seconds. Pods that are already running keep their environment variables. ArgoCD can sync the rest of the application normally afterwards. If the secret value also changed, restart the Deployment (the **Restart** action on the Deployment in ArgoCD) so the pods pick up the new value.

If you only have read access in ArgoCD, ask IDP in your team's onboarding channel on Slack.

Repeat this in each environment where you make the change.
