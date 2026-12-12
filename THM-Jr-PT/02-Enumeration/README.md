# Enumeration

**When you reach for this:** nmap gave you open ports and you need to turn them into a lead, a username, a share or a password.

## Order of operations

1. One service at a time, starting with the one that has the most history of leaking data: SMB, HTTP, FTP, then the rest.
2. Establish the exact product and version.
3. Ask what the service exposes with no credentials.
4. Collect names: users, shares, vhosts, paths.
5. Write each lead with the command that produced it.
6. Stop when new commands stop producing new information.

## Commands and flags

### SMB, 139 and 445

```
smbclient -L //10.10.10.10/ -N
```
- `-L` list shares, `-N` no password. Anonymous listing is a finding by itself.

```
smbclient //10.10.10.10/backups -N
```
Connect to one share. `get file`, `mget *`, `recurse ON` inside.

```
smbmap -H 10.10.10.10
```
Shows each share with read and write permissions in one table.

```
enum4linux-ng -A 10.10.10.10
```
- `-A` everything: users, groups, shares, password policy, OS info.

```
nxc smb 10.10.10.10 -u '' -p '' --shares
```
Null session share check, and `--users` or `--groups` when you have a credential.

### HTTP, 80 and 443

```
whatweb -a 3 http://10.10.10.10
```
- `-a 3` aggression level: more probes, better fingerprint.

```
gobuster dir -u http://10.10.10.10 -w /usr/share/wordlists/dirb/common.txt
ffuf -u http://10.10.10.10/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt -mc 200,301,302,403
```
- `-mc` show only these status codes, which cuts the noise on a 404-heavy site.

Read `robots.txt`, `sitemap.xml`, HTML comments and response headers before brute forcing anything.

### FTP, 21

```
ftp 10.10.10.10
```
Try `anonymous` with an empty password. Look for backups and configs, and for a writable directory.

### DNS, 53

```
dig axfr @10.10.10.10 domain.local
```
A zone transfer returns the whole map. If it is refused, brute force subdomains.

### SNMP, 161

```
snmpwalk -v2c -c public 10.10.10.10
```
- `-v2c` version 2c, `-c` community string. Try `public`, then `private`.

### NFS, 2049

```
showmount -e 10.10.10.10
```
Read the export list and the options. `no_root_squash` on a writable export is an escalation path.

### Databases

```
mysql -h 10.10.10.10 -u root -p
redis-cli -h 10.10.10.10
```
Empty or default credentials are common in labs.

## Reading the output

- A share list without credentials is a finding. A writable share is a path.
- A hostname or domain in a banner is the vhost you will need for `/etc/hosts`.
- A version is a search term. A username is a login attempt waiting for a password.

## Traps

- Running one tool per service and stopping. `enum4linux-ng` output is a starting point.
- A 20,000 line wordlist against a slow box. Start with `common.txt`, expand only if it fails.
- Brute forcing before reading. If a share is readable anonymously, you do not need a password yet.

## Background

Every service answers a fixed set of questions. Enumeration is asking all of them in a sensible order and writing down the answers. Exploitation is usually one command; enumeration is the hour before it, and it is where rooms are actually solved.

## Room notes

<!-- Room-specific: which service gave the first real lead, and what it was. -->
- [Add per room]
