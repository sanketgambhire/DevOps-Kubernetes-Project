# Kubernetes RBAC Matrix

## 1. Purpose
This document defines least-privilege access for the Payments application.

## 2. ServiceAccount
- Name: payments-app
- Namespace: payments

## 3. Role
- Name: payments-pod-reader
- Namespace: payments
- Resources: Pods
- Allowed verbs: get, list, watch

## 4. RoleBinding
- Name: payments-pod-reader-binding
- Subject: payments-app ServiceAccount
- Role: payments-pod-reader

## 5. Permission Validation

| Test | Expected Result | Actual Result |
|---|---|---|
| Get Pods in payments | Yes | Yes |
| Delete Pods in payments | No | No |
| Get Pods in identity | No | No |
| Get Secrets in payments | No | No |

## 6. Security Benefits
- Least-privilege access
- Namespace isolation
- No unnecessary Secret access
- Read-only Pod permissions

## 7. Implementation Status
RBAC manifests were applied to the local Docker Desktop Kubernetes cluster.
Permission checks were successfully validated using kubectl auth can-i.

This is a local project validation, not a production security certification.
