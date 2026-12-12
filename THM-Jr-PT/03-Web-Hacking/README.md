# Web hacking: following your input

A web application is a machine for taking something you typed and doing something with it. Every vulnerability in this page is the same story told differently: your input arrived somewhere it was not meant to arrive, and the application treated it as an instruction.

That single idea is worth more than memorising payloads. Learn to follow the input, and new vulnerability classes stop being new.

## The tool: Burp Suite

Burp sits between your browser and the site. Every request passes through it, and you can stop, read, change and repeat any of them.

Setup that actually works:

1. Proxy, Proxy settings, add a listener on `127.0.0.1:8080`.
2. Point the browser at that proxy, or use Burp's built-in browser.
3. Visit `http://burp` and download the CA certificate, then import it into the browser so HTTPS works.
4. Target, Scope settings, add the room's host. History becomes readable instead of noise.
5. Turn interception off. Work from the HTTP history, not from a proxy that pauses every request.

The four tools inside Burp you will live in:

- **Repeater**: send a request, change one character, compare. This is where most findings come from.
- **Intruder**: the same request with a wordlist in one position. Useful for directories, parameters and login forms.
- **Decoder**: base64, URL and hex, for cookies and tokens.
- **Comparer**: diff two responses when a payload seems to do nothing.

## The checklist, with the reasoning

### Content discovery

Before attacking anything, find out what exists.

```
ffuf -u http://10.10.10.10/FUZZ -w /usr/share/seclists/Discovery/Web-Content/common.txt -mc 200,301,302,403
```

Check `robots.txt`, `sitemap.xml`, `.git/`, backup files (`.bak`, `.old`, `~`), `/admin`, `/api` and anything the JavaScript references. A hidden endpoint is often the whole room.

### SQL injection

The application builds a database query by pasting your input into it. If you can break out of the string, you can rewrite the query.

A single quote is the test: `'`. A database error or a changed page means your quote reached the query. Then:

```
' OR 1=1-- -
```

If that logs you in, the query was doing string comparison and you made the condition true for every row.

To read data instead of bypassing a check, find the number of columns first:

```
' ORDER BY 1-- -
' ORDER BY 2-- -
```

Increase until the page errors. The last number that worked is the column count. Then place data into the page:

```
' UNION SELECT NULL,NULL-- -
' UNION SELECT username,password FROM users-- -
```

`sqlmap` automates all of this, and the path allows it in places, but run the manual version first. You cannot interpret sqlmap's output if you have not seen the query behave.

### Cross site scripting, XSS

Your input comes back in the page as HTML instead of text, so the browser runs it as code.

Reflected: the payload is in the request and appears in the response.

```
<script>alert(1)</script>
<img src=x onerror=alert(1)>
```

Stored: the payload is saved and served to someone else later. A comment field is the classic example.

DOM based: the page's own JavaScript takes something from the URL and writes it into the page. `document.write`, `innerHTML` and `eval` are the places to look.

The alert box is a proof, not the impact. The impact is that script runs in another user's session, which means their cookies, their actions, their account.

### IDOR, insecure direct object reference

The application decides what you may see based on an identifier you control.

```
GET /profile?id=12
```

Change it to `13`. If you see another user's data, the application is checking that you are logged in but not that the record is yours. Try the same trick on API endpoints, invoice numbers, file names and any parameter that looks like an id.

This is the most common real-world finding in the entire path, and it needs no payload at all.

### File inclusion

The application includes a file whose name you supply.

```
http://10.10.10.10/page.php?file=../../../../etc/passwd
```

Local file inclusion reads files on the server. Remote file inclusion loads a file from your machine, if the configuration allows it. A PHP filter wrapper can read source code that would otherwise execute:

```
http://10.10.10.10/page.php?file=php://filter/convert.base64-encode/resource=index.php
```

Decode the output with Burp's Decoder. Source code gives you credentials, endpoints and the next vulnerability.

### Command injection

The application passes your input to the operating system.

```
; id
| whoami
&& whoami
$(id)
```

Each separator does something slightly different: `;` runs the next command regardless, `|` pipes, `&&` runs only on success, `$()` substitutes. If the output of `id` appears on the page, you have code execution on the server, and privilege escalation starts from there.

### File uploads

An upload form is only safe if the file cannot be executed or read back.

What to test, in order:

- Upload a normal file and find where it lands. Can you request it directly?
- Change the extension: `.php`, `.phtml`, `.php5`.
- Change the `Content-Type` header to something allowed.
- Double extension: `shell.php.jpg`.
- If a magic byte check exists, prepend the image header and keep the code after it.

If the uploaded file executes when you request it, that is a web shell. If it is only readable, it is still a way to host content.

## Mistakes people make

- Testing with a proxy that intercepts everything, then fighting the tool instead of the target.
- Changing five things in one request. Change one thing, look, change the next.
- Treating `alert(1)` as the finding. It is the proof; the impact is what you write in the report.
- Forgetting to check the response headers and cookies. A cookie without `HttpOnly` turns an XSS into session theft.
- Using automated tools before manual testing, then reporting a tool's output without understanding it.
- Attacking an endpoint that is out of scope for the room.

## Where this shows up in the path

The web module is where the path stops being about ports and starts being about logic. Every vulnerability here returns in later rooms, usually combined with something from enumeration: a credential from an SMB share that logs you into a web panel, an IDOR that leaks a token, a file inclusion that reads a config with a database password.

## Room notes

<!-- Room-specific: endpoint, parameter, technique, and why it worked. -->
- [Add per room]
