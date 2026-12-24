# Metrics Server TLS Troubleshooting

## Environment
- Platform: Docker Desktop Kubernetes
- Kubernetes node: desktop-control-plane
- Component: Metrics Server

## Problem
Metrics Server pods are running but not ready (0/1).

## Observed Error
`tls: failed to verify certificate: x509: certificate signed by unknown authority`

Metrics Server also reports `no metrics to serve`.

## Investigation
1. Installed Metrics Server using the official Kubernetes Metrics Server manifest.
2. Resolved the initial kubelet hostname SAN mismatch by preferring the node hostname.
3. Inspected the kubelet serving certificate.
4. Compared its Authority Key Identifier with available Kubernetes CA certificates.
5. Inspected kubelet PKI files and configuration.
6. Inspected Docker Desktop node mounts.

## Root Cause
The CA that issued the kubelet serving certificate was not identified among the inspected Kubernetes PKI certificates.

Metrics Server therefore cannot validate the kubelet serving certificate.

## Security Decision
TLS certificate verification has not been disabled.

No kubelet certificates or private keys have been replaced.

## Current Status
Investigated; pending a secure certificate-trust solution.

## Impact
Metrics commands such as `kubectl top nodes` and `kubectl top pods` are unavailable while Metrics Server remains unready.

This local issue does not invalidate the project's RBAC, NetworkPolicy, Pod Security, or Vault configurations.