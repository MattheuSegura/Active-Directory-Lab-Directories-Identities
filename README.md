# Active-Directory-Lab-Directories & Identities

A hands-on Active Directory identity lifecycle lab: building a branch OU structure, creating and signing in as a user, moving and renaming an account without changing its identity, disabling and re-enabling access, and managing a computer account. It builds on the domain from my [first Active Directory lab](https://github.com/MattheuSegura/active-directory-lab-vmware).

---

## 1. Summary

I extended my existing `lab.local` domain with a new **Ironwood** branch and worked through the everyday identity tasks a help desk or junior sysadmin handles: creating an organizational unit (OU) tree with deletion protection, creating a user and reading every identifier the directory stores for it, granting one user the right to sign in to one machine, moving and renaming the account while proving its SID and GUID never change, disabling and re-enabling access, moving a computer account while confirming the machine still trusts the domain, and finally troubleshooting a deliberately broken account from evidence.

Every change was checked from two sides: what the directory says (ADUC and PowerShell) and what the user actually experiences when signing in to `CLIENT01`.

## 2. Lab Environment

This lab reuses the environment from the first lab. Nothing on the network changed.

| Component | Details |
|---|---|
| **Host OS** | Windows 11 Pro |
| **Hypervisor** | VMware Workstation Pro |
| **DC01** | Windows Server 2025 Standard Evaluation, 8 GB RAM, 2 vCPU. Roles: AD DS, DNS, Global Catalog. Static IP: `192.168.161.128` / `255.255.255.0` |
| **CLIENT01** | Windows Server 2025 Standard Evaluation, 8 GB RAM, 2 vCPU. Already domain-joined, and used here as the member server and sign-in test machine. Static IP: `192.168.161.129` / `255.255.255.0`. DNS: `192.168.161.128` (DC01) |
| **Lab network** | Both VMs on a VMware NAT network |
| **Domain** | `lab.local` (NetBIOS: `LAB`) |
| **New in this lab** | A new branch OU, `_Branches > Ironwood`, containing every object created below |

## 3. Build Walkthrough

### 3.1 Build the Ironwood OU tree
Created a new `Ironwood` branch next to the existing `Houston` branch under `_Branches`, then built the child OUs inside it with accidental-deletion protection left on for every one. Each child was created with **New > Organizational Unit**, not **New > Computer**.

```
lab.local
└── _Branches
    ├── Houston            (from the first lab)
    └── Ironwood
        ├── People
        │   ├── Operations
        │   ├── Finance
        │   └── Member Servers
        ├── Computers
        └── Disabled Accounts
```

Verified the result and the protection setting with a read-only query:

```powershell
Get-ADOrganizationalUnit -Filter * -SearchBase "OU=Ironwood,OU=_Branches,DC=lab,DC=local" -Properties ProtectedFromAccidentalDeletion | Select-Object Name, DistinguishedName, ProtectedFromAccidentalDeletion
```

All seven OUs report `ProtectedFromAccidentalDeletion = True`. A distinguished name reads like a file path backwards: the object first, then each OU it sits in, ending at the domain. For example, `OU=Operations,OU=People,OU=Ironwood,OU=_Branches,DC=lab,DC=local`.

An OU is a folder that does two jobs: it marks out who can administer the accounts inside it, and it decides which Group Policy settings reach them. It is not a security group, so moving an account into an OU grants no access to anything. The built-in `Users` and `Computers` containers cannot have Group Policy linked directly, which is the main reason to build your own OUs. This lab also has two things named Computers: the built-in container directly under the domain, and the OU I created inside Ironwood.

> **Design note:** in my build, `Member Servers` sits under `People` instead of under `Computers`. It works because no Group Policy is linked yet, but before linking any policy I would move it under `Computers` so server and user settings can be scoped separately.

![OU tree and protection check](screenshots/01_ou_structure.png)

### 3.2 Create Maya's account
Created `Maya Chen` in `Ironwood > People > Operations` with logon name `maya.chen` and the default `@lab.local` suffix, then set Department to Operations, Company to Ironwood Manufacturing, and Job Title to Operations Coordinator. The account is enabled and is an ordinary user, with no admin group membership.

For this lab only, I cleared *User must change password at next logon*. Remote Desktop checks the password before it draws a desktop, so an account forced to change its password at first sign-in can get stuck with nowhere to type the new one. A real environment should use its approved temporary-password process instead.

Read back everything the directory stores about the account:

```powershell
Get-ADUser maya.chen -Properties DisplayName, Department, UserPrincipalName, Enabled | Select-Object Name, DisplayName, SamAccountName, UserPrincipalName, Department, Enabled, DistinguishedName, SID, ObjectGUID
```

| Identifier | Value | Purpose |
|---|---|---|
| Display name | Maya Chen | What people see |
| UPN | `maya.chen@lab.local` | Modern sign-in name |
| sAMAccountName | `maya.chen` (typed as `LAB\maya.chen`) | Older-style sign-in name |
| SID | `S-1-5-21-3121796931-3325389635-411827152-1113` | The ID Windows actually uses for permissions |
| ObjectGUID | `d760cd61-053f-4cd8-bd98-0e065b4b5922` | Permanent object ID in the directory |

I saved the SID and GUID to compare against later. The sign-in names are not an email address or a mailbox.

![Maya's account in PowerShell](screenshots/02_maya_account.png)

### 3.3 Sign in as Maya and check what the computer sees
On `CLIENT01`, opened **Computer Management > Local Users and Groups > Groups > Remote Desktop Users** and added `maya.chen`, with the location set to `lab.local` so the search ran against the domain rather than the local machine. I did not touch the local Administrators group, and I did not grant the right on DC01, because regular staff have no business signing in to a domain controller. The group also lists the three accounts from the first lab.

![Remote Desktop Users group](screenshots/03_rdp_users_group.png)

Signed the administrator out properly, then signed in to `CLIENT01` as `LAB\maya.chen` and checked who the computer thinks is signed in:

```
hostname
whoami
whoami /user
whoami /groups
```

The output shows `CLIENT01` and `lab\maya.chen`. The SID from `whoami /user` ends in `-1113`, the same SID I saved in the previous step. That match is the real proof, since two accounts can show the same name on screen. `whoami /groups` lists `BUILTIN\Remote Desktop Users`, the group that gave her access.

![Maya's session on CLIENT01](screenshots/04_maya_whoami.png)

Two separate checks happen at sign-in. **Authentication** confirms Maya is who she claims to be. **Authorization** confirms she is allowed on this machine. A correct password can pass the first and still be refused by the second. Windows also builds the access token at sign-in and keeps it, so group changes only take effect after the user signs out and back in.

### 3.4 Move and rename Maya without recreating her
Maya moved to Finance and took a new surname. Instead of deleting and recreating the account, I moved the existing one: **Move > Ironwood > People > Finance**.

![Moving Maya to Finance](screenshots/05_move_to_finance.png)

Then changed the display fields (last name and display name to `Chen-Rivera`), set Department to Finance and Job Title to Finance Coordinator, and renamed the object to `Maya Chen-Rivera`. I left both sign-in names as `maya.chen`. Changing what someone is called on screen is cosmetic, but changing what they type to sign in can break applications, saved credentials, certificates and scripts that hold the old name.

![Finance properties](screenshots/06_finance_properties.png)

Re-ran the same query as before. The name, location and department changed. The SID and GUID are character-for-character identical to the ones from section 3.2, so this is the same account, and every permission pointing at that SID still applies.

![Same SID and GUID after the move](screenshots/07_same_sid_guid.png)

Signing in as `maya.chen` again and running `whoami /user` returns the same SID.

![whoami after the rename](screenshots/08_whoami_after_rename.png)

Moving an account can change which Group Policy reaches it and who can administer it, but it does not touch her security groups. In a real transfer, access is reviewed separately so the person does not keep old permissions for months.

### 3.5 Disable the account, verify it, and restore it
Signed Maya out of `CLIENT01` with **Sign out** (disconnecting leaves the session running), then on DC01 disabled the account and moved it into `Ironwood > Disabled Accounts`. Moving an account does not disable it, so these are two separate actions.

![Moving to Disabled Accounts](screenshots/09_move_disabled_accounts.png)

Confirmed the state in the directory before testing a sign-in:

```powershell
Get-ADUser maya.chen -Properties Enabled, LockedOut | Select-Object SamAccountName, Enabled, LockedOut, DistinguishedName
```

`Enabled` is `False`, `LockedOut` is `False`, and the account sits under `OU=Disabled Accounts`. A fresh sign-in attempt as Maya was refused.

![Disabled account check](screenshots/10_disabled_check.png)

A refused new sign-in proves one thing. It does not cut off everything: someone already signed in can keep working until their ticket expires, an offline laptop can use a cached password, and open sessions and files are separate problems. Real offboarding is a checklist, and this is one line of it.

To restore access, I moved the account back to `Ironwood > People > Finance`, enabled it, and reset the password.

![Moving back to Finance](screenshots/11_move_back_finance.png)

In the reset dialog the lockout status read **Unlocked**, so I left *Unlock the user's account* unticked, and I left *User must change password at next logon* clear for the same Remote Desktop reason as before. Locked out, disabled and expired password are three different states with three different fixes, and a password reset does not re-enable a disabled account.

![Reset password dialog](screenshots/12_reset_password.png)

Signed in to `CLIENT01` as Maya with the new password and ran `whoami /user`. The SID is still the same one, which confirms the account was restored and not replaced.

![whoami after re-enabling](screenshots/13_whoami_after_reenable.png)

I disabled the account instead of deleting it on purpose. Deleting `maya.chen` and recreating it gives the same name on screen with a brand-new SID, so every permission tied to the old SID silently stops working.

### 3.6 Computer accounts
A domain-joined machine has its own account in the directory. I moved `CLIENT01`'s computer account into `Member Servers` and checked it from both sides.

```powershell
Get-ADComputer CLIENT01 -Properties DNSHostName, Enabled | Select-Object Name, SamAccountName, DNSHostName, Enabled, DistinguishedName, SID, ObjectGUID
```

The account is `CLIENT01$` (the trailing `$` marks a machine account), enabled, with its distinguished name now under `OU=Member Servers`. DC01 stays in the `Domain Controllers` OU.

![Computer account in Member Servers](screenshots/14_computer_account.png)

On `CLIENT01`, confirmed the machine still trusts the domain:

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Name, Domain, PartOfDomain
Test-ComputerSecureChannel -Verbose
```

The domain is `lab.local`, `PartOfDomain` is `True`, and the secure channel test returns `True`, reporting that the channel between the computer and `lab.local` is in good condition. Moving a computer account to another OU never disturbs that trust.

![Secure channel check](screenshots/15_secure_channel.png)

I did not use **Reset Account** on the computer object. A computer and the domain share a secret that they rotate between themselves. Resetting or deleting and recreating the account throws that secret away, and the machine can lose its connection to the domain until someone repairs or rejoins it.

### 3.7 Break it on purpose, then troubleshoot it
To practice working from evidence, I caused the kind of ticket a manager would raise ("Maya can't get in since her department change") with two faults at once. After confirming Maya was enabled, in Finance and able to sign in, I signed her out, moved her account out of Finance into `Ironwood > People > Operations`, and disabled it. A fresh sign-in failed, and Finance no longer listed her. I did not reset her password, because nothing yet pointed at the password.

Investigated before changing anything:

```powershell
Get-ADUser maya.chen -Properties Enabled, LockedOut, Department | Select-Object SamAccountName, Enabled, LockedOut, Department, DistinguishedName, SID
```

| Question | Field that answered it |
|---|---|
| Why did the sign-in fail? | `Enabled = False` (not locked out, so not an unlock problem) |
| Why is she missing from Finance? | The distinguished name is under `OU=Operations` |
| Was the account replaced? | The SID still ends in `-1113`, so it is the same account |

One trap worth noting: `Department` still reads **Finance** even though the account sits in the Operations OU. Department is a label someone typed and it does not move with the account, so the distinguished name is the source of truth for where an account lives.

![Diagnosing both faults](screenshots/16_fault_diagnosis.png)

Fixed only what the evidence pointed at: enabled the existing account and moved it back to Finance, with no new account, no admin rights and no password reset. Re-running the query shows `Enabled = True` and a Finance address with the same SID.

![Account repaired](screenshots/17_fault_fixed.png)

The directory looking right is not the same as the employee getting in, so I also signed in to `CLIENT01` as Maya with her existing password and ran `whoami /user`. It returns `lab\maya.chen` with the same SID.

![Sign-in confirmed after the fix](screenshots/18_whoami_after_fix.png)

Each symptom had its own cause: the wrong folder explained the empty Finance search, and the disabled account explained the refused sign-in. In a domain with real policies, moving an account between OUs can also change what it can reach, so a move is not always this harmless.

## 4. Key Takeaways

- An OU organizes administration and Group Policy scope. It is not a security group, so moving an account never grants or removes access.
- Every account carries several identifiers: display name, UPN, sAMAccountName, SID and GUID. Permissions follow the SID, not the name.
- Authentication (who you are) and authorization (what you are allowed to do) are separate checks, and a sign-in can fail at either one.
- Move and rename existing accounts instead of recreating them, and change display names freely but sign-in names only with a plan.
- Disable first and delete much later, because deletion destroys the SID.
- Resetting a password, unlocking an account and enabling an account are three different fixes for three different problems.
- Computer accounts are safe to move but not to reset or recreate.
- Trust the distinguished name over descriptive fields like Department, and fix only what the evidence points to.

## 5. Troubleshooting Approach

When a user cannot sign in, I work from evidence instead of guessing:
1. Find the account with `Get-ADUser` and read `Enabled`, `LockedOut` and the distinguished name before changing anything.
2. Compare the SID against a known-good value to confirm nobody replaced the account.
3. Check group membership and remember the token only refreshes at the next sign-in.
4. Confirm a fresh sign-in as the actual user, not only the administrator's view of the directory.
5. Reset the password only when the evidence points at the password. Never fix a sign-in problem by making someone a domain admin.

## 6. Skills Demonstrated

- Active Directory OU design, with deletion protection and distinguished-name reading
- User lifecycle administration: create, move, rename, disable, re-enable and restore access
- Identity concepts: UPN, sAMAccountName, SID, GUID, and how access tokens work
- Authentication versus authorization, and local group delegation of sign-in rights
- Computer account management and secure-channel verification
- PowerShell queries with `Get-ADUser`, `Get-ADComputer` and `Get-ADOrganizationalUnit`
- Verifying changes from both the directory and the end-user session
- Isolating and repairing two simultaneous faults (wrong OU and disabled account) from evidence

## 7. Next Steps

- Create security groups and apply file-share permissions
- Link Group Policy objects to the Ironwood OUs
- Join the lab to Microsoft Entra ID with Microsoft Entra Connect to practice hybrid identity in Azure
