# Linux Secure Access Control Lab

## 1. Project Overview

The Linux Secure Access Control Lab is a practical cybersecurity project developed using Ubuntu 24.04 LTS.

The project demonstrates how Linux user accounts, groups, ownership and file permissions can be used to protect organisational resources from unauthorised access.

A simulated organisation with three departments was created:
- Administration
- Development
- Audit

## 2. Project Objectives

- Create and manage Linux user accounts.
- Create departmental groups.
- Assign users to appropriate groups.
- Configure file and directory ownership.
- Implement Linux file permissions.
- Test authorised and unauthorised access.
- Perform a basic security audit.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu 24.04 LTS |
| Platform | Linux |
| Users | John, Mary, Peter |
| Groups | administrators, developers, auditors |
| Project Location | /srv/linux-access-control-lab |

## 4. User and Group Configuration

Three users were created and assigned to their respective departmental groups.

| User | Departmental Group |
|---|---|
| John | administrators |
| Mary | developers |
| Peter | auditors |

## 5. Directory Structure

```text
/srv/linux-access-control-lab/
├── administration/
│   └── admin.txt
├── development/
│   └── code.txt
└── audit/
    └── report.txt
## 6. Security Configuration

### Directory Permissions

| Directory | Owner | Group | Permission |
|---|---|---|---|
| administration | john | administrators | 770 |
| development | mary | developers | 770 |
| audit | peter | auditors | 750 |
| Main project directory | root | root | 711 |

### File Permissions

All departmental files were configured with permission `660`.

This provides:
- Owner: Read and write.
- Group: Read and write.
- Others: No permissions.

## 7. Access-Control Testing

| Test | Expected Result | Outcome |
|---|---|---|
| John accesses administration | Allowed | Passed |
| John accesses development | Denied | Passed |
| Mary accesses development | Allowed | Passed |
| Mary accesses administration | Denied | Passed |
| Peter accesses audit | Allowed | Passed |
| Peter accesses development | Denied | Passed |

The tests confirmed that users could access their authorised departmental resources while unauthorised access was denied.

## 8. Security Principles Demonstrated

**Principle of Least Privilege:** Users receive only the permissions necessary for their responsibilities.

**Group-Based Access Control:** Departmental groups are used to manage access.

**Defence in Depth:** Both directory-level and file-level permissions protect organisational resources.

**Security Auditing:** Ownership and permissions were inspected to verify the configuration.

## 9. Commands Used

| Command | Purpose |
|---|---|
| useradd | Create user accounts |
| groupadd | Create groups |
| usermod | Manage group membership |
| chown | Change ownership |
| chmod | Change permissions |
| id | Inspect user and group information |
| ls -ld | Inspect directory permissions |
| ls -lR | Recursively inspect files and directories |
| sudo -u | Execute commands as another user |

## 10. Lessons Learned

This project provided practical experience in Linux user administration, group-based access control, file permissions, directory ownership and security verification.

I also learned that Linux checks permissions throughout a directory path. A user must have appropriate traversal permissions on parent directories before accessing a target directory.

## 11. Conclusion

The project successfully demonstrated how Linux access-control mechanisms can protect departmental resources and restrict unauthorised access.

It strengthened my understanding of Linux system administration and foundational cybersecurity principles.

## 12. Evidence

The following screenshots provide practical evidence of the lab configuration and security tests.

| Screenshot | Description |
|---|---|
| [01-user-creation.png](evidence/01-user-creation.png) | Creation of Linux user accounts |
| [02-user-creation.png](evidence/02-user-creation.png) | Verification of user accounts |
| [03-group-management.png](evidence/03-group-management.png) | Departmental group configuration |
| [04-group-management.png](evidence/04-group-management.png) | User group membership verification |
| [05-directory-permissions.png](evidence/05-directory-permissions.png) | Directory ownership and permissions |
| [06-directory-permissions.png](evidence/06-directory-permissions.png) | Additional directory permission checks |
| [07-access-control-tests.png](evidence/07-access-control-tests.png) | Access-control testing |
| [08-access-control-tests.png](evidence/08-access-control-tests.png) | Additional access-control test results |
| [09-security-audit.png](evidence/09-security-audit.png) | Final security audit and permission verification |
