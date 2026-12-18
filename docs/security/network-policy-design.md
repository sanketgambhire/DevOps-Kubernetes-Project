# Kubernetes Network Policy Design



## 1. Objective

Implement zero-trust network segmentation for the FinServ Digital Kubernetes platform.



## 2. Payments Namespace

Namespace: payments



Planned application labels:

- app: payments-api

- app: payments-worker



## 3. Default Deny

Manifest: payments-default-deny.yaml



- Denies ingress traffic by default.

- Denies egress traffic by default.

- Selects all Pods in the Payments namespace.



## 4. DNS Allow Rule

Manifest: payments-allow-dns.yaml



- Allows DNS queries to CoreDNS.

- Allows UDP port 53.

- Allows TCP port 53.

- Uses the verified CoreDNS label: k8s-app=kube-dns.



## 5. Validation Results

- Default-deny manifest: Server-side dry-run passed.

- DNS allow manifest: Server-side dry-run passed.

- Isolated NetworkPolicy ingress enforcement test: Passed.

- Payments application workloads: Not deployed.

- Project policies: Not applied yet.



## 6. Implementation Status

Policies are prepared and validated locally.

Application traffic rules and workload-level testing are pending.



## 7. Security Scope

This is a local development project.

It does not represent production deployment or formal PCI-DSS certification.


