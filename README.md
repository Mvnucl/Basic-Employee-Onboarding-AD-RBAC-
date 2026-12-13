# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
Northstar Medical Group previously suffered from MSP mismanagement and a lack of organizational structure. Without clear department boundaries or standardized role-based access controls, employee access was inconsistent and difficult to audit. In a healthcare environment, this created clear HIPAA risks around improper access to sensitive records and unverified permission changes.

## Solution Overview
To fix these gaps, I built a new Active Directory domain (`NMG.com`) and promoted a Domain Controller on Windows Server. I designed a department-based Organizational Unit (OU) structure (`Finance`, `HR`, `IT`, and `Operations`) and mapped departmental security groups (`Finance-Users`, `HR-Users`, `IT-Users`, and `Operations-Users`) to enforce a clear RBAC model. I then provisioned 15 user accounts using consistent naming conventions (`first initial + last name` and `@NMG.com` UPNs) and validated role assignments through incident troubleshooting (`NMG-0047`).

## Video Walkthrough
[Video Walkthrough Link Placeholder — Add walkthrough URL after recording]

## Tools Used
* Windows Server
* Active Directory Domain Services (AD DS)
* VirtualBox
* UTM
* Group Policy
* RBAC
* GitHub

## Project Timeline
* Day 1: Domain creation and domain controller promotion
* Day 2: Organizational unit and security group design
* Day 3: User provisioning and RBAC implementation
* Day 4: Incident response and resolution (NMG-0047)
* Day 5: Documentation and case study packaging

## Key Accomplishments
* Built `NMG.com` domain from scratch and promoted the Domain Controller
* Designed a department-based OU structure (`Finance`, `HR`, `IT`, `Operations`)
* Implemented RBAC with security groups mapped to each department
* Provisioned 15 user accounts with consistent naming conventions and attribute standards
* Diagnosed and resolved a multi-cause access issue (`NMG-0047`: wrong OU and group assignment)
* Documented the full incident resolution with root cause analysis and verification steps

## Repository Structure
* `Documentation/`: Contains `Domain Config File`, `Security Group Doc`, `User List Documentation`, and `RBAC-Structure.md`
* `Incident-Reports/`: Contains `NMG-0047-Resolution.txt` documenting the Day 4 incident investigation and fix
* `Screenshots/`: Contains verification screenshots from Days 1 through 4 (AD setup, OUs, groups, users, expanded tree, and Jane Cooper's remediation)
* `README.md`: Project overview, architecture summary, timeline, accomplishments, and repository guide
