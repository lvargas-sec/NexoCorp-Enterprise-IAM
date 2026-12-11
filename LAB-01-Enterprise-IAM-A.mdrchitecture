# NexoCorp Enterprise IAM Architecture

## 1. Project Overview

This project is part of my IAM-SOC Analyst learning roadmap.

The objective is to design an enterprise Identity and Access Management (IAM) architecture for a fictional organization.

The project focuses on identity governance, role-based access control, privileged access management, and identity lifecycle processes.

**Project Type:** IAM Architecture and Governance
**Environment:** Simulated Enterprise
**Difficulty:** Beginner / Intermediate
**Status:** In Progress

---

## 2. Business Scenario

NexoCorp Technologies is a fictional organization with 20 employees distributed across four departments:

- Information Technology
- Human Resources
- Finance
- Operations

The organization faces three security challenges:

1. Employees retain permissions after changing departments.
2. Administrative privileges are granted without formal approval.
3. Departing employees are not consistently deprovisioned.

The goal is to design IAM controls that address these risks.

---

## 3. Project Objectives

- Design an enterprise identity structure.
- Implement Role-Based Access Control (RBAC) principles.
- Apply the Principle of Least Privilege.
- Define Joiner, Mover, and Leaver workflows.
- Establish privileged access governance.
- Design access request and approval procedures.
- Identify potential IAM security risks.
- Document security controls and recommendations.

---

## 4. Organizational Structure

The organization consists of four departments.

### Information Technology
- IT Manager
- System Administrators
- Help Desk Analysts

### Human Resources
- HR Manager
- HR Specialists

### Finance
- Finance Manager
- Finance Analysts

### Operations
- Operations Manager
- Operations Analysts

The organizational structure defines reporting relationships.

System permissions are managed separately through role-based access policies.




[NexoCorp IAM Architecture]


<img width="1082" height="642" alt="NexoCorp Technologies" src="https://github.com/user-attachments/assets/86e6374a-6baf-4f01-bec1-d6fc1d6aac58" />


---

## 5. Role-Based Access Control

RBAC assigns permissions to roles rather than granting permissions individually to every employee.

The access model uses four permission levels:

| Permission | Description |
|------------|-------------|
| N | No Access |
| R | Read Only |
| RW | Read and Write |
| A | Administrative |

Access is assigned based on business responsibilities.

### Security Principles

- Least Privilege
- Need-to-Know
- Separation of Duties
- Role-Based Authorization

<img width="1529" height="608" alt="RBAC_Matrix" src="https://github.com/user-attachments/assets/87c5f5f6-c454-48b4-967c-9b47b4df97e7" />

---

## 6. Identity Lifecycle Management

The project defines three identity lifecycle processes.

### Joiner

When an employee joins the organization:

1. HR submits an onboarding request.
2. The manager confirms the employee's role.
3. IAM identifies the required permissions.
4. Access approvals are recorded.
5. The account and permissions are provisioned.
6. Authentication controls are configured.
7. Access is verified.
8. Evidence is documented.

### Mover

When an employee changes departments:

1. HR confirms the transfer.
2. The new manager confirms the required role.
3. IAM reviews existing permissions.
4. Obsolete access is removed.
5. New access is provisioned.
6. Effective permissions are verified.
7. Changes are documented.

### Leaver

When an employee leaves the organization:

1. HR submits an authorized termination notification.
2. IAM disables applicable access at the approved time.
3. Active sessions are revoked where supported.
4. Application entitlements are removed.
5. Access revocation is verified.
6. Audit evidence is retained.


[NexoCorp RBAC_Matrix]

<img width="1183" height="813" alt="Identity Lifecycle" src="https://github.com/user-attachments/assets/b158c932-94ff-43c5-b7f4-663dc55c50d4" />

---

## 7. Privileged Access Management

Privileged accounts require additional security controls.

Examples include:

- System Administrator accounts
- Domain Administrator accounts
- Service accounts
- Emergency access accounts

### Recommended Controls

- Separate standard and administrative accounts.
- Restrict administrative permissions.
- Require appropriate approvals.
- Use temporary elevation where supported.
- Monitor privileged activity.
- Review administrative permissions periodically.
- Revoke unnecessary privileges.


[NexoCorp Privileged_Access]


<img width="915" height="499" alt="Privileged_Access-Access Request" src="https://github.com/user-attachments/assets/d5c94ddd-9672-4c66-af37-0a58fe1049b9" />

---

## 8. Access Request Governance

Access requests must include:

- Request ID
- Employee identity
- Requested resource
- Business justification
- Resource owner
- Approver
- Approval status
- Access duration
- Provisioning status
- Verification evidence

Requests must be evaluated against least-privilege and business-necessity requirements.


[NexoCorp Access_Request]


<img width="202" height="403" alt="Access_Request" src="https://github.com/user-attachments/assets/819b7869-7973-4378-ab9d-02e8efdf4d7e" />

---

## 9. Security Considerations

The IAM architecture addresses risks such as:

### Excessive Permissions

Users may receive more access than their roles require.

Mitigation:
Apply RBAC and conduct periodic access reviews.

### Privilege Mismanagement

Administrative permissions may be assigned unnecessarily.

Mitigation:
Use delegated administration and privileged access controls.

### Incomplete Deprovisioning

Former employees may retain access.

Mitigation:
Implement formal offboarding procedures and verify revocation.

### Unauthorized Cross-Department Access

Employees may access information outside their responsibilities.

Mitigation:
Require resource-owner approval and restrict access scope.

[NexoCorp Security_Findings]

<img width="458" height="397" alt="Security_Findings" src="https://github.com/user-attachments/assets/0122d1bf-9f48-47fb-97ae-e5deb074e60e" />


---

## 10. Project Deliverables

Planned project artifacts:

- Organizational architecture diagram
- RBAC access matrix
- Joiner/Mover/Leaver workflows
- Privileged access matrix
- Access request records
- IAM security findings

---

## 11. Tools Used

- diagrams.net
- Microsoft Excel
- Markdown
- GitHub

---

## 12. Lessons Learned

This section will be completed after the lab.

Topics to document:

- Differences between IAM, PAM, and IGA.
- How RBAC supports least privilege.
- Importance of identity lifecycle management.
- Risks associated with excessive privileges.
- Importance of access approvals and audit evidence.

---

## 13. Next Steps

The next project will implement an Active Directory environment to demonstrate identity administration.

Planned activities:

- Deploy Windows Server.
- Configure Active Directory Domain Services.
- Create organizational units.
- Create users and security groups.
- Configure delegated permissions.
- Test authentication and authorization.

---

## Disclaimer

This project uses a fictional organization and synthetic identity data for educational purposes.

No production infrastructure or real employee information is used.
```[cite: 1, 2, 3, 4, 5, 6]
