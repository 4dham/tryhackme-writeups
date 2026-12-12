# Password attacks

**When you reach for this:** you have usernames and need a password, or you have a hash and need the plaintext.

## Order of operations

1. Decide: online (a live service) or offline (a hash).
2. Online: check the lockout policy first. Then spray, not brute force.
3. Offline: identify the hash type, then pick the mode number.
4. Wordlist first, rules second, mask last.

## Online

```
hydra -l admin -P /usr/share/wordlists/rockyou.txt ssh://10.10.10.10
```
- `-l` single user, `-L` user list, `-P` password list.

```
hydra -l admin -P /usr/share/wordlists/rockyou.txt 10.10.10.10 http-post-form "/login:user=^USER^&pass=^PASS^:F=Invalid"
```
Three colon separated parts: path, body with `^USER^` and `^PASS^`, and the failure string. `F=` is what appears on a failed login. Get that wrong and every attempt looks like a success.

```
nxc smb 10.10.10.10 -u users.txt -p 'Season2024!' --continue-on-success
```
Spraying: one password, many users, one attempt each. Survives lockout policies.

## Offline

```
hashcat -m 0 hash.txt /usr/share/wordlists/rockyou.txt
hashcat -m 1000 ntlm.txt /usr/share/wordlists/rockyou.txt
hashcat -m 1800 sha512crypt.txt /usr/share/wordlists/rockyou.txt
hashcat -m 13100 kerberoast.txt /usr/share/wordlists/rockyou.txt
hashcat -m 18200 asrep.txt /usr/share/wordlists/rockyou.txt
```

Modes worth memorising: `0` MD5, `1000` NTLM, `1800` sha512crypt, `13100` Kerberoast, `18200` AS-REP.

```
hashcat -m 1000 ntlm.txt /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule
```
Rules mutate each word: capitals, years, symbols. This is what catches `Password1!` from `password`.

```
hashcat -m 1000 ntlm.txt -a 3 ?u?l?l?l?l?d?d?s
```
Mask attack: one upper, four lower, two digits, one symbol. Slow, but it matches a real pattern.

```
john --wordlist=/usr/share/wordlists/rockyou.txt hashes.txt
john --show hashes.txt
```

## Reading the output

- `hashcat` prints the hash type it thinks you gave it. If that line looks wrong, stop and fix the mode.
- A crack that finishes in seconds means a weak password, which is itself the finding.
- A crack that runs forever usually means the wrong mode or a slow KDF, not an impossible password.

## Traps

- Brute forcing before enumerating. A readable share with a config file beats a million guesses.
- Hydra against an account with a lockout policy, locking out the account you needed.
- Wrong failure string in `http-post-form`, so every attempt looks successful.
- Not writing the fix into the report: length, uniqueness, a password manager, MFA.

## Background

Passwords are attacked in two ways. Online attacks are slow and logged; offline attacks are fast and silent. Knowing which one you are doing tells you whether to reach for `hydra` or `hashcat`, and whether anyone will notice.

## Room notes

<!-- Room-specific: the service, the wordlist that worked, the reasoning. Never the password. -->
- [Add per room]
