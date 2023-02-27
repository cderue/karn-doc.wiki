The management of secrets in applications is always an important issue so we are looking for different alternatives.

The use of *.env* files simplifies the injection of sensitive informations through environment variables and is generally acceptable for development purposes but they do not save us in production. In production environments, secrets and other sensitive data must be stored in vault systems, for example, HashiCorp Vault, Azure Key Vault, etc. This brings a number of benefits including:

- secrets are not stored in source code where they could be exposed especially if *.env* files are committed accidentally  
- secrets are not embedded into release artifacts (such as Docker images) where they could also be exposed
- the same release artifact can be used in different environments with different secrets
- using environment variables is agnostic (language and framework independent)

Once that is said, the second challenge to resolve is how to get some secrets from a vault and inject them into an application.

In KARN, secrets can be injected during the deployment phase by combining a vault with a Kubernetes feature called Init Containers.

> **CONTENT**

- [HashiCorp Vault](#hashicorp-vault)
- [Kubernetes Init Containers](#kubernetes-init-containers)

## HashiCorp Vault

A valid option to prevent the values of secrets from being known by different people is the use of a [HashiCorp Vault](https://www.vaultproject.io/). HashiCorp offers this product in 3 versions:

- Open-Source
- Enterprise
- Cloud

> If you are not aware of HashiCorp Vault, I recommend that you review the [product documentation](https://developer.hashicorp.com/vault/docs) to get a quick idea of everything that this product offers.

## Kubernetes Init Containers


```yaml
```
