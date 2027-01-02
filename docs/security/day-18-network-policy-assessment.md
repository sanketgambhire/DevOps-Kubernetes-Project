\# Day 18 – Kubernetes NetworkPolicy Infrastructure and RBAC Assessment



\## 1. Objective



Assess Kubernetes NetworkPolicy API availability, CNI-level policy infrastructure, RBAC permissions, and the current NetworkPolicy deployment status.



\## 2. Environment



\- Kubernetes: v1.36.1

\- Cluster: Docker Desktop

\- CNI: Kindnet

\- Namespace scope: All namespaces



\## 3. NetworkPolicy API Verification



Command:

```powershell

kubectl api-resources --api-group=networking.k8s.io

```



Result:

\- NetworkPolicy API is available.

\- API resource: `networkpolicies`

\- API version: `networking.k8s.io/v1`



\## 4. Kindnet Infrastructure Assessment



Kindnet image:

`kindest/kindnetd:v20260528-9350166c`



Image digest:

`sha256:e44e5463fce88882cdd5da8c626840ac5d980a30d322c3d4484009f548ba76de`



Findings:

\- Kindnet DaemonSet is running.

\- NetworkPolicy-related nftables table exists: `inet kindnet-network-policies`.

\- NFQUEUE 101 rules are configured.

\- Pod IP sets were empty during inspection.

\- Kindnet has NetworkPolicy list and watch permissions.



These findings indicate NetworkPolicy-related infrastructure is present. Actual traffic enforcement has not been independently verified.



\## 5. RBAC Assessment



Kindnet ClusterRole includes:

\- Nodes: list, watch

\- Pods: list, watch

\- Namespaces: list, watch

\- NetworkPolicies: list, watch



The ClusterRoleBinding associates the role with the `kindnet` ServiceAccount in `kube-system`.



\## 6. Existing NetworkPolicy Status



Command:

```powershell

kubectl get networkpolicies -A

```



Result:

\- No live NetworkPolicy resources were found.



Repository manifests exist for:

\- Payments default deny and DNS allow

\- Identity default deny and DNS allow

\- Customer default deny and DNS allow

\- Platform default deny and DNS allow



These manifests are repository configurations only; they are not currently deployed.



\## 7. Security Findings



| Area | Assessment |

|---|---|

| NetworkPolicy API | Available |

| Kindnet policy infrastructure | Present |

| NetworkPolicy RBAC | List/watch configured |

| Live NetworkPolicies | None found |

| Actual traffic enforcement | Not verified |

| Namespace isolation | Not currently demonstrated |



\## 8. Recommendations



1\. Validate NetworkPolicy enforcement in a separate compatible test environment.

2\. Apply default-deny policies only after validating required application traffic.

3\. Add explicit DNS and application communication allow rules.

4\. Verify ingress and egress isolation through controlled traffic tests.

5\. Reassess namespace isolation before production deployment.



\## 9. Conclusion



The Kubernetes cluster exposes the NetworkPolicy API and contains Kindnet NetworkPolicy-related infrastructure and RBAC permissions.



However, no live NetworkPolicy resources were found, and actual traffic enforcement has not been independently tested.



Therefore, NetworkPolicy enforcement and namespace isolation remain unverified.



\*\*Day 18 Status: Assessment completed – Enforcement validation pending.\*\*



No cluster resources were modified during this assessment.

