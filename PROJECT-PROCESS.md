# Project process and delivery summary

## Scope
Harrington & Vale LLP is a fictional 60-person legal firm with Manchester and Leeds offices. `cosatech.com.ng` is the lab tenant/domain. The playbook covers seven phases:

1. Tenant foundation
2. Entra ID and PIM
3. Exchange Online
4. Teams Phone
5. Teams Meetings and webinars
6. SharePoint case management
7. Validation and handover

The playbook estimates 12–18 hours over three weeks. Use synthetic users, sample case files and test messages.

## Delivery lifecycle
1. **Configure** the service/control.
2. **Document** setting, owner, date and rationale.
3. **Test** expected behaviour.
4. **Capture evidence** using sanitised screenshots/logs.
5. **Update GitHub** with configuration, test outcome and evidence link.

Use statuses: `Not started`, `In progress`, `Blocked`, `Tested`, `Complete`.

## Workstream exit criteria

| Phase | Workstream | Exit evidence |
|---|---|---|
| 1 | Tenant foundation | Domain/subscription/admin access, service health and Exchange provisioning checked |
| 2 | Entra ID and PIM | Users/groups, admin tiers, named locations, Conditional Access and PIM activation tested |
| 3 | Exchange Online | Migration runbook, mailboxes, transport rules, holds, DLP, attachment controls and DNS authentication tested/documented |
| 4 | Teams Phone | PSTN option selected/documented; five resource accounts, two auto-attendants and three queues designed/configured as supported |
| 5 | Teams Meetings | Four meeting policies, webinar design, recording controls and retention configured/tested as licensed |
| 6 | SharePoint | Case site, metadata, content type and seven-year retention label tested |
| 7 | Validation/handover | Acceptance tests, diagrams, screenshots, onboarding guide, cost report and GitHub complete |

## Entra process completed to date
The lab tenant has a scenario user population and nine security groups. Group membership and ownership were configured in the Entra portal. Members and owners are managed separately. Group ownership is not the same as a directory role. Department headings in planning lists are allocation aids; all office-group users appear together in one direct-members list.

## Remaining work
### Entra
Verify all group owners/members; confirm CA pilot membership; design role tiers; confirm PIM licensing; create named locations only from approved office public IPs; configure Conditional Access in report-only/limited pilot; test emergency access; capture audit evidence.

### Tenant foundation / Exchange
Check Exchange Online service health, Exchange Online Plan 2 for the intended test user, and Exchange Admin Center access. Record exact errors. Do not create mailboxes or transport rules before readiness is established.

### Teams Phone
Compare Microsoft Calling Plan, Operator Connect and Direct Routing over 36 months. Confirm tenant-region/provider eligibility before purchasing numbers. Design five resource accounts, two auto-attendants and three queues; test overflow, timeout and fallback.

### Teams Meetings / Purview
Create four meeting policies for Partners, Associates, Paralegals and External-Facing meetings. Validate webinar capacity and recording/retention licensing. Test retention and deletion/disposition separately.

### SharePoint
Create case-management site/library with Case Number, Partner, Client, Status and Confidentiality metadata. Create Case File content type; test upload, editing, search and seven-year retention.

## Handover standard
An incoming engineer must understand what was configured, who owns each workload, which decisions are assumptions/deviations, which tests passed/failed/are blocked, and where evidence is stored.
