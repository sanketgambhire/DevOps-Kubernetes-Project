

\# Day 20: NetworkPolicy Implementation Plan



\## 1. Objective



The objective of Day 20 is to prepare a safe NetworkPolicy implementation plan for the Security-Hardened Kubernetes Platform.



The assessment focuses on:



\- Reviewing current Kubernetes workloads and Services.

\- Identifying application communication requirements.

\- Verifying Prometheus and Node Exporter endpoints.

\- Reviewing Grafana and Vault connectivity requirements.

\- Identifying potential risks associated with default-deny policies.

\- Preparing a namespace-wise NetworkPolicy implementation strategy.



\*\*Execution type:\*\* Read-only assessment and implementation planning.



\*\*Cluster changes:\*\* None.



No NetworkPolicies were applied during this activity.



\## 2. Kubernetes Workload Inventory



The following workloads were observed during the assessment.



| Namespace | Workload | Observed Status |

|---|---|---|

| kube-system | CoreDNS | 2/2 Running |

| kube-system | etcd | 1/1 Running |

| kube-system | kube-apiserver | 1/1 Running |

| kube-system | kube-controller-manager | 1/1 Running |

| kube-system | kube-scheduler | 1/1 Running |

| kube-system | kube-proxy | 1/1 Running |

| kube-system | kindnet | 1/1 Running |

| kube-system | Metrics Server | Two Pods, both 0/1 |

| local-path-storage | Local Path Provisioner | 1/1 Running |

| monitoring | Grafana | 1/1 Running |

| monitoring | Prometheus | 1/1 Running |

| monitoring | Node Exporter | 1/1 Running |

| platform | Vault Agent Injector | 1/1 Running |



A historical Vault connectivity-test Pod was also present in Completed state.



The payments, identity, and customer namespaces did not have application Pods during this inventory.



\### Metrics Server Observation



Both Metrics Server Pods were observed in Running state but were not Ready.



The previously identified kubelet certificate validation issue remains a separate operational concern and is not addressed by this NetworkPolicy planning activity.



\## 3. Kubernetes Service Inventory



The following Services were identified:



| Service | Namespace | ClusterIP | Port |

|---|---|---|---|

| kubernetes | default | 10.96.0.1 | 443/TCP |

| kube-dns | kube-system | 10.96.0.10 | 53 UDP/TCP |

| metrics-server | kube-system | 10.96.102.224 | 443/TCP |

| grafana | monitoring | 10.96.27.91 | 3000/TCP |

| node-exporter | monitoring | 10.96.21.213 | 9100/TCP |

| prometheus | monitoring | 10.96.90.109 | 9090/TCP |

| vault-agent-injector-svc | platform | 10.96.194.161 | 443/TCP |



The Vault server is running outside the Kubernetes Pod network in a Docker container.



Its observed endpoint is:



`172.19.0.5:8200`



\## 4. Prometheus Scrape Configuration



The Prometheus ConfigMap `prometheus-config` was inspected.



Observed configuration:



\- Scrape interval: 15 seconds.

\- Evaluation interval: 15 seconds.

\- Prometheus self-monitoring target: `localhost:9090`.

\- Node Exporter target: `node-exporter.monitoring.svc.cluster.local:9100`.



\### 4.1 Node Exporter Communication



The Node Exporter Service endpoint was verified:



`10.244.0.22:9100`



The Prometheus Service endpoint was also verified:



`10.244.0.21:9090`



This confirms that both Services have backend endpoints listed.



The planned communication requirement is:



| Source | Destination | Protocol | Port | Purpose |

|---|---|---|---|---|

| Prometheus | Node Exporter | TCP | 9100 | Metrics scraping |

| Prometheus | CoreDNS | UDP/TCP | 53 | DNS resolution |



\*\*Limitation:\*\* Endpoint presence confirms Service backend configuration. It does not independently prove successful traffic under NetworkPolicy enforcement.



\## 5. Grafana Communication Requirements



The Grafana Deployment was inspected.



Observed configuration:



