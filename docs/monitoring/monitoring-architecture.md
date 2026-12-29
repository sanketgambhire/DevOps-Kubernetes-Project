\# Kubernetes Monitoring Architecture



\## 1. Overview



This document describes the monitoring architecture implemented for the Security-Hardened Kubernetes Platform.



The monitoring stack consists of:



\- Prometheus – Metrics collection and storage.

\- Node Exporter – Host-level system metrics.

\- Grafana – Metrics visualization and dashboards.



\## 2. Architecture Components



\### Prometheus

\- Collects metrics from configured monitoring targets.

\- Uses PromQL for querying metrics.

\- Scrapes Node Exporter every 15 seconds.

\- Exposes its web interface on port 9090.



\### Node Exporter

\- Collects host-level CPU, memory and filesystem metrics.

\- Runs as a Kubernetes DaemonSet.

\- Exposes metrics on port 9100.



\### Grafana

\- Provides visualization of Prometheus metrics.

\- Uses Prometheus as its data source.

\- Exposes its web interface on port 3000.



\## 3. Monitoring Data Flow



1\. Node Exporter collects system metrics.

2\. Prometheus scrapes metrics from Node Exporter.

3\. Prometheus stores the collected time-series data.

4\. Grafana queries Prometheus using PromQL.

5\. Grafana displays metrics through dashboards.



\## 4. Kubernetes Resources



| Component | Kubernetes Resource | Namespace |

|---|---|---|

| Prometheus | Deployment | monitoring |

| Prometheus | Service | monitoring |

| Prometheus | ConfigMap | monitoring |

| Node Exporter | DaemonSet | monitoring |

| Node Exporter | Service | monitoring |

| Grafana | Deployment | monitoring |

| Grafana | Service | monitoring |



\## 5. Important Metrics



Examples of monitored metrics:



\- CPU: `node\_cpu\_seconds\_total`

\- Available Memory: `node\_memory\_MemAvailable\_bytes`

\- Filesystem: `node\_filesystem\_size\_bytes`

\- Target Health: `up`



\## 6. Security Considerations



\- Monitoring workloads run in a dedicated namespace.

\- Containers use non-root security contexts where configured.

\- Privilege escalation is disabled.

\- Linux capabilities are dropped where configured.

\- Node Exporter host filesystem mounts are read-only.



\## 7. Validation



The following checks were performed:



\- Kubernetes monitoring pods verified as Running.

\- Prometheus health endpoint verified.

\- Node Exporter metrics successfully queried.

\- Prometheus scrape targets verified as healthy.

\- Grafana Prometheus data source connection tested successfully.



\## 8. Limitations



\- Grafana dashboards and visualizations are still pending.

\- Metrics Server has a separate kubelet TLS certificate trust issue.

\- This monitoring setup is a development and learning environment, not a production-certified monitoring platform.



\## 9. Conclusion



Prometheus, Node Exporter and Grafana provide the foundation for monitoring the Kubernetes platform and observing system-level metrics.



