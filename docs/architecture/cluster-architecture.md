# Kubernetes Cluster Architecture

## 1. Project Overview
FinServ Digital requires a secure, scalable and highly available Kubernetes platform.

## 2. Environment Strategy

### Development (DEV)
- Used by developers.
- Application development and initial testing.
- Isolated from production workloads.

### Staging (STAGING)
- Used for pre-production testing.
- Validates application releases.
- Mirrors production configuration where practical.

### Production (PROD)
- Runs live business applications.
- Uses a dedicated Kubernetes cluster.
- Requires strict access control and network isolation.

## 3. Kubernetes Architecture

### Control Plane
- API Server: Handles Kubernetes API requests.
- Scheduler: Assigns Pods to suitable Worker Nodes.
- Controller Manager: Maintains desired cluster state.
- etcd: Stores cluster data.

### Worker Nodes
- Kubelet: Manages Pods on each node.
- Container Runtime: Runs containers.
- Pods: Host application containers.
- Networking: Enables workload communication.

## 4. High Availability Strategy
- Use multiple Control Plane nodes.
- Use an odd-numbered etcd cluster for quorum.
- Distribute Worker Nodes across availability zones where supported.
- Configure load balancing for API Server access.
- Plan application replicas and health checks.
- Regularly back up etcd and test recovery procedures.

## 5. Namespace Strategy

Proposed business namespaces:
- payments
- identity
- customer
- platform

Each namespace will have appropriate RBAC, ResourceQuotas and NetworkPolicies.

## 6. Security Strategy
- Least-privilege RBAC.
- Network Policies.
- Secrets management using HashiCorp Vault.
- Container image scanning and signing.
- Pod Security Standards.
- Centralized monitoring and audit logging.

## 7. Project Scope
This document describes the proposed architecture. It does not claim that separate production clusters or high availability have already been deployed.

## 8. Node Pool Strategy

Node pools group worker nodes according to workload requirements.

### Development Environment
- System Pool: Runs Kubernetes system components.
- Application Pool: Runs development workloads.
- Designed for development and testing.

### Staging Environment
- System Pool: Runs Kubernetes system components.
- Application Pool: Runs pre-production workloads.
- Configuration should closely resemble production.

### Production Environment
- System Pool: Runs Kubernetes system components.
- Application Pool: Runs live business workloads.
- Distribute nodes across availability zones where supported.
- Configure suitable resource capacity and workload isolation.

### Node Pool Security
- Apply appropriate access controls.
- Use workload scheduling rules where required.
- Monitor node resource utilization.
- Separate critical workloads where appropriate.

## 9. Network Boundaries

- DEV, STAGING and PROD use separate Kubernetes clusters.
- Production workloads must remain isolated from development workloads.
- Kubernetes NetworkPolicies control permitted Pod communication.
- Apply default-deny network policies where appropriate.
- Allow only explicitly required communication between workloads.
- Restrict access to sensitive services and secrets.

## 10. High Availability Design

- Use multiple Control Plane nodes in a self-managed production cluster.
- Use an odd-numbered etcd cluster for quorum.
- Provide reliable API Server access through a load balancer.
- Distribute worker nodes across availability zones where supported.
- Configure application replicas and health checks.
- Maintain regular etcd backups and test restoration procedures.

