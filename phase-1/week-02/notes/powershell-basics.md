# PowerShell Basics

My practice notes from a Windows VM (VirtualBox). I ran each command myself and wrote down the mistakes I made.

## 1. Navigation and Files

| Command | What it does |
|---|---|
| `pwd` | Show the current folder |
| `cd C:\new` / `cd ..` | Go to a folder / go up one level |
| `ls -name` | List file names only |
| `ls -path C:\new -Recurse` | List files in all subfolders |
| `ni -name New1 -type Directory` | Create a folder |
| `ni -name file1 -type file` | Create a file |
| `ac file1 "udp"` | Add text to a file (Add-Content) |
| `cat file1.txt` | Read a file |
| `rni .\file1 -newname .\file2` | Rename a file |
| `cls` | Clear the screen |

**Mistakes and fixes**
- `cat file1` failed: the real name is `file1.txt`. Use the full file name.
- `cat ./file1.txt` failed from `C:\`: the file was in `C:\new`. Use the full path: `cat C:\new\file1.txt`.
- `-type achieve` is wrong. The correct value is `file`.
- `-recuse` and `.\-recuse` are wrong. The correct parameter is `-Recurse`, with a space before it.

## 2. Help, Aliases and Modules

| Command | What it does |
|---|---|
| `get-help set-alias` | Show help for a cmdlet |
| `gal` (Get-Alias) | Show aliases |
| `sal -name gh -value get-help` | Create a new alias |
| `get-module -ListAvailable` | Show installed modules |
| `import-module` | Load a module |
| `find-module carbon` | Search for a module online |
| `Get-ExecutionPolicy -List` | Show script execution policy |

**Mistakes and fixes**
- `get-help -get-help`: the dash made PowerShell read it as a parameter. Write `get-help get-help`.
- `gal -name gh -value get-help` failed: `Get-Alias` only shows aliases. Use `Set-Alias` (`sal`) to create one.

## 3. Objects, Pipeline and Filtering

| Command | What it does |
|---|---|
| `get-process \| select -property name, Id` | Show only chosen properties |
| `get-process \| where { $_.cpu -gt 10 }` | Filter by one condition |
| `... where { $_.cpu -gt 10 -and $_.id -gt 1000 }` | Both conditions must be true |
| `... where { $_.cpu -gt 10 -or $_.id -gt 1000 }` | One condition is enough |
| `glu \| group -property enabled` | Group objects by a property |
| `glu \| sort -property name` | Sort by a property |
| `sls -pattern "tcp" -path C:\new\file1.txt` | Search text inside a file |

**Mistakes and fixes**
- `select -property` alone failed: it needs a property name (`select -property name`).
- `select -property name` alone showed nothing: `select` needs objects from the pipeline. Write `get-process | select -property name`.
- `select -module name` failed: `Select-Object` has no `-module` parameter. Use `-property`.
- `where { $_.cpu -gt }` failed: the condition had no value. Write `-gt 10`.

## 4. Users, Groups and Privileges

| Command | What it does |
|---|---|
| `whoami` | Show the current user |
| `whoami /priv` | Show my privileges |
| `get-localuser` (`glu`) | List local users |
| `get-localgroup` | List local groups |
| `get-localgroup \| select *` | Show all properties |
| `get-service` / `get-process` | List services / processes |

**Mistakes and fixes**
- `whoami/priv` and `whoami-priv` failed. Write `whoami /priv` with a space.
- `get-localgroup` shows only Name and Description by default. Use `select *` to see all properties.

## Key Lessons
1. Read the error message. It tells you the exact problem.
2. Use `Get-Help` and `Get-Member` to learn about any cmdlet.
3. Everything in PowerShell is an object with properties.
4. Check spelling, spaces and dashes first.
