

\# Day 19: NetworkPolicy and Vault Connectivity Assessment



\## 1. Objective



The objective of Day 19 was to perform a read-only assessment of the existing Kubernetes NetworkPolicy configurations and Vault Agent Injector connectivity.



The assessment focused on:



\- Reviewing NetworkPolicy manifests.

\- Verifying DNS policy selectors.

\- Reviewing Vault Agent Injector service and webhook configuration.

\- Checking Vault connectivity from the injector Pod.

\- Reviewing Kubernetes authentication configuration and RBAC.

\- Identifying network flows that require explicit consideration before applying default-deny policies.



\*\*Important:\*\* This was an assessment-only activity. No NetworkPolicies were applied, no workloads were created, and no live cluster configuration was modified.



\## 2. NetworkPolicy Manifest Review



The following eight manifests were reviewed:



| Namespace | Manifest | Purpose |

|---|---|---|

| payments | payments-default-deny.yaml | Deny ingress and egress by default |

| payments | payments-allow-dns.yaml | Allow DNS traffic |

| identity | identity-default-deny.yaml | Deny ingress and egress by default |

| identity | identity-allow-dns.yaml | Allow DNS traffic |

| customer | customer-default-deny.yaml | Deny ingress and egress by default |

| customer | customer-allow-dns.yaml | Allow DNS traffic |

| platform | platform-default-deny.yaml | Deny ingress and egress by default |

| platform | platform-allow-dns.yaml | Allow DNS traffic |



\### 2.1 Default-Deny Policies



All four default-deny manifests:



\- Select all Pods in their respective namespaces.

\- Define both Ingress and Egress policy types.

\- Provide a default-deny baseline when applied.



\### 2.2 DNS Allow Policies



All four DNS policies:



\- Select all Pods in their respective namespaces.

\- Allow egress traffic to the `kube-system` namespace.

\- Select DNS Pods using the label `k8s-app: kube-dns`.

\- Permit UDP port 53 and TCP port 53.



The CoreDNS Pods were verified to have the expected `k8s-app=kube-dns` label.



\*\*Assessment:\*\* The DNS selectors and policy structures are consistent across the four namespaces.



\*\*Limitation:\*\* Selector matching was verified, but actual DNS traffic through these policies was not tested.



\## 3. NetworkPolicy Infrastructure



The following infrastructure checks were completed:



\- Kubernetes NetworkPolicy API is available.

\- Kindnet networking components are running.

\- Kindnet has permissions to list and watch NetworkPolicies.

\- The node contains the `kindnet-network-policies` nftables table.



However, no live NetworkPolicy objects were found in the cluster during this assessment.



\*\*Assessment:\*\* NetworkPolicy infrastructure is present, but actual policy enforcement has not been verified through live traffic tests.



\## 4. Vault Agent Injector Connectivity



\### 4.1 Injector Workload



The Vault Agent Injector was inspected in the `platform` namespace.



Observed status:



\- Deployment: 1/1 available.

\- Injector Pod: 1/1 Running.

\- Injector image: `hashicorp/vault-k8s:1.8.0`.

\- Vault Agent image: `hashicorp/vault:2.2.2`.



The injector uses the Vault address:



`http://172.19.0.5:8200`



\### 4.2 Injector Service



The following service configuration was verified:



\- Service: `vault-agent-injector-svc`

\- Namespace: `platform`

\- Service port: 443

\- Target Pod port: 8080

\- Endpoint: `10.244.0.11:8080`



The EndpointSlice reported the injector endpoint as ready and serving.



\### 4.3 Mutating Webhook



The MutatingWebhookConfiguration `vault-agent-injector-cfg` was reviewed.



Observed configuration:



\- Webhook name: `vault.hashicorp.com`

\- Webhook path: `/mutate`

\- Service port: 443

\- Admission resource: Pods

\- Failure policy: `Ignore`

\- CA bundle: Present



\*\*Security consideration:\*\* With `failurePolicy: Ignore`, Pod admission can continue if the webhook call fails. This may allow a Pod to be admitted without the expected Vault injection. Production environments should evaluate whether this behavior meets their security requirements.



The webhook configuration was inspected, but a fresh API-server-to-webhook admission test was not performed.



\## 5. Vault Connectivity Verification



The current injector Pod was used to check Vault health.



The Vault health endpoint returned:



\- Initialized: true

\- Sealed: false

\- Standby: false

\- Vault version: 2.2.2



This confirms that the injector Pod could reach the Vault health endpoint at the time of testing.



A separate historical connectivity-test Pod also completed successfully with exit code 0. That test was performed on December 21, 2026.



\*\*Limitation:\*\* The historical connectivity test does not establish current authentication or secret-injection success.



\## 6. Vault Kubernetes Authentication Review



The Vault Kubernetes authentication configuration was inspected.



Observed configuration:



\- Kubernetes authentication path: `auth/kubernetes`

\- Kubernetes API host: `https://desktop-control-plane:6443`

\- Token reviewer JWT: Configured

\- Kubernetes CA certificate: Present

\- Issuer validation: Disabled



The TokenReviewer ServiceAccount is:



`vault-token-reviewer`



Namespace:



`platform`



Its ClusterRoleBinding references the Kubernetes `system:auth-delegator` ClusterRole.



The following authorization check returned `yes`:



`kubectl auth can-i create tokenreviews.authentication.k8s.io --as=system:serviceaccount:platform:vault-token-reviewer`



