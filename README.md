# Network File Shares and Access Permissions in Active Directory

![Azure and Active Directory lab](https://i.imgur.com/pU5A58S.png)

## Project overview

This lab extends the [Azure Active Directory deployment project](https://github.com/dajat/configure-ad). It documents Windows file sharing, access control for domain users, and an Active Directory security group created for a department-specific share.

**Skills demonstrated:** Windows Server file sharing, domain identity management, access control, and permissions testing from a Windows client.

## Lab environment

| Component | Role |
| --- | --- |
| Microsoft Azure VM | Hosts Windows Server 2022 domain controller |
| Active Directory Domain Services | Provides domain users and groups |
| Client-1 | Windows client used to test access |
| File Explorer | Creates folders and configures sharing |

> **Historical demonstration:** The original lab created folders directly on the domain controller's `C:\` drive. For a real environment, use approved file servers and share locations, restrict administrative access, and apply both share-level and NTFS permissions.

## Lab steps

### 1. Create the test folders

![Windows folders created for permission testing](https://imgur.com/JroTrs4.png)

In File Explorer, the original lab created four folders:

- **Read Access**
- **Write Access**
- **No Access**
- **Accounting**

These folder names identify the intended access scenarios; the actual access a user receives depends on the configured permissions.

### 2. Configure sharing permissions

![Sharing permissions for test folders](https://imgur.com/LjoS2vH.png)

The recorded workflow used **Folder Properties → Sharing** and assigned the following groups and share access:

| Folder | Group in the original lab | Documented share permission |
| --- | --- | --- |
| Read Access | Domain Users | Read |
| Write Access | Domain Users | Read/Write |
| No Access | Domain Admins | Read/Write for administrators |
| Accounting | Not yet configured at this stage | Deferred to the Accountants group exercise |

The original notes describe selecting an access level for each user or group and saving the share configuration.

**Important distinction:** Windows evaluates both share permissions and NTFS permissions; the effective access can be more restrictive than the share setting alone. The README does not include a complete NTFS permission matrix.

### 3. Test access from Client-1

![Testing shared folders from a domain-joined client](https://imgur.com/xPYVKJO.png)

The original lab signed in to **Client-1** as a standard domain user and tried accessing the available shares and adding files.

To strengthen a repeat test, document which shares can be opened and whether each user can read, create, modify, or delete a test file. The original screenshots do not provide a complete outcome table for every attempted operation.

### 4. Create an Accountants security group

![Creating an Accountants group in Active Directory](https://imgur.com/FDCLZj4.png)

The original walkthrough created a domain security group named **Accountants**, added a test user as a member, and granted that group access to the **Accounting** folder through its sharing settings.

It then signed in as the designated test user to confirm that the accounting folder could be accessed.

## Verification summary

| Access scenario | Purpose | What the original README documents |
| --- | --- | --- |
| Read Access | Test read-only sharing | Share configured for Domain Users |
| Write Access | Test read/write sharing | Share configured for Domain Users |
| No Access | Limit standard-user access | Share configured for Domain Admins |
| Accounting | Group-based departmental access | Accountants group created; member signed in and accessed folder |

The original walkthrough establishes the configuration and selected access checks. It does **not** include a full user-by-user permissions audit or evidence of independent NTFS ACL verification.

## Troubleshooting and lessons

- Check **identity and group membership** before diagnosing an access error.
- Examine both **share permissions** and **NTFS permissions** when determining effective access.
- Use narrowly scoped security groups rather than broad access grants in production.
- Validate expected **allowed and denied** operations using separate standard-user accounts.

**Cleanup:** Remove the test folders, temporary accounts, and unused lab infrastructure according to the lab's cleanup process.
