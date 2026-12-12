# Nmap: the first five minutes of everything

Every room starts the same way. You are given an IP address and nothing else. Somewhere on that machine there is a way in, and the only thing you know for certain is that you do not know which door it is.

Nmap is how you find the doors. It is also the reason two people can do the same room and one finishes in twenty minutes while the other spends an hour guessing.

## What breaks without it

Without a scan you are guessing. You try SSH because SSH is common. You open the browser and find nothing. You assume the box is patched, when in fact the interesting service is on port 8080 and you never looked.

A scan does not just find open ports. It gives you versions, and versions are what turn a blank machine into a list of possible weaknesses.

## The mental model

Think of a host as a building with 65535 doors. Most are bricked up. Some are open, and behind each open door is a service that expects a certain kind of conversation.

Your job in the first pass is to write down which doors are open and what is behind them. Not to break in yet. Writing it down matters, because you will come back to that list five times before the room is done.

## The method

**1. Find out which hosts are alive.** On a network range, not a single host.

```
nmap -sn 10.10.10.0/24
```

**2. Scan the common ports quickly.** This is the pass you act on immediately.

```
nmap -sC -sV -oA scans/initial 10.10.10.10
```

`-sC` runs the default script set, which is light and informative. `-sV` asks each open port what it is and what version it runs. `-oA` writes the results in three formats so you never have to re-run the scan to remember what it said.

**3. Scan every port in the background.** Rooms hide services above port 1000 exactly to catch people who stop at the default scan.

```
nmap -p- --min-rate 1000 -T4 -oA scans/alltcp 10.10.10.10
```

This takes minutes, sometimes longer on a filtered host. Start it, then work the ports you already have.

**4. Come back and identify the new ports properly.**

```
nmap -sC -sV -p 22,80,139,445,3389 -oA scans/services 10.10.10.10
```

**5. Add UDP when the room points at it.** SNMP and DNS live there.

```
sudo nmap -sU --top-ports 20 -oA scans/udp 10.10.10.10
```

**6. Use targeted scripts once you know the service.**

```
nmap -p 445 --script smb-os-discovery,smb-enum-shares 10.10.10.10
```

## Reading the result like an attacker

Three things in the output change what you do next.

**The state of the port.** `open` means a service answered. `filtered` means something dropped the probe, which usually means a firewall, which is information in itself. `closed` means nothing is listening.

**The version string.** `Apache httpd 2.4.49` is a specific build with a known path traversal. `OpenSSH 7.2` is an old default configuration. A bare `http` with no version tells you nothing, so rescan that port with `-sV --version-all` and look again.

**The script output.** Default scripts hand over the next step more often than people expect: anonymous FTP allowed, SMB signing disabled, a `.git` directory exposed, a title that names a hostname you can add to `/etc/hosts`.

## Mistakes people make

- Using `-A` everywhere. It is `-sC -sV -O` plus traceroute, which is slow and noisy, and it hides which flag produced which line.
- Stopping at the top 1000 ports because the first scan looked complete.
- Scanning with `-T5`. You get false negatives, and a false negative is worse than a slow scan because you stop looking.
- Not saving output. You will want to compare the first scan with the scan after the box changes.
- Running `--script vuln` in a room that does not allow it. It is loud, it can knock a fragile service over, and it teaches you nothing.
- Forgetting `-Pn` on a host that drops ICMP, then concluding the host is down.

## Where this shows up in the path

Every room in the path after the introduction starts with a scan. In the network security module the scan is the lesson. In the later web and privilege escalation rooms it is the thing you do in the first two minutes so you can spend the rest of the time on the actual vulnerability.

## Room notes

<!-- Room-specific: hosts, open ports, and what the scan led to. Keep it here, not in the sections above. -->
- [Add per room]