\*\*Security consideration:\*\* Issuer validation is disabled. This setting should be reviewed before considering a production deployment.



\## 7. Vault Application Role and Policy



The `payments-app` Vault Kubernetes authentication role was inspected.



Observed configuration:



| Setting | Value |

|---|---|

| Role | payments-app |

| ServiceAccount | payments-app |

| Kubernetes namespace | payments |

| Audience | vault |

| Vault policy | payments-read |

| Token TTL | 1 hour |



The `payments-read` policy grants read access to:



`secret/data/payments-app`



The policy does not grant write or delete capabilities for this path.



The payments namespace currently has no application Pods.



\*\*Limitation:\*\* Role and policy configuration were inspected, but a fresh end-to-end Kubernetes authentication and secret-injection test was not completed during Day 19.



An earlier Vault injection test had successfully reached 2/2 Running and produced an injected configuration file. That is historical evidence, not a fresh Day 19 verification.



\## 8. RBAC Review



The following RBAC components were inspected:



\- `vault-token-reviewer-binding`

\- `system:auth-delegator`

\- `vault-agent-injector-binding`

\- `vault-agent-injector-clusterrole`



The injector ClusterRole grants permissions to get, list, watch, and patch MutatingWebhookConfigurations.



\*\*Security consideration:\*\* The `patch` permission is sensitive because it allows changes to admission webhook configuration. It should remain narrowly scoped and be reviewed periodically.



\## 9. Network Flows to Consider



Before applying default-deny NetworkPolicies, the following communication paths must be considered:



| Source | Destination | Port | Purpose |

|---|---|---:|---|

| Injector Pod | Vault endpoint | TCP 8200 | Vault health and application authentication/secret operations |

| DNS clients | CoreDNS | UDP/TCP 53 | DNS resolution |

| Kubernetes API server | Injector webhook | TCP 8080 at Pod endpoint | Admission webhook communication |

| Vault server | Kubernetes API | TCP 6443 | Kubernetes TokenReview authentication |



Important distinctions:



\- The Vault server performs Kubernetes TokenReview operations; this is not an injector-to-API-server operation.

\- The Vault server currently runs as a Docker container outside the Kubernetes Pod network.

\- Kubernetes NetworkPolicies govern Pod traffic, not arbitrary traffic originating from an external Docker container.

\- The webhook Service exposes port 443 and forwards traffic to the injector Pod on port 8080.

\- The exact effect of NetworkPolicies on API-server-to-webhook traffic must be validated for the cluster's networking implementation.



The existing platform DNS allow policy does not permit the injector's connection to Vault at `172.19.0.5:8200`.



Therefore, applying the platform default-deny policy without assessing the required communication paths could disrupt Vault integration.



\## 10. Security Findings



| Area | Finding | Status |

|---|---|---|

| NetworkPolicy manifests | Eight manifests reviewed | Reviewed |

| DNS selectors | Match CoreDNS Pod labels | Verified |

| NetworkPolicy API | Available | Verified |

| Kindnet policy infrastructure | Present | Verified |

| Live NetworkPolicies | None found | Not deployed |

| Injector workload | 1/1 Running | Verified |

| Injector Service endpoint | Ready | Verified |

| Injector to Vault health | Successful at test time | Verified |

| Webhook admission flow | Not freshly tested | Pending |

| Kubernetes authentication | Configuration reviewed | Reviewed |

| TokenReview RBAC | Authorization check returned yes | Verified |

| Fresh secret injection | Not tested | Pending |

| Production TLS | Vault endpoint currently uses HTTP | Improvement required |



\## 11. Recommendations



1\. Keep default-deny policies as the intended security baseline, but validate required application communication before deployment.

2\. Design and review explicit Vault connectivity rules before applying the platform default-deny policy.

3\. Verify DNS resolution and actual application connectivity using controlled tests.

4\. Perform a fresh Vault Kubernetes authentication and secret-injection test when a suitable test workload is available.

5\. Review the webhook `failurePolicy: Ignore` setting against the intended security requirements.

6\. Enable TLS for Vault communication before production use.

7\. Review the disabled Vault issuer validation setting.

8\. Keep injector RBAC permissions limited to the required resources and verbs.

9\. Avoid exposing Vault tokens, credentials, or sensitive command output in logs or project documentation.



\## 12. Day 19 Conclusion



Day 19 completed a read-only assessment of NetworkPolicy manifests and Vault connectivity.



The existing NetworkPolicy YAML files are structurally consistent, and their DNS selectors match the CoreDNS Pods. NetworkPolicy infrastructure is present, but no live policies are deployed and traffic enforcement remains unverified.



The Vault Agent Injector is running, its Service endpoint is ready, and a current health request from the injector Pod to Vault succeeded. Vault Kubernetes authentication, RBAC, role, and policy configurations were also reviewed.



A fresh end-to-end authentication and secret-injection test remains pending.



\*\*No live cluster changes were made during Day 19.\*\*



The next phase should focus on validating required communication paths and planning safe NetworkPolicy deployment without disrupting existing services.



\---



\*\*Project:\*\* Security-Hardened Kubernetes Platform  

\*\*Day:\*\* 19  

\*\*Activity:\*\* NetworkPolicy and Vault Connectivity Assessment  

\*\*Execution Type:\*\* Read-only assessment  

\*\*Cluster Changes:\*\* None