\- Namespace: monitoring.

\- Container port: 3000/TCP.

\- Image: `grafana/grafana:latest`.

\- Replicas: 1.

\- Available replicas: 1.

\- Non-root execution configured.

\- RuntimeDefault seccomp profile configured.

\- All Linux capabilities dropped.

\- Privilege escalation disabled.



The Grafana datasource provisioning directory was empty.



The Grafana application had previously been configured with a Prometheus datasource through its UI, and datasource connectivity had been tested successfully.



The planned communication requirement is:



| Source | Destination | Protocol | Port |

|---|---|---|---|

| Grafana | Prometheus Service | TCP | 9090 |

| Grafana | CoreDNS | UDP/TCP | 53 |



The exact datasource URL was not independently recovered from the Deployment manifest during this assessment.



\## 6. Vault Agent Injector Communication Requirements



The Vault Agent Injector was inspected in the `platform` namespace.



Observed configuration:



\- Injector Pod: 1/1 Running.

\- Injector image: `hashicorp/vault-k8s:1.8.0`.

\- Injector Service: `vault-agent-injector-svc`.

\- Service port: 443.

\- Backend Pod port: 8080.

\- Vault endpoint: `http://172.19.0.5:8200`.



The injector Pod successfully accessed the Vault health endpoint during the connectivity assessment.



\### 6.1 Planned Communication Paths



| Source | Destination | Protocol | Port | Purpose |

|---|---|---|---|---|

| Injector Pod | Vault Docker endpoint | TCP | 8200 | Vault API communication |

| Kubernetes API Server | Injector webhook endpoint | TCP | 8080 | Admission webhook |

| Injector Pod | CoreDNS | UDP/TCP | 53 | DNS, when required |

| Vault server | Kubernetes API | TCP | 6443 | Kubernetes TokenReview |



Important distinctions:



\- Vault performs Kubernetes TokenReview authentication.

\- The Vault server is outside the Kubernetes Pod network.

\- Kubernetes NetworkPolicies apply to Pod traffic and do not automatically govern arbitrary traffic from the external Docker container.

\- The injector Service exposes port 443 and forwards traffic to the Pod on port 8080.

\- The API-server-to-webhook traffic path must be validated against the actual cluster networking implementation.



\### 6.2 Vault Security Considerations



The following items require further review before production use:



\- Vault communication currently uses HTTP.

\- Kubernetes issuer validation is disabled.

\- The injector webhook uses `failurePolicy: Ignore`.

\- The injector ClusterRole has permission to patch MutatingWebhookConfigurations.



These are security review items and were not changed during Day 20.



\## 7. Existing NetworkPolicy Baseline



The command `kubectl get networkpolicy -A` returned:



`No resources found`



Therefore:



\- No live NetworkPolicy objects were found.

\- Existing repository YAML files have not been applied to the cluster.

\- Actual NetworkPolicy traffic enforcement remains unverified.



The repository contains eight previously reviewed NetworkPolicy manifests:



\- Four namespace-specific default-deny policies.

\- Four namespace-specific DNS allow policies.



The default-deny policies select all Pods in their respective namespaces and define both Ingress and Egress policy types.



The DNS policies allow UDP/TCP port 53 to CoreDNS Pods selected by the `k8s-app=kube-dns` label.



\## 8. Proposed Namespace-Wise Implementation Strategy



\### 8.1 Payments Namespace



Planned baseline:



\- Default-deny ingress and egress.

\- Explicit DNS egress.

\- Explicit application-to-application communication.

\- Explicit Vault access for workloads that require secrets.



No application workload currently exists in this namespace.



\### 8.2 Identity Namespace



Planned baseline:



\- Default-deny ingress and egress.

\- Explicit DNS egress.

\- Required identity service communication.

\- Explicit application dependencies.



No application workload currently exists in this namespace.



\### 8.3 Customer Namespace



Planned baseline:



\- Default-deny ingress and egress.

\- Explicit DNS egress.

\- Required customer application communication.

\- Explicit dependencies on approved backend services.



