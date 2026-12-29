\# Falco Runtime Security Compatibility Assessment



\## 1. Overview



This document records the initial assessment of Falco runtime security integration for the Security-Hardened Kubernetes Platform project.



\## 2. Environment Details



| Component | Detected Value |

|---|---|

| Kubernetes | v1.36.1 |

| Node | desktop-control-plane |

| Operating System | Linux (WSL2) |

| Architecture | amd64 |

| Kernel | 6.18.58.1-microsoft-standard-WSL2 |

| Container Runtime | containerd 2.3.1 |



\## 3. Initial Checks



\- Kubernetes node status: Ready

\- Falco Pods: Not detected

\- BPF filesystem: Available

\- Kernel tracing filesystem: Available

\- Helm: Blocked by Windows Application Control policy



\## 4. Compatibility Findings



The development environment uses Docker Desktop Kubernetes on Windows with WSL2.



According to the official Falco Kubernetes Quickstart, Docker Desktop on Windows and macOS is not supported for this deployment method.



Availability of BPF and tracing filesystem paths does not independently confirm full Falco driver compatibility.



\## 5. Deployment Status



Falco has not been installed.



Deployment is deferred until a compatible Linux Kubernetes environment is available and its kernel, driver and runtime requirements are verified.



\## 6. Existing Components



The following existing components must remain unaffected:



\- HashiCorp Vault

\- Prometheus

\- Node Exporter

\- Grafana



\## 7. Conclusion



The initial Falco compatibility assessment is complete.



No Falco workloads or cluster-level security changes were applied during this assessment.



This is a development environment assessment, not a production compatibility certification.



\## 8. Official References



\- https://falco.org/docs/getting-started/falco-kubernetes-quickstart/

\- https://falco.org/docs/setup/kubernetes/



