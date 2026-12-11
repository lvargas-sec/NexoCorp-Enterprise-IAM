# LAB 01 — Entra Tenant and Conditional Access (MFA)

> NexoCorp Enterprise IAM Architecture — hands-on implementation, Week 1
> Date: 2026-12-11
> Status: Complete — tested and verified
> Related repo: [NexoCorp-Enterprise-IAM](https://github.com/lvargas-sec/NexoCorp-Enterprise-IAM)

This lab implements the Week 1 design from LAB 01 in a live Microsoft Entra tenant: a cloud-only tenant, a P2 trial, licensed test users, and a Conditional Access policy that requires MFA. It is the proof behind the access matrix and lifecycle diagram already documented in the README.

---

## 1. Environment

| Item | Value |
| --- | --- |
| Tenant name | Directorio predeterminado |
| Primary domain | `soulbthotmail.onmicrosoft.com` |
| License (before) | Microsoft Entra ID Free |
| License (lab) | Microsoft Entra ID P2 — Trial, 100 licenses |
| Security Defaults | Disabled (required for Conditional Access) |

> Note: this tenant already existed under the Microsoft account used for signup. The Azure free trial had already been used once, so no new free trial was available. No Pay-As-You-Go subscription was created.

## 2. Users

| User | UPN | Role | License | Usage location |
| --- | --- | --- | --- | --- |
| Luciano Vargas | (existing account) | Global Administrator | Entra ID P2 | Mexico |
| Lab Admin | `labadmin@soulbthotmail.onmicrosoft.com` | Global Administrator (cloud-only) | Entra ID P2 | Mexico |
| Test User | `test.user@soulbthotmail.onmicrosoft.com` | User (standard, no admin role) | Entra ID P2 | Mexico |

Lab Admin is a cloud-only account created inside the tenant. It is used for administration and for the trial activation, so a policy mistake on a test user cannot lock out the only admin.

## 3. What was built

### 3.1 Entra ID P2 trial

1. Signed in to the Azure portal and confirmed the existing tenant.
2. In the Entra admin center, went to **Identity → Billing → Licenses → All products**.
3. Clicked **Try / Buy → Activate** and selected **Microsoft Entra ID P2** (P1 was not listed in the Activate panel; P2 includes everything in P1, including Conditional Access).
4. Completed the trial checkout in the Microsoft 365 admin center.
5. Verified in **Billing → Licenses**: Microsoft Entra ID P2, 100 available, 0 assigned.

### 3.2 License assignment

Assigned the P2 license to Lab Admin, Luciano Vargas, and Test User (2/100, then 3/100 assigned).

### 3.3 Conditional Access policy

| Field | Value |
| --- | --- |
| Policy name | `LAB-CA-01-Require-MFA-TestUser` |
| State | On |
| Users (Include) | Test User only |
| Users (Exclude) | — (admins are not in scope, so they are unaffected) |
| Target resources | All resources (formerly "All cloud apps") |
| Conditions | None configured |
| Grant | Require multifactor authentication |
| Session | No controls selected |

## 4. Test results

| # | Test | Expected | Result |
| --- | --- | --- | --- |
| 1 | First sign-in as Test User to office.com / myaccount.microsoft.com | MFA setup is forced | ✅ Passed — prompted to set up MFA with Microsoft Authenticator |
| 2 | Second sign-in as Test User, password only | MFA is required before access | ✅ Passed — Authenticator approval/code required, sign-in succeeded after approval |
| 3 | Sign-in as Test User, welcome page | Access granted after MFA | ✅ Passed — "Welcome back, Test User" at myaccount.microsoft.com |

Evidence: successful Test User sign-in to myaccount.microsoft.com after MFA approval; policy listed as **On** in Conditional Access → Policies.

## 5. Troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| "Looks like you already have an Azure account" / free trial unavailable | The Microsoft account already had an Azure account; the free trial is one per customer | Used the existing tenant instead of creating a new one; did not create a Pay-As-You-Go subscription |
| Try / Buy button greyed out in Licenses | Signed in with an external / Microsoft account user, not a cloud-only Entra user | Created cloud-only Global Admin `labadmin@…`, signed in as that user in an Incognito window, Try / Buy worked |
| License assignment failed: "invalid usage location" | Usage location was not set on the user | Set Usage location to **Mexico** for Lab Admin, Luciano Vargas, and Test User before assigning licenses |
| Microsoft Entra ID P1 not listed in Activate | Only Suite, ID Governance, and P2 were offered | Activated the P2 trial instead — P2 is a superset of P1 and includes Conditional Access |
| "Require app protection policy" ticked in Grant | Extra control selected by accident | Unticked it; only **Require multifactor authentication** remains selected |
| Policy created in Report-only | Report-only is the default Enable policy setting | Switched Enable policy to **On** before clicking Create — Report-only only logs, it does not enforce |
| Conditional Access would not run with Security Defaults | Security Defaults and Conditional Access cannot run together | Disabled Security Defaults in Entra ID → Properties → Manage Security defaults |

## 6. Lessons learned

- **Test on a throwaway user, never on an admin.** Targeting only Test User meant a misconfigured policy could not lock out the tenant.
- **A license is not just a purchase — it needs a usage location.** Entra will not assign a license to a user with no country set.
- **Report-only is not On.** A policy in Report-only looks complete but enforces nothing; always verify State = On in the Policies list.
- **Security Defaults and Conditional Access are mutually exclusive.** Disabling Security Defaults is a prerequisite, not an optional step.
- **P2 includes P1.** When P1 is not offered as a trial, P2 unlocks the same Conditional Access features.
- **Keep a cloud-only Global Admin.** An external/Microsoft-account admin cannot do everything in the portal; a cloud-only admin can, and it is the break-glass account if the primary admin is locked out.

## 7. Extension — group-based enforcement

Completed 2026-12-11, same day as the main lab.

### 7.1 Group

| Field | Value |
| --- | --- |
| Group name | `LAB-Test-Users` |
| Group type | Security |
| Membership type | Assigned |
| Description | Test users for Conditional Access labs |
| Owner | Lab Admin |
| Members | Test User, Finance User |

### 7.2 Policy change

Changed `LAB-CA-01-Require-MFA-TestUser` from **1 user** (Test User, individually) to **1 group** (`LAB-Test-Users`). State remained **On**; target resources, Grant (Require MFA), and Session were unchanged. Policy update confirmed in Conditional Access → Policies (Modified 12/11/26, 2:53:21 PM).

### 7.3 Second test user

| User | UPN | Role | License | Usage location |
| --- | --- | --- | --- | --- |
| Finance User | `finance.user@soulbthotmail.onmicrosoft.com` | User (standard, no admin role) | Entra ID P2 | Mexico |

Finance User was added to `LAB-Test-Users` after creation.

### 7.4 Test result

| # | Test | Expected | Result |
| --- | --- | --- | --- |
| 4 | First sign-in as Finance User to office.com / myaccount.microsoft.com | MFA setup is forced, because Finance User is in the group | ✅ Passed — MFA setup required, sign-in successful after setup |

**Conclusion:** the policy now applies to the whole group automatically. Adding a new member to `LAB-Test-Users` enforces MFA on that user without editing the policy again — this is the enterprise pattern, instead of naming users one by one in a policy.

## 8. Extensions 2–4 — negative test, logs / What-If, department groups

Completed 2026-12-11, after the group extension in §7.

### 8.1 Negative test — removing a user from the group

- Removed Finance User from `LAB-Test-Users` ("Member successfully removed").
- Signed in as Finance User with password only: **no MFA was requested**, sign-in succeeded.
- Finance User had forgotten the password during this test; self-service reset failed ("You can't reset your own password because password reset isn't properly set up for your organization"), so Lab Admin reset it via Users → Active users → Finance User → Reset password.
- Re-added Finance User to `LAB-Test-Users` (group back to 2 members: Test User + Finance User).
- **Conclusion:** the policy is scoped to the group, not the user. Out of the group = no MFA; in the group = MFA required.

### 8.2 Sign-in logs + What-If

Sign-in logs (Last 24 hours, User contains Finance, OfficeHome / My Profile) show the contrast clearly:

| Conditional Access | Authentication | Meaning |
| --- | --- | --- |
| Not Applied | Single-factor | Finance User out of the group (negative test) — password alone was enough |
| Success | Multifactor | Finance User in the group — policy applied, MFA required and satisfied |

Other log rows: Interrupted (50055) and Failure (50126) entries also appear for Finance User; they are failed/interrupted attempts, not policy failures.

What-If simulation (Finance User, Cloud apps → Office 365 Exchange Online, Device platform Windows, Client app Browser): **Evaluation result — 1 policy found, Policies that will apply: LAB-CA-01-Require-MFA-TestUser, Grant: Require multifactor authentication, State: On.** Note: the tool warns "Classic policies are not evaluated by this tool", but it still listed LAB-CA-01 as applying.

### 8.3 NexoCorp department groups

Created in Entra to match the README §4 organizational structure (all Security, Assigned, owner Lab Admin):

| Group | Description |
| --- | --- |
| `NexoCorp-IT` | Information Technology department — NexoCorp |
| `NexoCorp-HR` | Human Resources department — NexoCorp |
| `NexoCorp-Finance` | Finance department — NexoCorp |
| `NexoCorp-Operations` | Operations department — NexoCorp |

Members: Finance User was added to `NexoCorp-Finance` (1 member). The other three groups were created empty, ready for LAB 02 (Active Directory) users.

## 9. Next steps

- Next lab in the roadmap: LAB 02 — Build an Active Directory domain (see README §13).
- In LAB 02, map the NexoCorp department groups to AD organizational units and users.
