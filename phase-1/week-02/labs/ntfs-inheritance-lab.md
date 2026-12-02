# NTFS Permissions and Inheritance Lab

**Environment:** Windows VM (VirtualBox), PowerShell as Administrator
**Goal:** Understand local users and groups, NTFS permissions, and inheritance.

## Step 1: Create local users

```powershell
New-LocalUser -Name "ahmed" -NoPassword
New-LocalUser -Name "sara" -NoPassword
Get-LocalUser
```

**What it does:** Creates two local accounts. They are stored on this PC only.

**Result:**
![Create local users](../assets/create-tool-users.png)

## Step 2: Create a group and add a member

```powershell
New-LocalGroup -Name "HR-Team"
Add-LocalGroupMember -Group "HR-Team" -Member "ahmed"
Get-LocalGroupMember -Group "HR-Team"
```

**What it does:** Creates a local group and adds `ahmed`. `sara` is not a member.

**Result:**
![Create group and add member](../assets/create-group-add-member.png)

## Step 3: Create a folder and a file

```powershell
mkdir C:\lab\docs
"hello" | Out-File C:\lab\docs\file.txt
```

**What it does:** Creates a folder with a file inside it.

**Result:**
![Create folder and file](../assets/create-folder-file.png)

## Step 4: Grant Modify permission to the group

```powershell
icacls C:\lab\docs /grant "HR-Team:(OI)(CI)M"
icacls C:\lab\docs
```

**What it does:** Gives `HR-Team` the Modify permission on the folder.
- `M` = Modify
- `OI` = Object Inherit (files inside get it)
- `CI` = Container Inherit (subfolders get it)

**Result:**
![Grant Modify to group](../assets/grant-modify-to-group.png)

## Step 5: Check inheritance on the file

```powershell
icacls C:\lab\docs\file.txt
```

**What it does:** Shows the file permissions. `(I)` means the permission is inherited from the folder.

**Result:**
![Check inheritance on file](../assets/check-inheritance-file.png)

## Step 6: Disable inheritance

```powershell
icacls C:\lab\docs\file.txt /inheritance:d
icacls C:\lab\docs\file.txt
```

**What it does:** Cuts the link between the file and its folder. The `(I)` mark disappears.

**Result:**
![Disable inheritance](../assets/disable-inheritance.png)

## Step 7: Clean up

```powershell
Remove-Item C:\lab -Recurse -Force
Remove-LocalUser ahmed, sara
Remove-LocalGroup HR-Team
```

**Result:**
![Clean up](../assets/clean-up.png)

## Mistake and fix

- `New-LocalUser` failed with `Access is denied`. PowerShell was not running as Administrator.
  **Fix:** Right-click PowerShell, then choose **Run as administrator**.

## Key lessons

1. A local account is stored on the computer. A group gives it permissions.
2. A file inherits permissions from its folder when `(OI)` is set.
3. `(I)` on a file means the permission came from the parent folder.
4. Disabling inheritance makes the file independent of its folder.
