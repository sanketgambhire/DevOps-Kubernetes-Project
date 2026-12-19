# Kubernetes Pod Security Standards

## 1. Objective

Apply Kubernetes Pod Security Admission (PSA) to reduce container security risks across the FinServ Digital platform.

## 2. Security Profiles

| Environment | Enforce | Audit | Warn |
|---|---|---|---|
| Development | Privileged | Baseline | Baseline |
| Staging | Baseline | Baseline | Baseline |
| Production | Restricted | Restricted | Restricted |

## 3. Development Namespaces

The following namespaces belong to the local development environment:

- payments
- identity
- customer
- platform

Development uses Baseline audit and warning checks. Enforcement is set to Privileged so violations can be evaluated without blocking development workloads.

## 4. Validation

- Namespace labels inspected.
- Baseline enforcement test performed in the Payments namespace.
- Test Pod using host networking was rejected under Baseline enforcement.
- Test used server-side dry-run; no Pod was created.

## 5. Implementation Scope

Development configuration is validated locally.
Staging and production profiles are documented as target configurations and are not deployed.

This project does not represent production deployment or formal PCI-DSS certification.
