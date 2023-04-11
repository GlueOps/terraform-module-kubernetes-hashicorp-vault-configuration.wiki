# Prerequisites

## Ensure all Vault pods are unsealed

```bash
kubectl get pods -n glueops-core-vault
```

Expected output `1/1` in the `READY` column:

<img width="568" alt="image" src="https://user-images.githubusercontent.com/6570292/231237111-c5d1d49d-2343-4d35-ac5e-01ed7c41fa7f.png">


## Establish a connection to the vault cluster

```bash
kubectl -n glueops-core-vault port-forward svc/vault-ui 8200:8200
```

## Allow our tools to use the self-signed vault certificate

Since we use a self-signed SSL certificate you must run `export VAULT_SKIP_VERIFY=true` otherwise you will get SSL errors.

# FAQ

## My Vault cluster is sealed. What do i do?

Reference the docs for the vault initialization module: https://github.com/GlueOps/terraform-module-kubernetes-hashicorp-vault-initialization

## Where do i find my oidc_client_secret ?

When you deployed vault using the [GlueOps Platform helm chart](https://github.com/GlueOps/platform-helm-chart-platform), you specified a secret for `vault` within the `dex` configuration.

## What are oidc_groups?

They are a mapping of GitHub organization to team name. For example if you wanted to give editor access to the team `developers` in the GitHub organization `GlueOps` you would do:

```
    {
      oidc_groups = ["GlueOps:vault_super_admins"]
      policy_name = "editor"
    }

```