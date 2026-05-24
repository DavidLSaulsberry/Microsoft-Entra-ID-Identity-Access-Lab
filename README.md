# Microsoft Entra ID Identity & Access Lab

**Microsoft Entra ID | Terraform | RBAC | Conditional Access**

Hi,

Here is a hands-on cloud identity and access management lab where I used Microsoft Entra ID and Terraform to automate enterprise identity provisioning and simulate real-world IAM workflows.

The project focused on identity lifecycle management, Infrastructure as Code (IaC), role-based access control (RBAC), Conditional Access policies, and cloud identity administration using Microsoft Entra ID.

---

## Table of Contents

1. [Lab Overview](#lab-overview)

2. [Environment](#environment)

3. [Architecture](#architecture)

4. [Part 1 — Terraform User Provisioning](#part-1--terraform-user-provisioning)

5. [Part 2 — Microsoft Entra ID User Management](#part-2--microsoft-entra-id-user-management)

6. [Part 3 — Role-Based Access Control (RBAC)](#part-3--role-based-access-control-rbac)

7. [Part 4 — Conditional Access & IAM Security](#part-4--conditional-access--iam-security)

8. [Part 5 — Identity Lifecycle Management (JML)](#part-5--identity-lifecycle-management-jml)

9. [Key Lessons Learned](#key-lessons-learned)

10. [Tools Used](#tools-used)

11. [What I'd Improve in Production](#what-id-improve-in-production)

---

## Lab Overview

The goal of this lab was to simulate enterprise cloud identity management workflows using Microsoft Entra ID and Terraform automation.

The environment included:

* **Microsoft Entra ID cloud tenant**

* **Terraform-based user automation**

* **25 generated enterprise users**

* **RBAC role assignments**

* **Conditional Access configuration**

* **Identity lifecycle management (JML) concepts**

The project provided hands-on experience with:

* Identity and Access Management (IAM)

* Infrastructure as Code (IaC)

* Microsoft Entra ID administration

* Role-Based Access Control (RBAC)

* Conditional Access policies

* Least privilege access design

* Enterprise user provisioning workflows

* Cloud identity automation

---

## Environment

| Component            | Detail                    |
| -------------------- | ------------------------- |
| Cloud Platform       | Microsoft Azure           |
| Identity Platform    | Microsoft Entra ID        |
| Automation Tool      | Terraform                 |
| IaC Repository       | PurpleCloud               |
| Scripting            | PowerShell                |
| Package Manager      | Chocolatey                |
| Programming Language | Python                    |
| Authentication       | Microsoft Entra ID        |
| IAM Model            | RBAC                      |
| Security Controls    | Conditional Access        |
| Provisioned Users    | 25 automated users        |
| Identity Lifecycle   | Joiner-Mover-Leaver (JML) |

---

## Architecture

```

                    ┌──────────────────────┐
                    │    Terraform         │
                    │    PurpleCloud       │
                    └──────────┬───────────┘
                               │
                               │ Automated Provisioning
                               ▼

                    ┌──────────────────────┐
                    │ Microsoft Entra ID   │
                    │ Cloud Identity       │
                    │ Directory Services   │
                    └──────────┬───────────┘
                               │
         ┌─────────────────────┼─────────────────────┐
         │                     │                     │
         ▼                     ▼                     ▼

┌────────────────┐   ┌────────────────┐   ┌────────────────┐
│ IT_Support     │   │ Finance_Team   │   │ CustomerService│
│ RBAC Group     │   │ RBAC Group     │   │ RBAC Group     │
└────────────────┘   └────────────────┘   └────────────────┘

```

---

## Part 1 — Terraform User Provisioning

Terraform was used to automate the creation of enterprise users within Microsoft Entra ID using the PurpleCloud project.

### Terraform Automation

The automation workflow created:

* 25 enterprise users

* Cloud identities

* Organizational role assignments

* IAM test accounts

The project used:

[PurpleCloud GitHub Repository](https://github.com/iknowjason/PurpleCloud?utm_source=chatgpt.com)

### Environment Preparation

Before Terraform deployment, the local automation environment was configured using PowerShell.

The setup process included:

* Installing Python through PowerShell

* Using Python to assist with Terraform installation

* Installing Chocolatey package manager

* Configuring Terraform dependencies and environment variables

This provided hands-on experience with automation tooling, package management, and Infrastructure as Code preparation workflows commonly used in cloud engineering environments.

### PowerShell & Terraform Execution

The Terraform provisioning process successfully completed user creation and deployed the cloud identity environment automatically.

> **<img width="969" height="505" alt="Screenshot 2025-12-12 193421" src="https://github.com/user-attachments/assets/84665e69-c973-4d09-84cd-5a3c2f94780c" />**
> — PowerShell terminal showing successful Terraform and PurpleCloud deployment completion for Entra ID users

### Benefits of Automation

Using Terraform allowed:

* Repeatable deployments

* Faster provisioning

* Consistent identity configuration

* Infrastructure as Code management

* Reduced manual administrative work

---

## Part 2 — Microsoft Entra ID User Management

After Terraform deployment, the users appeared successfully inside Microsoft Entra ID.

### Entra ID User Provisioning

The environment contained:

* 25 generated users

* 1 administrative account

* Cloud identity objects

* Managed organizational accounts

The user list displayed:

* Display names

* User types

* Identity assignments

* Authentication identities

### Enterprise Identity Simulation

The generated users simulated enterprise workforce accounts used for:

* IAM testing

* RBAC validation

* Access policy configuration

* Identity lifecycle management exercises

> **<img width="1030" height="489" alt="Screenshot 2025-12-12 192454" src="https://github.com/user-attachments/assets/dbfa0244-1a77-4a32-8c6d-f71848c4a84a" />**
> — Microsoft Entra ID showing 26 cloud identities including automated Terraform-generated enterprise users

---

## Part 3 — Role-Based Access Control (RBAC)

RBAC groups were created to simulate enterprise department-based access control.

### RBAC Roles Created

The following organizational groups were configured:

* `IT_Support`

* `Finance_Team`

* `Customer_Service`

### Least Privilege Design

Access permissions were assigned based on organizational role responsibilities to follow least-privilege security principles.

Examples included:

* IT Support receiving elevated administrative permissions

* Finance users receiving restricted financial access

* Customer Service users receiving limited operational access

### RBAC Benefits

RBAC simplified:

* Permission management

* User administration

* Group-based authorization

* Scalable identity governance

> **<img width="1088" height="491" alt="Screenshot 2025-12-12 193154" src="https://github.com/user-attachments/assets/f31fc4cb-f859-4453-abd2-8b4aa78d1ff8" />**
> — Microsoft Entra ID showing RBAC groups including IT_Support, Finance_Team, and Customer_Service

---

## Part 4 — Conditional Access & IAM Security

Conditional Access concepts were explored to strengthen cloud identity security.

### Security Concepts Practiced

The lab focused on:

* Identity protection

* Access governance

* Authentication security

* Policy-based access control

### Conditional Access Learning Areas

Key IAM security concepts included:

* MFA enforcement strategies

* Risk-based authentication

* Location-aware access controls

* User and group targeting

* Access restriction policies

### Identity Security Benefits

Conditional Access improves security by:

* Restricting unauthorized access

* Enforcing authentication requirements

* Protecting privileged accounts

* Reducing identity attack surface

---

## Part 5 — Identity Lifecycle Management (JML)

The lab also introduced Joiner-Mover-Leaver (JML) identity lifecycle concepts commonly used in enterprise IAM environments.

### Joiners

New users were provisioned automatically using Terraform automation workflows.

### Movers

RBAC assignments demonstrated how users can transition between organizational roles while inheriting updated permissions.

### Leavers

The environment simulated identity deprovisioning concepts including:

* Access revocation

* Account disabling

* Group membership removal

* Least privilege enforcement

### IAM Workflow Benefits

JML processes improve:

* Security consistency

* User onboarding efficiency

* Access governance

* Compliance alignment

---

## Key Lessons Learned

### 1. Infrastructure as Code improves IAM scalability

Terraform automation dramatically reduces manual identity administration and increases deployment consistency.

### 2. RBAC simplifies enterprise access management

Group-based permissions are easier to manage than assigning permissions individually to users.

### 3. Least privilege is critical in IAM environments

Users should only receive the minimum permissions required for their role.

### 4. Conditional Access strengthens identity security

Policy-based authentication controls reduce unauthorized access risks and improve cloud security posture.

### 5. Cloud identity management requires automation

Managing enterprise identity environments manually becomes inefficient at scale.

### 6. JML workflows are foundational to IAM operations

Joiner, Mover, and Leaver processes are essential for maintaining secure identity governance.

### 7. Environment preparation matters before automation begins

Installing and configuring dependencies such as Python, Chocolatey, and Terraform is critical for successful Infrastructure as Code deployments.

---

## Tools Used

| Tool               | Purpose                                        |
| ------------------ | ---------------------------------------------- |
| Microsoft Entra ID | Cloud identity platform                        |
| Microsoft Azure    | Cloud environment                              |
| Terraform          | Infrastructure as Code automation              |
| PurpleCloud        | Automated Entra ID user generation             |
| PowerShell         | Automation and scripting                       |
| Python             | Dependency installation and automation support |
| Chocolatey         | Windows package management                     |
| RBAC               | Role-based authorization                       |
| Conditional Access | Identity security policies                     |

---

## What I'd Improve in Production

### Automated Lifecycle Workflows

A production environment would integrate:

* HR systems

* Automated onboarding

* Access approval workflows

* Automated deprovisioning

### Multi-Factor Authentication

I would enforce:

* MFA for privileged accounts

* Risk-based authentication

* Passwordless authentication options

### SIEM Integration

Identity logs should be forwarded into a SIEM platform for:

* Authentication monitoring

* Suspicious login detection

* Identity analytics

* Threat hunting

### Privileged Identity Management (PIM)

Administrative roles should use:

* Just-in-Time (JIT) access

* Temporary privilege elevation

* Approval-based access workflows

* Administrative auditing

### Automated Compliance Reporting

Additional automation could include:

* Access review reporting

* RBAC audit validation

* Conditional Access compliance checks

* User lifecycle audit trails

---

*Microsoft Entra ID Identity & Access Lab — Built as a hands-on cloud IAM and identity governance project focused on enterprise identity automation, RBAC, Conditional Access, and Infrastructure as Code workflows.*

**David Saulsberry**

[LinkedIn](https://www.linkedin.com/in/david-saulsberry/?utm_source=chatgpt.com) · [GitHub](https://github.com/DavidLSaulsberry?utm_source=chatgpt.com)
