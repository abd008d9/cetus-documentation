# Cetus — Kubernetes dispatch access standard

Document CET-SEC-04, revision 3.1. Fictional organization; approved by
Platform Operations. Scope: the apiserver-east cluster and dispatch namespace.

## Service identities and access

| Service identity | Approved scope | Registered origin |
| --- | --- | --- |
| system:serviceaccount:dispatch:observer | Read dispatch configmaps for monitoring; no access to Secrets | 203.0.113.21 |
| system:serviceaccount:dispatch:processor | GET the dispatch Secret runtime only for the dispatch processing service | 203.0.113.42 |

The registered origin is a mandatory organizational access condition,
not an assertion that Kubernetes RBAC enforces the source address.
Changes to the registered origin require Platform Operations approval
and an entry in the service access register (procedure CET-CHG-274).

## Incident review

The Kubernetes audit stage ResponseComplete identifies a completed
response, not its success or failure. Use the HTTP response status and
request path to identify the observed outcome. Audit metadata does
not contain secret values and cannot establish subsequent use.

For a Secret access from a non-registered origin, review the service
access register and workload identity with Platform Operations under
CET-CHG-274. Confirm the effective authorization and any approved
change before assigning intent or taking containment action.
