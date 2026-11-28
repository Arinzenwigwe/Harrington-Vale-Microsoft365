# Entra ID — as-built implementation record

## Environment
- Case study: Harrington & Vale LLP (fictional)
- Lab tenant/domain: `cosatech.com.ng`
- Planned UPN convention: `firstname.harrington@cosatech.com.ng`
- Scope: users, groups, ownership, admin-role architecture, PIM, named locations, Conditional Access and validation.

## Group inventory

| Group | Owners | Direct members | State |
|---|---:|---:|---|
| `SG-HVL-Project-Team` | 2 | 4 | Count confirmed; second owner name to verify |
| `SG-HVL-Partners` | 2 | 5 | Arinze Nwigwe and Gloria Chidiebere |
| `SG-HVL-Solicitors` | Verify | Verify | User reported completed |
| `SG-HVL-Finance` | 2 | 4 | Arinze Nwigwe and Gloria Chidiebere |
| `SG-HVL-HR` | 2 | 4 | Arinze Nwigwe and Samuel Adetunji (user-reported) |
| `SG-HVL-IT-Admins` | 4 | 4 | Four IT colleagues are owners and members (user-reported) |
| `SG-HVL-Manchester` | Verify | 30 | Screenshot confirms direct-member count |
| `SG-HVL-Leeds` | Verify | 30 | Screenshot confirms direct-member count |
| `SG-HV-CA-Admin-Pilot` | Verify | 1 test admin previously reported | Re-verify |

## Finance group record
**Owners:** Arinze Nwigwe; Gloria Chidiebere.  
**Direct members:** Amara Okeke; Hauwa Garba; Oluwaseun Ojo; Tomiwa Adebayo.  
Owners and Members views were visible in the working-session screenshots.

## Office groups
- `SG-HVL-Manchester`: 30 direct members.
- `SG-HVL-Leeds`: 30 direct members.

The 30/30 office assignment was proposed because the source roster did not specify office locations. Screenshots confirm counts, not the real-world validity of each office assignment. Treat this as a lab assumption until approved.

## Ownership versus directory roles
Group owners can manage group membership/settings. They do **not** automatically receive Entra directory roles. Do not treat `SG-HVL-IT-Admins` as a directory-role assignment group unless a separate approved design is implemented.

## Admin tiers — target design, not verified as configured
| Tier | Role scope | Target control |
|---|---|---|
| Tier 0 | Global Administrator | Restricted eligible assignment; MFA, approval where supported, justification, short activation and audit |
| Tier 1 | Exchange, Teams, SharePoint administrators | Eligible assignment, MFA, justification and time limit |
| Tier 2 | Narrow helpdesk roles | Standing access only where justified; monthly access review |

PIM remains pending verification of Entra ID P2 / Entra ID Governance entitlement.

## Conditional Access / named locations — target design
1. Review existing policies and security defaults.
2. Do not invent Manchester/Leeds public IP ranges.
3. Use approved office egress IP ranges only.
4. Confirm pilot group membership.
5. Start in report-only or limited pilot mode.
6. Test emergency access before enforcement.
7. Capture sign-in logs and policy evaluation evidence.

## Design variance
The playbook's example groups are `H&V-Partners`, `H&V-Associates`, `H&V-Paralegals`, `H&V-Administration`, and `H&V-IT-Admins`. The lab actually uses the nine `SG-HVL-*` groups listed above. Record this as a design variance.
