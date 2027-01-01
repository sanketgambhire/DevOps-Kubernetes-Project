\# Day 17 – Kubernetes Workload Security Hardening



\## 1. Objective



The objective of Day 17 was to inspect the security configurations of Kubernetes application workloads and system components, identify potential hardening opportunities, and document security observations without disrupting the running cluster.



The assessment focused on:

\- Container security contexts

\- Privilege escalation and Linux capabilities

\- Resource requests and limits

\- HostPath volumes and host networking

\- Image version management

\- Workload availability and operational concerns



\## 2. Environment



| Component | Configuration |

|---|---|

| Kubernetes context | docker-desktop |

| Kubernetes version | v1.36.1 |

| Node | desktop-control-plane |

| Monitoring | Prometheus, Grafana, Node Exporter |

| Secrets management | HashiCorp Vault Agent Injector |

| CNI | kindnet |



\## 3. Workload Security Assessment



\### 3.1 Node Exporter



\*\*Positive security controls:\*\*

\- Runs as a non-root user.

\- Privilege escalation disabled.

\- All Linux capabilities dropped.

\- Read-only root filesystem.

\- CPU and memory requests and limits configured.

\- Service account token automount disabled.



\*\*Observations:\*\*

\- Uses hostPath mounts for `/proc`, `/sys`, and `/`.

\- HostPath access introduces host-level exposure.

\- HostPath usage may conflict with Pod Security Baseline enforcement.



\*\*Recommendation:\*\* Review hostPath requirements and maintain read-only mounts wherever possible.



\### 3.2 Grafana



\*\*Positive security controls:\*\*

\- Runs as non-root user.

\- Privilege escalation disabled.

\- All capabilities dropped.

\- Seccomp RuntimeDefault configured.

\- CPU and memory requests and limits configured.



\*\*Observations:\*\*

\- Root filesystem is writable.

\- Container image uses the `latest` tag.



\*\*Recommendation:\*\*

\- Evaluate read-only root filesystem compatibility with Grafana data and temporary directories.

\- Pin the Grafana image to a tested version or digest.



\### 3.3 Prometheus



\*\*Positive security controls:\*\*

\- Runs as a non-root user.

\- Privilege escalation disabled.

\- All capabilities dropped.

\- Seccomp RuntimeDefault configured.

\- CPU and memory requests and limits configured.

\- Configuration mounted read-only.



\*\*Observations:\*\*

\- Pod-level security context is empty.

\- Container-level controls provide the primary hardening observed during inspection.



\*\*Recommendation:\*\* Review whether additional pod-level security settings are appropriate and compatible.



\### 3.4 Vault Agent Injector



\*\*Positive security controls:\*\*

\- Runs as a non-root user.

\- Privilege escalation disabled.

\- All capabilities dropped.

\- Liveness, readiness, and startup probes configured.

\- Dedicated ServiceAccount configured.



\*\*Observations:\*\*

\- Injector container has no explicit resource requests or limits.

\- External Vault address uses HTTP.



\*\*Recommendation:\*\*

\- Define appropriate resource requests and limits through Helm configuration.

\- Use TLS-protected Vault communication in production environments.



\### 3.5 Metrics Server



\*\*Positive security controls:\*\*

\- Runs as a non-root user.

\- Privilege escalation disabled.

\- All capabilities dropped.

\- Read-only root filesystem.

\- Seccomp RuntimeDefault configured.

\- CPU and memory requests configured.

\- Temporary storage provided through emptyDir.



\*\*Observations:\*\*

\- CPU and memory limits are not configured.

\- Kubelet TLS certificate validation is failing.

\- Deployment reports `ProgressDeadlineExceeded`.

\- Metrics Server is unavailable, so `kubectl top` is not operational.



\*\*Recommendation:\*\*

\- Investigate the kubelet serving certificate trust configuration.

\- Configure appropriate resource limits after reviewing workload requirements.

\- Validate Metrics Server availability after resolving the TLS issue.



No insecure TLS verification bypass was introduced.



\### 3.6 CoreDNS



\*\*Positive security controls:\*\*

\- Read-only root filesystem.

\- All capabilities dropped except `NET\_BIND\_SERVICE`.

\- Read-only ConfigMap mount.

\- CPU and memory requests configured.

\- Memory limit configured.

\- Liveness and readiness probes configured.

\- Two replicas available.



\*\*Observations:\*\*

\- `runAsNonRoot` is not explicitly configured.

\- Seccomp RuntimeDefault is not explicitly configured.

\- CPU limit is not configured.



\*\*Recommendation:\*\* Evaluate additional security context settings while preserving DNS functionality.



\### 3.7 Local Path Provisioner



