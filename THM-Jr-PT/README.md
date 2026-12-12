# THM-Jr-PT - PNPT quick reference and study notes

**What this is:** the pages I want open on exam day. Each folder is a fast lookup sheet first (commands, flags, order, traps) and the explanation behind it second. Use it to revise, and to reach for a command while the clock is running.

The rule from the repo root still applies. No flags, no room answers, no spoilers.

## Where to look, fast

| If you are about to... | Open |
|---|---|
| scan a host or a range | [01-Nmap](./01-Nmap/) |
| turn an open port into information | [02-Enumeration](./02-Enumeration/) |
| attack a web application | [03-Web-Hacking](./03-Web-Hacking/) |
| go from a shell to root or SYSTEM | [04-PrivEsc-Linux-Windows](./04-PrivEsc-Linux-Windows/) |
| work a Windows domain | [05-Active-Directory](./05-Active-Directory/) |
| write the report or prep the debrief | [06-Writeups](./06-Writeups/) |
| drive Metasploit or build a payload | [07-Metasploit](./07-Metasploit/) |
| crack or spray credentials | [08-Password-Attacks](./08-Password-Attacks/) |
| reach a host that is not routable from your machine | [09-Pivoting](./09-Pivoting/) |
| write the room up afterwards | [00-Templates](./00-Templates/) |

## How each page is built

1. **When you reach for this** - one line, so I land on the right page in seconds.
2. **Order of operations** - what to run, in what sequence.
3. **Commands and flags** - the real syntax, with what each flag changes.
4. **Reading the output** - what the result looks like and what to do next.
5. **Traps** - the two or three things that cost time.
6. **Background** - the explanation, for revision rather than panic.

## Study loop

Read the topic page before the matching room. Write the room up in [06-Writeups](./06-Writeups/) using [00-Templates](./00-Templates/). Keep room-specific detail in the room folder so these pages stay general and reusable.
