# Architecture and process diagrams

## End-to-end delivery lifecycle

```mermaid
flowchart LR
 A[Requirements and scope] --> B[Tenant foundation]
 B --> C[Entra ID and PIM]
 C --> D[Exchange Online]
 D --> E[Teams Phone]
 E --> F[Teams Meetings]
 F --> G[SharePoint and Purview]
 G --> H[Acceptance tests]
 H --> I[Evidence and handover]
 I --> J[GitHub repository]
```

## Entra identity and group structure

```mermaid
flowchart TB
 T[Cosatech lab tenant<br/>cosatech.com.ng]
 T --> U[Scenario user accounts]
 T --> G[Security groups]
 G --> P[SG-HVL-Project-Team]
 G --> PA[SG-HVL-Partners]
 G --> S[SG-HVL-Solicitors]
 G --> F[SG-HVL-Finance]
 G --> H[SG-HVL-HR]
 G --> IT[SG-HVL-IT-Admins]
 G --> M[SG-HVL-Manchester]
 G --> L[SG-HVL-Leeds]
 G --> CA[SG-HV-CA-Admin-Pilot]
 T --> R[Directory role assignments<br/>separate from group ownership]
 T --> PIM[Privileged Identity Management]
 T --> CAP[Conditional Access]
 CA --> CAP
 PIM --> R
```

## Privileged access decision sequence

```mermaid
flowchart TD
 A[Identify admin task] --> B{Directory role required?}
 B -- No --> C[Use group membership/ownership only]
 B -- Yes --> D[Select least-privileged role]
 D --> E{PIM entitlement available?}
 E -- Yes --> F[Eligible assignment + MFA + justification + time limit]
 E -- No --> G[Document limitation and approved alternative]
 F --> H[Conditional Access pilot]
 G --> H
 H --> I[Test sign-in and emergency access]
 I --> J[Capture audit and test evidence]
```
