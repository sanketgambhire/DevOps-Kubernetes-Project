\# Day 16 – Kubernetes Security Posture Validation



\## 1. Objective



The objective of Day 16 was to review the current Kubernetes security posture of the Security-Hardened Kubernetes Platform.



The validation focused on RBAC, NetworkPolicies, ResourceQuotas, LimitRanges, Pod Security Standards, workload security configurations, and Vault integration.



\*\*Environment:\*\* Docker Desktop Kubernetes  

\*\*Kubernetes Version:\*\* v1.36.1  

\*\*Validation Type:\*\* Read-only inspection and server-side dry-run



\## 2. Namespace Security Review



The following application namespaces were inspected:



\- payments

\- identity

\- customer

\- platform

\- monitoring



The repository namespace manifest specifies Pod Security Admission labels:



\- enforce: baseline

\- audit: baseline

\- warn: baseline



However, the live application namespaces currently have:



\- enforce: privileged

\- audit: baseline

\- warn: baseline



This is a configuration mismatch between the repository and the running cluster.



The monitoring namespace does not currently have these Pod Security labels.



No namespace labels were modified during this validation.



\## 3. RBAC Validation



The custom Role `payments-pod-reader` was inspected in the payments namespace.



Configured permissions:



\- Resources: pods

\- Verbs: get, list, watch



The RoleBinding `payments-pod-reader-binding` associates this Role with the `payments-app` ServiceAccount.



Authorization checks:



| Permission | Result |

|---|---|

| Get pods | Allowed |

| Delete pods | Denied |



\*\*Result:\*\* The payments application ServiceAccount has the intended read-only Pod permissions.



\## 4. NetworkPolicy Review



Eight NetworkPolicy manifests were found in the repository:



\- Payments default deny

\- Payments DNS allow

\- Identity default deny

\- Identity DNS allow

\- Customer default deny

\- Customer DNS allow

\- Platform default deny

\- Platform DNS allow



Live cluster inspection:



`kubectl get networkpolicies -A`



Result: No NetworkPolicy resources were found.



The active CNI configuration was inspected, but NetworkPolicy enforcement capability was not confirmed.



\*\*Result:\*\* NetworkPolicy manifests exist, but policies are not currently applied in the cluster.



\## 5. ResourceQuota and LimitRange Validation



The repository contains:



\- Four ResourceQuota manifests

\- Four LimitRange manifests



Server-side dry-run validation was successful:



`kubectl apply --dry-run=server -f k8s/resource-quotas/`



`kubectl apply --dry-run=server -f k8s/limit-ranges/`



All eight manifests passed API server validation.



Live cluster inspection found no active ResourceQuota or LimitRange resources.



\*\*Result:\*\* Manifests are valid, but resource controls are not currently enforced by these resources in the cluster.



\## 6. Pod Security and Workload Review



\### Grafana



\- Runs as non-root (UID 472).

\- Uses RuntimeDefault seccomp profile.

\- Privilege escalation is disabled.

\- All Linux capabilities are dropped.

\- Read-only root filesystem is not enabled.



\### Prometheus



\- Runs as non-root (UID 65534).

\- Uses RuntimeDefault seccomp profile.

\- Privilege escalation is disabled.

\- All Linux capabilities are dropped.



\### Node Exporter



\- Runs as non-root.

\- Privilege escalation is disabled.

\- All Linux capabilities are dropped.

\- Host filesystem paths are mounted read-only.

\- Uses hostPath volumes for host metrics collection.



\*\*Security observation:\*\* hostPath volumes are not permitted by Pod Security Baseline. This workload needs special consideration when enforcing Baseline or Restricted policies.



\### Vault Agent Injector



\- Runs as non-root (UID 100).

\- Uses group ID 1000.

\- Privilege escalation is disabled.

\- All Linux capabilities are dropped.

\- Liveness, readiness, and startup probes are configured.

\- Container resource requests and limits are not explicitly configured.



\### Vault Connectivity Test Pod



The historical connectivity test Pod completed successfully with exit code 0.



\- Container ran as UID 101.

\- No hostPath volume was configured.

\- Explicit Pod securityContext was not configured.



