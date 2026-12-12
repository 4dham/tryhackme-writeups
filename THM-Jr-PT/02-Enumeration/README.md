# Enumeration: asking a service what it knows

A port number is not information. "445 is open" tells you almost nothing. "445 is open, SMB signing is disabled, there is a share called backups that anyone can read, and it contains a `.kdbx` file" is the whole room solved.

Enumeration is the work of turning the first statement into the second.

## Why it matters more than exploitation

Exploitation is usually one command. Enumeration is the hour before it. When a room feels impossible, it is nearly always because a service was skimmed rather than read.

There is also a defensive reason to learn this properly. Every piece of information a service gives away without authentication is a finding. A share that anyone can list is a finding even if nobody attacks it.

## The mental model

Each service answers a fixed set of questions. Your job is to ask all of them, in a sensible order, and write down the answers.

A good rule: enumerate until new commands stop producing new information. Then move on.

## Service by service

### SMB, ports 139 and 445

The most productive service in Windows rooms.

```
smbclient -L //10.10.10.10/ -N
smbclient //10.10.10.10/backups -N
smbmap -H 10.10.10.10
enum4linux-ng -A 10.10.10.10
nxc smb 10.10.10.10 -u '' -p '' --shares
```

What you are looking for: a share list without credentials, a readable share, a writable share, usernames in share names or comments, SMB signing disabled, and the host name and domain, which you will need later.

### FTP, port 21

```
ftp 10.10.10.10
```

Try `anonymous` with an empty password. If it works, list everything and look for backups, configs and anything with a date in the name. If the FTP root is also served over HTTP, the same files may be readable in the browser, which is sometimes the intended path.

### SSH, port 22

```
ssh -o PreferredAuthentications=none user@10.10.10.10
```

The banner gives the version. More useful: a valid username. SSH rarely falls on its own, but once you have credentials from elsewhere it becomes your shell. Note which authentication methods the server accepts, because password auth being enabled is itself worth knowing.

### HTTP and HTTPS

```
whatweb -a 3 http://10.10.10.10
curl -sI http://10.10.10.10
gobuster dir -u http://10.10.10.10 -w /usr/share/wordlists/dirb/common.txt
ffuf -u http://10.10.10.10/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt
```

Read `robots.txt` and `sitemap.xml`. Read the HTML comments. Read the response headers, because a framework name and a version are the start of a CVE search. If the site mentions a domain name, add it to `/etc/hosts` and try virtual host discovery, because a second site on the same IP is a common hiding place.

### DNS, port 53

```
dig axfr @10.10.10.10 domain.thm
dig @10.10.10.10 domain.thm ANY
```

A zone transfer gives you the entire map of the domain in one command. If it is refused, brute force subdomains with a wordlist instead.

### SNMP, port 161

```
snmpwalk -v2c -c public 10.10.10.10
```

Community strings of `public` and `private` are common in labs. Running processes, installed software, usernames and sometimes command lines come straight out of it.

### NFS, port 2049

```
showmount -e 10.10.10.10
```

Look at the export list and its options. `no_root_squash` on a writable export is a well known escalation path.

### Databases and caches

```
mysql -h 10.10.10.10 -u root -p
redis-cli -h 10.10.10.10
```

Test empty and default credentials. A Redis instance with no authentication is effectively remote command execution once you know the technique, and MySQL with `root` and no password is a data breach waiting to be read.

## Wordlists

- `/usr/share/wordlists/dirb/common.txt` for a fast first directory pass.
- `/usr/share/seclists/` for anything more specific. Raft lists for web content, `Discovery/DNS` for subdomains.
- `/usr/share/wordlists/rockyou.txt` for password work in labs, after decompressing it.

Start small. A 20,000 line wordlist against a slow box wastes the hour you needed for the actual vulnerability.

## Mistakes people make

- Running one tool per service and stopping. `enum4linux-ng` is a starting point, not an answer.
- Ignoring the boring output. A hostname in an SMB banner is often the vhost you need.
- Enumerating everything at once and writing nothing down. Keep a notes file with the command and the finding next to it.
- Brute forcing before reading. If a share is readable anonymously, you do not need a password yet.
- Forgetting that enumeration is also the evidence for the report. "Anonymous SMB access allowed" is a finding with a command behind it.

## Room notes

<!-- Room-specific: which service gave the first real lead, and what it was. -->
- [Add per room]
