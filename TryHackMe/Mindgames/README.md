# Mindgames — TryHackMe Writeup

## Challenge overview

This writeup documents my approach to the TryHackMe **Mindgames** room. The path involved identifying an unusual web application, recognizing the code shown by the site as Brainfuck, obtaining command execution through the input, and escalating privileges through an OpenSSL Linux capability.

> **Note:** Flag values are intentionally omitted.

## 1. Enumeration

I began with an Nmap service/version scan and a scan of all TCP ports:

```bash
nmap -A <target-ip>
nmap -p- <target-ip>
```

The scans identified these open ports:

| Port | Service | Observation |
|---|---|---|
| 22/tcp | SSH | SSH service was available. |
| 80/tcp | HTTP | A web application was hosted here. |

I opened the website on port 80 in a browser to inspect its functionality.

## 2. Web application analysis

The page displayed a block of code that was not human-readable at first glance, an input box, and an output area. The page encouraged visitors to try the code to understand how the website worked.

After investigating the code with assistance, I identified it as **Brainfuck**, an esoteric programming language.

## 3. Command execution and initial access

I tested the input functionality and found that entering the `ls` command resulted in command output. This indicated that the input could be used to execute system commands.

I then used the input to execute a Python reverse-shell payload and received a connection back to my attacking machine.

With this shell, I obtained access to the user-level flag file. I also attempted to access a directory named `tryhackme`, but I could not access it with the permissions of the current shell.

> **To verify:** The original notes do not include the exact input format, the full reverse-shell payload, the listener command, or the precise shell identity at this stage. Add those details from your terminal history if you want the steps to be fully reproducible.

## 4. Linux enumeration

To investigate possible privilege-escalation paths, I transferred **LinPEAS** from my attacking machine to the target. I used `wget` on the target and hosted the file from the attacking machine with a Python HTTP server.

The LinPEAS output highlighted an unusual capability on the OpenSSL binary:

```text
/usr/bin/openssl = cap_setuid+ep
```

This indicated that the OpenSSL executable had the `cap_setuid` capability enabled.

## 5. Privilege escalation through OpenSSL

I researched the OpenSSL capability finding and referred to the OpenSSL entry on GTFOBins:

[GTFOBins — OpenSSL](https://gtfobins.org/gtfobins/openssl/)

The documented approach required a shared-object payload. The target did not have `gcc` available, so I generated the shared-object file on my attacking machine instead. I then transferred the resulting `.so` file to the target using `wget`.

After executing the OpenSSL-based payload with the transferred shared object, I obtained a root shell and located the root-level flag file.

> **To verify:** The original notes do not contain the exact shared-object source code, compilation command, transfer command, or final OpenSSL invocation. These have deliberately not been reconstructed or guessed. Add the exact commands from your notes or shell history before treating this as a fully reproducible walkthrough.

## 6. Key takeaways

- Nmap service and full-port scans helped identify the exposed SSH and HTTP services.
- Recognizing Brainfuck helped make sense of the unusual code displayed by the web application.
- Testing the web input revealed command execution, which I used to obtain a reverse shell in the authorized lab.
- LinPEAS helped identify a potentially useful Linux capability.
- The `cap_setuid` capability on `/usr/bin/openssl` provided the privilege-escalation path.
- When a compiler is unavailable on a target, a required artifact may need to be built on the attacking machine and transferred to the lab target, as permitted by the challenge.

## 7. References

- [GTFOBins — OpenSSL](https://gtfobins.org/gtfobins/openssl/)

---

*Completed as part of my TryHackMe cybersecurity learning journey. All testing was performed in the authorized CTF environment. Flag values are not included.*
