# THM-Jr-PT - the Jr Penetration Tester path, written out

These are my notes for the TryHackMe Jr Penetration Tester path. Not a list of answers: a written explanation of each topic, in the order the path teaches it, so that a room becomes practice instead of a first encounter.

The rule from the repo root still applies here. No flags, no room answers, no spoilers.

## Who this is for

Someone who can open a terminal and type a command, and knows nothing about the topic yet. Every folder starts from why the topic exists before it shows a single command. If you are past that, the commands and the mistakes sections are the parts worth reading.

## Folders

| Folder | Topic | The question it answers |
|---|---|---|
| [00-Templates](./00-Templates/) | Templates | How do I write this down so it is useful later? |
| [01-Nmap](./01-Nmap/) | Network scanning | What is actually running on this machine? |
| [02-Enumeration](./02-Enumeration/) | Service enumeration | What can each of those services tell me without a password? |
| [03-Web-Hacking](./03-Web-Hacking/) | Web application attacks | Where does my input end up, and what can it do there? |
| [04-PrivEsc-Linux-Windows](./04-PrivEsc-Linux-Windows/) | Privilege escalation | I have a shell. How do I get root or SYSTEM? |
| [05-Active-Directory](./05-Active-Directory/) | Active Directory | How does a Windows domain work, and how is it attacked? |
| [06-Writeups](./06-Writeups/) | Writeups and reporting | How do I turn all of this into something someone reads? |
| [07-Metasploit](./07-Metasploit/) | Metasploit | When is a framework the right tool, and how do I drive it? |
| [08-Password-Attacks](./08-Password-Attacks/) | Password attacks | How are passwords actually broken, and what does it cost? |

## How to use it

1. Read the topic folder before the matching room. The room then tests understanding rather than introducing ideas.
2. Write the room up in [06-Writeups](./06-Writeups/) using the templates in [00-Templates](./00-Templates/).
3. Keep room details (hosts, credentials, paths) inside the room's folder. The topic pages stay general, so they keep being useful.
4. Do not move on until you can explain the finding and how a defender would fix it. That is the difference between finishing a room and learning something.
