# PCI-DSS v4.0 Compliance Mapping to Kubernetes Controls

## 1\. Purpose

This document maps relevant PCI-DSS v4.0 requirements to the proposed security controls in the FinServ Digital Kubernetes platform.

The objective is to support audit readiness by identifying:

* Relevant PCI-DSS requirements.
* Proposed Kubernetes and infrastructure controls.
* Evidence required to demonstrate control operation.
* Controls that require organizational or cloud-provider involvement.

## 2\. Project Scope

Project: Security-Hardened Kubernetes Platform for FinServ Digital

Platform namespaces:

* payments
* identity
* customer
* platform

Environment strategy:

* Development
* Staging
* Production

Important: This is a design and implementation mapping document. It does not establish PCI-DSS certification or prove that all controls are implemented and operating effectively.

## 3\. PCI-DSS Requirement Mapping

|PCI-DSS Requirement|Requirement Summary|Proposed Platform Controls|Evidence Required|
|-|-|-|-|
|Req. 1|Install and maintain network security controls|Default-deny NetworkPolicies, approved ingress and egress rules, CNI policy enforcement, ingress controller and WAF|NetworkPolicy YAMLs, network-flow diagrams, connectivity test results|
|Req. 2|Apply secure configurations to system components|Development: Privileged enforcement with Baseline audit and warnings; Staging: Baseline enforcement target; Production: Restricted enforcement target; CIS Kubernetes Benchmark and hardened container configurations|Development namespace labels and server-side dry-run validation; Staging and Production profiles documented as targets; kube-bench reports pending|
|Req. 3|Protect stored account data|Encryption at rest, etcd encryption, encrypted persistent volumes, HashiCorp Vault for sensitive data, secure deletion procedures|Vault configuration, encryption settings, storage encryption evidence|
|Req. 4|Protect cardholder data during transmission|TLS for application communication, ingress TLS, service-mesh mTLS for service-to-service communication|TLS configuration, certificate records, mTLS validation results|
|Req. 5|Protect systems and networks from malicious software|Container image vulnerability scanning, trusted image sources, runtime detection with Falco, endpoint protection for nodes|Image scan reports, Falco rules and alerts, node security evidence|
|Req. 6|Develop and maintain secure systems and software|CI/CD security checks, dependency scanning, image signing, SBOM generation, admission control|Pipeline configuration, scan reports, signed image verification|
|Req. 7|Restrict access by business need-to-know|Kubernetes RBAC, least-privilege Roles and RoleBindings, namespace isolation, Vault policies|RBAC manifests, access matrix, kubectl auth can-i test results|
|Req. 8|Identify users and authenticate access|OIDC integration, individual user identities, workload ServiceAccounts, MFA for administrative access|Authentication configuration, identity-provider settings, MFA policy evidence|
|Req. 9|Restrict physical access to cardholder data|Physical security of data centers and hosting facilities managed by the cloud or infrastructure provider|Provider compliance reports, facility access policies, responsibility documentation|
|Req. 10|Log and monitor all access to system components|Kubernetes API audit logging, Falco runtime alerts, centralized logging, SIEM integration|Audit policy, sample audit events, Falco alerts, centralized log records|
|Req. 11|Test security of systems and networks regularly|Kubernetes configuration scanning, vulnerability scanning, authorized penetration testing, periodic security reviews|kube-bench reports, vulnerability reports, authorized test reports, remediation records|
|Req. 12|Support information security with organizational policies|Security policies, incident response procedures, risk assessments, staff awareness and security responsibilities|Approved policies, risk assessment records, training records, incident response playbook|

## 4\. Namespace-Level Security Controls

The platform uses four domain-separated namespaces:

|Namespace|Purpose|Proposed Security Controls|
|-|-|-|
|payments|Payment processing services|RBAC, NetworkPolicies, ResourceQuota, LimitRange; Development PSS: Privileged enforce, Baseline audit/warn|
|identity|Authentication and identity services|RBAC, NetworkPolicies, ResourceQuota, LimitRange; Development PSS: Privileged enforce, Baseline audit/warn|
|customer|Customer-facing services|RBAC, NetworkPolicies, ResourceQuota, LimitRange; Development PSS: Privileged enforce, Baseline audit/warn|
|platform|Shared platform services|RBAC, NetworkPolicies, ResourceQuota, LimitRange; Development PSS: Privileged enforce, Baseline audit/warn|

ResourceQuota controls aggregate resource consumption within a namespace.

LimitRange controls default, minimum and maximum resource settings for individual containers.

These controls support resource governance and workload isolation. They do not independently establish PCI-DSS compliance.

## 5\. Evidence Collection Plan

The following evidence should be collected as the project progresses:

1. Namespace YAML manifests.
2. ResourceQuota and LimitRange YAML manifests.
3. RBAC roles, bindings and access test results.
4. NetworkPolicy manifests and connectivity test results.
5. Vault policies and encryption configuration.
6. Pod Security and admission-control configuration.
7. CI/CD image scanning and signing results.
8. Kubernetes API audit policy and sample logs.
9. Falco detection rules and alert records.
10. Monitoring dashboards and incident response documentation.
11. Security scanning and authorized testing reports.
12. Organizational security policies and provider compliance evidence.

## 6\. Current Implementation Status

|Control Area|Current Project Evidence|Status|
|-|-|-|
|Namespace separation|Four namespace YAMLs created and validated; namespaces created locally|Validated locally|
|ResourceQuota|Four YAML files passed server-side dry-run validation (not applied)|Server-side dry-run passed|
|LimitRange|Four YAML files passed server-side dry-run validation (not applied)|Server-side dry-run passed|
|RBAC|Payments ServiceAccount, Role and RoleBinding applied; permission tests passed|Validated locally|
|NetworkPolicies|Payments, Identity, Customer and Platform default-deny and DNS allow manifests created; server-side dry-run passed; isolated ingress enforcement test passed|Prepared; project policies not applied|
|Vault|Not yet configured|Pending|
|Audit logging|Not yet configured|Pending|
|Falco|Not yet configured|Pending|
|CI/CD security|Not yet configured|Pending|

## 7\. Responsibility Boundaries

Some PCI-DSS controls cannot be fulfilled through Kubernetes manifests alone.

Examples:

* Physical data-center security depends on the hosting provider and facility operator.
* Organizational security policies require management approval and enforcement.
* Identity-provider MFA requires identity-system configuration.
* Encryption and key management require validated infrastructure and application configurations.
* Security testing requires documented testing procedures and remediation evidence.

Responsibilities must be assigned and evidence retained for each applicable control.

## 8\. Conclusion

The proposed Kubernetes platform uses network isolation, least-privilege access, secure workload configurations, secrets management, vulnerability scanning, audit logging and runtime monitoring to support PCI-DSS security objectives.

This document is a working control-mapping draft. Each control must be implemented, tested, reviewed and supported by appropriate evidence before any compliance claim is made.

Formal PCI-DSS assessment and certification remain outside the scope of this project document.


