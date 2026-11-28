# Security policy and control register

| Control | Design intent | Status |
|---|---|---|
| Group membership | Assigned security groups for project, departments, offices and pilot | Partly implemented |
| Group ownership | Named owners for delegated group management | Partly evidenced |
| Directory roles | Separate from group ownership; least privilege | Pending |
| PIM | Eligible assignments, MFA, justification, time limits, approval where supported | Pending licensing/configuration validation |
| Named locations | Approved Manchester/Leeds public egress IP ranges only | Pending |
| Conditional Access | Admin-focused policy, report-only/limited pilot, emergency access tested | Pending |
| Access reviews | Monthly review for helpdesk assignment as playbook proposes | Pending |

## Guardrails
- Group ownership is not a substitute for directory roles.
- Do not grant Global Administrator as a workaround for missing workload permissions.
- Verify PIM licensing.
- Review security defaults and existing CA policies before changes.
- Test emergency access before CA enforcement.
