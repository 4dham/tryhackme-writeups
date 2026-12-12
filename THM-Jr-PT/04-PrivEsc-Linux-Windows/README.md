# Privilege escalation, Linux and Windows

**When you reach for this:** you have a shell as a normal user and the room is not over.

## Order of operations

1. Who am I, and what can I run as someone else?
2. What runs as root or SYSTEM on a schedule or at boot?
3. What is writable that should not be?
4. Only then, automated sweeps.
5. Only last, kernel or patch exploits.

## Linux

```
id
sudo -l
```
`id` for groups. `sudo -l` is the highest value command on Linux: it lists exactly what you may run as another user.

```
find / -perm -4000 -type f 2>/dev/null
getcap -r / 2>/dev/null
crontab -l; ls -la /etc/cron*
ps aux
ss -tulpn
```

- SUID hits go to GTFOBins, which gives the exact syntax per binary.
- Capabilities: `cap_setuid` or `cap_dac_read_search` on something unexpected is usually the path.
- A cron script you can write to, or a `PATH` that resolves into a directory you own.

```
./linpeas.sh
```
Colour-coded and noisy. Read the interesting sections, then confirm each hit by hand.

## Windows

```
whoami /all
systeminfo
net localgroup administrators
wmic service get name,displayname,pathname,startmode
cmdkey /list
reg query HKLM\Software\Policies\Microsoft\Windows\Installer
```

- `whoami /all` gives privileges. `SeImpersonatePrivilege` on a service account is a known path to SYSTEM.
- Unquoted service path with a space: Windows tries each fragment in order.
- `AlwaysInstallElevated` needs both registry keys at `1`.
- `cmdkey /list` and unattended install files for stored credentials.

```
winPEASx64.exe
PowerUp.ps1
```

## Reading the output

- `sudo -l` line by line. `(ALL) NOPASSWD: /usr/bin/find` is a shell, because `find` can execute commands.
- A SUID binary that is not on GTFOBins is still worth a look at its strings and its arguments.
- On Windows, a service path with spaces and no quotes is the finding, not the tool output.

## Traps

- Chasing a kernel exploit while a sudo rule sits in plain sight.
- Running an automated tool and pasting its output as the answer. The tool found the lead; you explain the flaw.
- Escalating and stopping. The next step is often in the new user's crontab or history.

## Background

Every escalation is one of three things: a permission granted too widely, a service running with more privilege than it needs, or a missing patch. Look in that order. Configuration flaws are more common in rooms and far easier to write up than kernel exploits.

## Room notes

<!-- Room-specific: the check that found the path, and what the path was. -->
- [Add per room]
