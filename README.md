# Active Directory Help Desk and Administration Lab

## Overview
This project documents a hands-on Active Directory lab built in VMware using Windows Server 2022 and Windows 10. The lab was designed to simulate a small enterprise environment and to practice both day-to-day Help Desk tasks and more advanced Active Directory administration concepts.

The goal was not only to build a domain, but also to demonstrate practical understanding of:
- Organizational Unit design
- User and group administration
- File share permissions
- Group Policy management
- Delegation of control
- Security filtering
- Account troubleshooting and recovery workflows

## Lab Environment
- **Hypervisor:** VMware Workstation
- **Domain Controller:** Windows Server 2022
- **Client Machine:** Windows 10 Enterprise Evaluation
- **Domain Name:** `supportlab.domain`


## Active Directory Design

### Organizational Units
The domain was organized into the following OUs:
- HR
- Finance
- IT
- Security Groups
- Workstations

### Example Domain Users
- `ahmad.hr`
- `lina.hr`
- `sara.finance`
- `omar.finance`
- `helpdesk1`

### Example Security Groups
- `HR_Users`
- `Finance_Users`
- `IT_Support`
- `HR_Share_RW`
- `Finance_Share_RW`
- `Public_Share_RW`
- `Restricted_CMD_Users`

## Lab Tasks Completed

### 1. Domain Deployment
- Installed Windows Server 2022
- Promoted the server to a Domain Controller
- Created the domain `supportlab.domain`

### 2. OU and User Administration
- Created department-based Organizational Units
- Added users to HR, Finance, and IT
- Organized users in a clean AD structure for easier administration

### 3. File Share Configuration
Created and configured shared folders for:
- HR
- Finance
- Public

Configured both:
- **Share Permissions**
- **NTFS Permissions**

This allowed testing of department-based file access control.

### 4. Access Control Testing
Verified that:
- HR users could successfully access the HR share
- HR users were denied access to Finance resources
- File access behavior matched the assigned group permissions

### 5. Group Policy Administration

#### HR - Disable Control Panel
Created a GPO to block access to Control Panel and PC Settings for HR users only.

Verified that:
- `ahmad.hr` was restricted
- `sara.finance` was not affected

#### HR - Desktop Wallpaper
Configured a department-specific wallpaper for HR users using a UNC path to a shared file on the server.

Verified that:
- HR users received the wallpaper
- Finance users were not affected

#### Drive Mapping
Mapped network drives using GPO:
- `H:` mapped to `\\DC01\HR`
- `F:` mapped to `\\DC01\Finance`

Verified that the mapped drives appeared correctly after user logon.

### 6. Help Desk Scenarios

#### Account Lockout Policy
Configured account lockout settings and tested account lockout after repeated failed logon attempts.

#### Account Unlock
Unlocked a locked account from Active Directory Users and Computers.

#### Password Reset
Reset user passwords and tested password change behavior.

#### Disable / Enable Account
Disabled and re-enabled a user account to simulate a common support scenario.

### 7. Delegation of Control
Created a restricted Help Desk administration scenario using the account:

- `helpdesk1`

Delegated control on the **HR OU only**, allowing `helpdesk1` to:
- Reset passwords for HR users
- Read user information

Verified that:
- `helpdesk1` could reset the password of an HR user
- `helpdesk1` could **not** reset the password of a Finance user

This demonstrated OU-based delegated administration and least-privilege access.

### 8. GPO Security Filtering
Created a security group:

- `Restricted_CMD_Users`

Added only:
- `ahmad.hr`

Created a GPO to block access to **Command Prompt (CMD)** and applied it through **Security Filtering**.

Verified that:
- `ahmad.hr` was blocked from using CMD
- another HR user without membership in the filtered group was not affected

This demonstrated:
- GPO targeting
- Security Filtering
- group-based policy scope
- more advanced GPO control than simple OU linking

## Skills Demonstrated
- Active Directory Domain Services (AD DS)
- OU design and user organization
- User and group administration
- Share permissions vs NTFS permissions
- Group Policy Management
- Department-based access control
- Network drive mapping with GPO
- Account lockout troubleshooting
- Password reset and account recovery
- Delegation of Control
- Least privilege administration
- GPO Security Filtering
- Help Desk troubleshooting in a domain environment


## Screenshots
All screenshots for the configuration steps, policy settings, delegated control, filtering, and validation tests are stored in the `screenshots/` folder.

