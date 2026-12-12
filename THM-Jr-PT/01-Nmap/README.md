# Nmap

**When you reach for this:** the first two minutes of any box. You have an IP and nothing else.

## Order of operations

1. Fast scan of common ports, with versions and default scripts.
2. Full TCP scan in the background.
3. Re-run version detection on the new ports.
4. UDP only if the room points at it.
5. Save every scan with `-oA`.

## Commands and flags

```
nmap -sC -sV -oA scans/initial 10.10.10.10
```

- `-sC` default script set: banners, shares, anonymous access, titles.
- `-sV` service and version detection on open ports.
- `-oA` writes `.nmap`, `.xml` and `.gnmap`, so the scan is reproducible.

```
nmap -p- --min-rate 1000 -T4 -oA scans/alltcp 10.10.10.10
```

- `-p-` all 65535 TCP ports. Rooms hide services above 1000 for exactly this reason.
- `--min-rate 1000` at least 1000 packets per second, which keeps the scan in minutes.
- `-T4` aggressive timing. Faster than default, less lossy than `-T5`.

```
nmap -sC -sV -p 22,80,445 -oA scans/services 10.10.10.10
```
Second pass on the ports the full scan found. Cheaper than re-scanning everything.

```
sudo nmap -sU --top-ports 20 -oA scans/udp 10.10.10.10
```
- `-sU` UDP. Slow by nature, so limit it with `--top-ports`.

```
nmap -sn 10.10.10.0/24
```
Host discovery only, for a range.

```
nmap -Pn -sV -p 80,443 10.10.10.10
```
- `-Pn` skip host discovery. Use it when ICMP is filtered and the host looks down.

```
nmap -p 445 --script smb-os-discovery,smb-enum-shares 10.10.10.10
```
Targeted NSE once the service is known.

## Reading the output

- `open`: a service answered, go enumerate it.
- `filtered`: something dropped the probe. A firewall, not a closed door.
- `closed`: nothing listening, move on.
- Version strings are the lead: `Apache httpd 2.4.49`, `OpenSSH 7.2`, `Microsoft Windows RPC`. A bare `http` needs `-sV --version-all` before it means anything.

## Traps

- `-T5` gives false negatives. You then stop looking at a port that is actually open.
- `-p-` without `--min-rate` can run for an hour against a filtered host. Start it in the background.
- `-sS` and `-O` need root. Without it nmap falls back to a TCP connect scan and prints a warning people skip past.

## Background

Nmap answers one question: what is listening here, and what is it running? Everything after the scan depends on that answer, which is why a missed port is the most expensive mistake in a room.

The useful habit is to write the port list down as a table: port, service, version, and what you tried. When a box stalls, that table is where the answer usually is.

## Room notes

<!-- Room-specific: hosts, open ports, and what the scan led to. -->
- [Add per room]