No application workload currently exists in this namespace.



\### 8.4 Platform Namespace



Planned baseline:



\- Default-deny ingress and egress.

\- Explicit DNS egress where required.

\- Review Vault Agent Injector connectivity.

\- Review admission webhook traffic.

\- Assess external Vault endpoint reachability.



The platform default-deny policy must not be applied until its effect on the injector and required communication paths has been evaluated.



\### 8.5 Monitoring Namespace



A dedicated monitoring communication policy design is required.



Planned communication requirements:



| Source | Destination | Protocol | Port |

|---|---|---|---|

| Grafana | Prometheus | TCP | 9090 |

| Prometheus | Node Exporter | TCP | 9100 |

| Monitoring Pods | CoreDNS | UDP/TCP | 53 |



Additional ingress rules must be considered for approved monitoring access.



The exact ingress source and access requirements must be established before creating policies.



\## 9. NetworkPolicy Implementation Risks



The following risks were identified:



| Risk | Potential Impact | Mitigation |

|---|---|---|

| Applying default-deny without allow rules | Application connectivity disruption | Identify required flows first |

| Blocking DNS | Service name resolution failure | Add DNS egress rules |

| Blocking Prometheus scraping | Missing monitoring metrics | Allow TCP 9100 |

| Blocking Grafana datasource traffic | Grafana dashboards lose Prometheus data | Allow TCP 9090 |

| Blocking injector-to-Vault traffic | Vault integration disruption | Assess TCP 8200 path |

| Restricting webhook traffic | Admission and injection problems | Validate API-server webhook path |

| Assuming external Docker traffic is Pod traffic | Incorrect policy design | Review Docker and Kubernetes network boundaries |



\## 10. Safe Deployment Strategy



The following staged strategy is proposed:



1\. Finalize namespace communication requirements.

2\. Review Pod labels and namespace selectors.

3\. Prepare dedicated allow policies for required application flows.

4\. Validate monitoring communication requirements.

5\. Review platform and Vault connectivity separately.

6\. Validate the intended behavior in a controlled test environment.

7\. Apply policies only after explicit approval.

8\. Verify DNS, monitoring, Vault connectivity, and application behavior.

9\. Maintain a rollback plan before live deployment.



Policies should be applied incrementally rather than introducing restrictive policies across every namespace simultaneously.



\## 11. Validation Requirements for Future Implementation



Before declaring NetworkPolicy implementation successful, the following checks should be completed:



\- Verify intended DNS resolution.

\- Verify Prometheus-to-Node Exporter connectivity.

\- Verify Grafana-to-Prometheus connectivity.

\- Verify Vault Agent Injector-to-Vault connectivity.

\- Validate webhook admission behavior.

\- Test expected allowed traffic.

\- Test expected denied traffic using controlled workloads.

\- Verify that existing system and monitoring workloads remain healthy.

\- Confirm actual policy enforcement through traffic tests.



A successful `kubectl apply` alone is not proof of NetworkPolicy enforcement.



\## 12. Day 20 Conclusion



Day 20 completed the read-only NetworkPolicy implementation planning assessment.



The existing workload inventory, Service ports, Prometheus scrape configuration, Grafana Deployment, Vault Agent Injector connectivity requirements, and NetworkPolicy baseline were reviewed.



The monitoring communication requirements were identified, including Prometheus-to-Node Exporter TCP 9100 and Grafana-to-Prometheus TCP 9090.



The Vault integration requires separate consideration because the Vault server runs outside the Kubernetes Pod network.



No live NetworkPolicies were deployed, and no cluster configuration was modified.



\*\*Day 20 outcome:\*\* NetworkPolicy implementation strategy and communication requirements documented for future controlled deployment.



\---



\*\*Project:\*\* Security-Hardened Kubernetes Platform  

\*\*Day:\*\* 20  

\*\*Activity:\*\* NetworkPolicy Implementation Planning  

\*\*Execution Type:\*\* Read-only assessment and planning  

\*\*Cluster Changes:\*\* None





