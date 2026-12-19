# Kubernetes Network Policy Design

## 1. Objective
Implement zero-trust network segmentation for the FinServ Digital Kubernetes platform.

## 2. Payments Namespace

Planned application labels:
- app: payments-api
- app: payments-worker

Policies:
- payments-default-deny.yaml: Denies ingress and egress by default.
- payments-allow-dns.yaml: Allows DNS traffic to CoreDNS on UDP/TCP port 53.

## 3. Identity Namespace

Policies:
- identity-default-deny.yaml: Denies ingress and egress by default.
- identity-allow-dns.yaml: Allows DNS traffic to CoreDNS on UDP/TCP port 53.

## 4. Customer Namespace

Policies:
- customer-default-deny.yaml: Denies ingress and egress by default.
- customer-allow-dns.yaml: Allows DNS traffic to CoreDNS on UDP/TCP port 53.

## 5. Validation Results

- Payments default-deny: Server-side dry-run passed.
- Payments DNS allow: Server-side dry-run passed.
- Identity default-deny: Server-side dry-run passed.
- Identity DNS allow: Server-side dry-run passed.
- Customer default-deny: Server-side dry-run passed.
- Customer DNS allow: Server-side dry-run passed.
- Isolated NetworkPolicy ingress enforcement test: Passed.
- Payments, Identity and Customer workloads: Not deployed.
- Project policies: Prepared but not applied.

## 6. Implementation Status

NetworkPolicy manifests are prepared and validated locally.
Application-specific ingress and egress rules and workload-level testing are pending.

## 7. Security Scope

This is a local development project.
It does not represent production deployment or formal PCI-DSS certification.