\*\*Positive security controls:\*\*

\- Dedicated ServiceAccount.

\- Configuration mounted from a ConfigMap.

\- ConfigMap mount is read-only.

\- Deployment is available.



\*\*Observations:\*\*

\- Container resources are not configured.

\- Explicit container security context is absent.

\- Pod-level security context is empty.



\*\*Recommendation:\*\*

\- Review the storage provisioner's host filesystem requirements.

\- Evaluate compatible non-root and privilege restrictions.

\- Configure resource requests and limits after workload assessment.



Avoid applying restrictive settings without validating storage provisioning compatibility.



\### 3.8 kube-proxy



\*\*Positive observations:\*\*

\- Version-tagged image.

\- Dedicated ServiceAccount.

\- Read-only `/lib/modules` mount.

\- One replica available.



\*\*Security considerations:\*\*

\- Privileged container enabled.

\- Host networking enabled.

\- HostPath mounts used.

\- Container resources are not configured.



\*\*Recommendation:\*\* Preserve required node networking functionality. Review the minimum privileges and resource requirements supported by the cluster configuration before considering changes.



\### 3.9 kindnet CNI



\*\*Positive observations:\*\*

\- `privileged: false`.

\- CPU and memory requests and limits configured.

\- `/lib/modules` mounted read-only.

\- One replica available.



\*\*Security considerations:\*\*

\- Uses `NET\_ADMIN` and `NET\_RAW` capabilities.

\- Host networking enabled.

\- Multiple hostPath mounts.

\- Explicit non-root and seccomp settings are absent.



\*\*Recommendation:\*\* Retain the networking capabilities required by the CNI and evaluate hostPath access and additional security controls without disrupting cluster networking.



\## 4. Consolidated Findings



| Area | Finding | Priority |

|---|---|---|

| Metrics Server | Kubelet TLS validation failure | High |

| Grafana | Writable root filesystem | Medium |

| Grafana | Image uses latest tag | Medium |

| Vault Injector | Resource requests and limits absent | Medium |

| Local Path Provisioner | Security context and resources absent | Medium |

| Node Exporter | HostPath exposure | Medium |

| kube-proxy | Privileged execution and host networking | Review |

| kindnet | HostPath and network capabilities | Review |

| CoreDNS | Explicit non-root and seccomp settings absent | Low |

| Metrics Server | Resource limits absent | Medium |



Priorities are qualitative assessment labels, not results of an automated vulnerability scan.



\## 5. Pod Security Admission Considerations



The assessment identified differences between application workload hardening and Kubernetes system component requirements.



Examples:

\- Node Exporter requires host filesystem visibility.

\- kube-proxy requires node networking privileges.

\- kindnet requires networking capabilities and host access.

\- Local Path Provisioner requires storage-related filesystem access.



System components should not be blindly modified to satisfy restrictive Pod Security policies. Compatibility and operational requirements must be evaluated first.



\## 6. Recommended Hardening Roadmap



1\. Investigate and resolve Metrics Server TLS validation.

2\. Review resource requests and limits for Vault Injector and Local Path Provisioner.

3\. Evaluate Grafana read-only root filesystem compatibility.

4\. Replace unpinned image tags with tested versions or digests.

5\. Review Node Exporter hostPath exposure.

6\. Evaluate CoreDNS non-root and seccomp settings.

7\. Review kube-proxy and kindnet permissions without disrupting networking.

8\. Perform functional validation after any future hardening changes.



\## 7. Validation Status



| Validation | Result |

|---|---|

| Workload inventory | Completed |

| Node Exporter inspection | Completed |

| Grafana inspection | Completed |

| Prometheus inspection | Completed |

| Vault Injector inspection | Completed |

| Metrics Server inspection | Completed |

| CoreDNS inspection | Completed |

| Local Path Provisioner inspection | Completed |

| kube-proxy inspection | Completed |

| kindnet inspection | Completed |

| Configuration changes | None |

| Functional regression testing | Not performed |



\## 8. Important Notes



\- This activity was a configuration inspection and security assessment.

\- No Kubernetes workload configurations were modified.

\- No production deployment or formal compliance certification is claimed.

\- Metrics Server TLS validation remains an outstanding operational issue.

\- Findings are based on the inspected live Kubernetes resource configurations.



\## 9. Conclusion



Day 17 completed a security review of nine Kubernetes workloads and system components.



The assessment identified existing security controls, potential hardening opportunities, host access considerations, resource configuration gaps, and an outstanding Metrics Server TLS issue.



The findings will be used to guide future workload hardening while maintaining cluster stability and service availability.



\*\*Day 17 Status: Security Inspection Completed.\*\*



