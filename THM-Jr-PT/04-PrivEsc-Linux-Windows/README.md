# Privilege escalation: from a shell to the machine

You got a shell. It belongs to a normal user, and the room is not over. Privilege escalation is the part where you find the one thing this user can do that a normal user should not be able to do.

It is not a trick and it is not a list of exploits. It is enumeration again, with a specific question: what here is misconfigured?

## The mental model

Every privilege escalation is one of three things.

1. **A permission someone granted too widely.** A sudo rule, a writable service file, an ACL.
2. **A service running with more privilege than its job needs.** A root cron job calling a script in a writable directory.
3. **A missing patch or a weak default.** A kernel bug, an old service, a password on disk.

Look for those three, in that order. Configuration flaws are more common than kernel exploits in rooms, and they are far easier to write up.

## Linux

### Step 1: know who you are

```
id
sudo -l
uname -a
cat /etc/os-release
hostname
```

`id` shows your groups. `sudo -l` is the single most valuable command in Linux escalation, because it lists exactly what you may run as another user.

### Step 2: enumerate the obvious

```
ss -tulpn
ps aux
crontab -l
ls -la /etc/cron*
find / -perm -4000 -type f 2>/dev/null
getcap -r / 2>/dev/null
cat /etc/passwd
```

Each line answers a question. What is listening that should not be? What runs as root on a schedule? Which binaries have the SUID bit, and which of those appear on GTFOBins? Does any binary carry a capability it does not need?

### Step 3: automate the sweep

```
./linpeas.sh
./LinEnum.sh
```

LinPEAS prints a lot and colours what it thinks matters. Read the sections rather than the whole output, then go back and confirm each hit manually. A tool's guess is a lead, not a finding.

### Step 4: the common paths

- **sudo**: a permitted command that can run another command, read a file or spawn a shell. Check GTFOBins for the exact syntax.
- **SUID**: a binary that runs as its owner. GTFOBins again.
- **cron**: a script running as root that you can edit, or a `PATH` that resolves to a directory you own.
- **writable service files**: a unit file or startup script owned by your user.
- **capabilities**: `cap_setuid` or `cap_dac_read_search` on something unexpected.
- **credentials on disk**: config files, `.bash_history`, `.env`, private keys with loose permissions.
- **kernel**: last resort. Note the version, but only use an exploit when the room is about that exploit.

### Writing it up

Name the misconfiguration, show the check that proved it, then the escalation. "The backup script in `/opt` was writable by the `developer` group and ran from root's crontab" is a finding. A screenshot of `root@box` is not.

## Windows

### Step 1: know who you are

```
whoami /all
systeminfo
hostname
ipconfig /all
```

`whoami /all` gives you groups and, more importantly, privileges. `systeminfo` gives the build number, which tells you the patch level.

### Step 2: enumerate the obvious

```
net user
net localgroup administrators
wmic service get name,displayname,pathname,startmode
reg query HKLM\Software\Policies\Microsoft\Windows\Installer
cmdkey /list
```

You are looking for services with a space in an unquoted path, service binaries in writable directories, scheduled tasks running as SYSTEM, and stored credentials.

### Step 3: automate the sweep

```
winPEASx64.exe
PowerUp.ps1
```

Both produce a lot of text. The same rule applies: read the interesting sections, then confirm by hand.

### Step 4: the common paths

- **Token privileges**: `SeImpersonatePrivilege` is the famous one. It appears on service accounts and it is enough to impersonate SYSTEM.
- **Unquoted service paths**: a path with spaces and no quotes lets Windows try each fragment in order, and you may be able to place a binary in one of them.
- **Weak service permissions**: a service whose binary you can replace, or whose configuration you can change.
- **AlwaysInstallElevated**: both registry keys set to `1` means an MSI installs as SYSTEM.
- **Scheduled tasks**: a task running as SYSTEM from a directory you can write to.
- **Stored credentials**: `cmdkey /list`, unattended install files, registry values with base64 passwords.

## Mistakes people make

- Running an automated tool and pasting its output as the answer. The tool found the lead; you still have to explain the flaw.
- Chasing a kernel exploit on a box with a sudo misconfiguration sitting in plain sight.
- Escalating and then stopping. The writeup needs the reasoning, or it teaches nothing.
- Forgetting the escalation is a finding for the remediation section. Every one of these has a fix, and naming it is the difference between a writeup and a walkthrough.
- Not checking what the new user can do. Root's crontab may hold the next step, and sometimes the interesting data was never in `/root` at all.

## Where this shows up in the path

Privilege escalation is the second half of nearly every room in the path. The web module gets you the shell, this module turns it into the box. The same habits return in the Active Directory module, where the target is a domain rather than a single machine.

## Room notes

<!-- Room-specific: the check that found the path, and what the path was. -->
- [Add per room]
