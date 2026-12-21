# HashiCorp Vault Architecture and Implementation

## 1. Objective

HashiCorp Vault is used to securely manage application secrets such as usernames, passwords, API keys and database credentials.

## 2. Project Integration

Vault is integrated into the Security-Hardened Kubernetes Platform for the fictional FinServ Digital fintech environment.

The integration demonstrates Kubernetes authentication, least-privilege secret access and automatic secret injection into application Pods.

## 3. Development Environment

- Vault Version: 2.2.2
- Runtime: Docker container
- Container Name: vault-dev
- API Port: 8200
- Storage: In-memory
- KV Secrets Engine: KV Version 2
- Development Address: http://127.0.0.1:8200
- Kubernetes Cluster: Docker Desktop
- Helm Chart: HashiCorp Vault 0.35.0
- Vault Agent Injector Image: hashicorp/vault-k8s:1.8.0

## 4. Test Secret

A sample application secret was created at:

secret/payments-app

Test fields:
- username: payments-user
- password: dummy development value

No production credentials are stored.

## 5. Vault Policy

A least-privilege policy named payments-read was created.

Policy file:
k8s/vault/payments-read.hcl

The policy grants read access to:

secret/data/payments-app

Other secret paths are not accessible through this policy.

## 6. Kubernetes Authentication

Vault Kubernetes authentication was configured using:

- Kubernetes API: https://desktop-control-plane:6443
- Authentication method: Kubernetes
- Vault role: payments-app
- Kubernetes namespace: payments
- Kubernetes ServiceAccount: payments-app
- Vault policy: payments-read
- Token audience: vault
- Token TTL: 1 hour

A dedicated ServiceAccount named vault-token-reviewer was created in the platform namespace and granted the system:auth-delegator ClusterRole.

A fresh reviewer token and the Kubernetes CA certificate were configured in Vault for TokenReview authentication.

## 7. Vault Agent Injector Integration

The HashiCorp Vault Agent Injector was installed using Helm in the platform namespace.

Configuration:
- Helm release: vault
- Namespace: platform
- Injector enabled
- External Vault address: http://172.19.0.5:8200
- Vault server hosted externally in Docker
- Injector replicas: 1

A temporary test Pod was created in the payments namespace.

The test Pod used:
- ServiceAccount: payments-app
- Container image: nginx:1.27
- Vault Agent init container
- Vault Agent sidecar
- Projected ServiceAccount token with audience vault

The following annotations enabled automatic secret injection:

- vault.hashicorp.com/agent-inject: "true"
- vault.hashicorp.com/role: "payments-app"
- vault.hashicorp.com/agent-inject-secret-config.txt: "secret/data/payments-app"

Validation confirmed:
- Admission webhook successfully modified the Pod.
- Vault Agent authenticated using Kubernetes authentication.
- Pod reached Running status with 2/2 containers ready.
- Injected secret file was present and non-empty at /vault/secrets/config.txt.

The temporary test Pod and manifest were removed after successful validation.

## 8. Validation Performed

The following areas were validated:

- Vault initialization and unsealed status.
- KV Version 2 secret storage and retrieval.
- Vault policy permissions.
- Kubernetes authentication role configuration.
- TokenReview reviewer permissions.
- Kubernetes CA certificate configuration.
- Vault Agent Injector admission webhook.
- Vault Agent authentication.
- Successful secret file injection into a test Pod.

## 9. Security Considerations

- Development mode is for local testing only.
- Development storage is in-memory and is not persistent.
- The development root token must not be used in production.
- The reviewer token is sensitive and must never be committed to Git.
- Real passwords and production credentials must never be committed to Git.
- Production deployments require secure storage, TLS, restricted policies, authentication and audit logging.
- The current external Vault endpoint uses HTTP and is suitable only for this isolated development lab.
- Production environments must use a properly secured Vault deployment and TLS.

## 10. Implementation Status

Local Vault development server: Tested successfully.

KV Version 2 secrets engine: Verified.

Payments read policy: Created and validated.

Kubernetes authentication: Configured and tested.

TokenReview integration: Configured and validated.

Vault Agent Injector: Installed and tested.

Secret injection into Kubernetes Pod: Verified successfully.

Temporary test resources: Cleaned up.

Production deployment: Not performed.
