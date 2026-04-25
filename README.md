# Active Directory Help Desk Lab

## Overview
This project documents a hands-on Active Directory home lab built with Windows Server 2022 and Windows 10 in VMware. The goal of the lab was to practice core IT Support and Help Desk tasks in a domain environment, including user management, shared folder permissions, Group Policy administration, drive mapping, and account troubleshooting scenarios.

## Lab Goals
- Build a basic Active Directory domain environment
- Organize users and departments using OUs
- Create and manage domain users and security groups
- Configure shared folders with share and NTFS permissions
- Apply Group Policy Objects (GPOs) to specific departments
- Test common Help Desk scenarios such as account lockout, unlock, password reset, and account enable/disable

## Lab Environment
- **Hypervisor:** VMware Workstation
- **Server:** Windows Server 2022
- **Client:** Windows 10 Enterprise Evaluation
- **Domain Name:** `supportlab.domain`

## Lab Structure
The Active Directory structure was organized to simulate a small company environment.

### Organizational Units (OUs)
- HR
- Finance
- IT
- Security Groups
- Workstations

### Example Users
- `ahmad.hr`
- `lina.hr`
- `sara.finance`
- `omar.finance`
- `helpdesk1`
- `it.admin`

### Example Security Groups
- `HR_Users`
- `Finance_Users`
- `IT_Support`
- `Local_Admins`
- `HR_Share_RW`
- `Finance_Share_RW`
- `Public_Share_RW`

## Tasks Completed

### 1. Active Directory Deployment
- Installed Windows Server 2022
- Promoted the server to a Domain Controller
- Created the domain `supportlab.domain`

### 2. User and OU Administration
- Created department-based OUs
- Added domain users to HR, Finance, and IT
- Organized resources in a structured AD hierarchy

### 3. Shared Folder Configuration
Created the following shared folders on the server:
- `HR`
- `Finance`
- `Public`

Configured:
- **Share permissions**
- **NTFS permissions**

This allowed department-based access control:
- HR users could access the HR share
- Finance users could access the Finance share
- Unauthorized access attempts were denied

### 4. Group Policy Administration
Created and tested multiple GPOs:

#### HR - Disable Control Panel
- Applied only to the HR OU
- Verified that HR users were blocked from opening Control Panel
- Verified that Finance users were still allowed

#### HR - Desktop Wallpaper
- Applied a department-specific wallpaper to HR users
- Used a UNC path to a shared wallpaper file
- Verified that the wallpaper changed only for HR users

#### Drive Mapping GPOs
- Mapped `H:` to `\\DC01\HR` for HR users
- Mapped `F:` to `\\DC01\Finance` for Finance users
- Verified the mapped drives appeared correctly after logon

### 5. Help Desk Scenarios
Simulated several common support scenarios:

#### Account Lockout
- Configured account lockout policy
- Locked a test account after failed logon attempts
- Verified lockout behavior on the client

#### Account Unlock
- Unlocked a locked account from Active Directory Users and Computers
- Confirmed successful logon after unlock

## Skills Demonstrated
- Active Directory Domain Services (AD DS)
- User and group administration
- Organizational Unit design
- Share permissions and NTFS permissions
- Group Policy Management
- Department-based access control
- Mapped network drives with GPO
- Password and account lockout policies
- Help Desk troubleshooting in a domain environment

## Screenshots
Screenshots for the lab steps are available in the `screenshots/` folder.

They include evidence of:
- AD structure
- Department OUs and users
- Shared folder permissions
- Successful and denied access attempts
- GPO configuration
- Wallpaper policy
- Drive mapping
- Account lockout and unlock workflow

