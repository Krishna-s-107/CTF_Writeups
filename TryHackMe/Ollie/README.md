# Ollie

## Challenge overview

This challenge involved a web application identified as phpIPAM, an IP address management platform. The investigation included web and directory enumeration, SQL injection, command execution, obtaining a reverse shell, moving to another local account, and escalating privileges.

- **Platform:** TryHackMe
- **Challenge:** Ollie
- **Topics:** Web enumeration, phpIPAM, SQL injection, command execution, reverse shell, Linux privilege escalation
- **Difficulty:** Not recorded in the original notes
- **Target:** Use the IP address assigned by your active room session

## 1. Enumeration

I began with an Nmap scan:

```bash
nmap -A <TARGET_IP>
```

The scan identified:

| Port | Service | Version / details |
|---|---|---|
| 22/tcp | SSH | OpenSSH 8.2p1 |
| 80/tcp | HTTP | Apache httpd 2.4.41 |

I then used Dirsearch to discover additional web paths:

```bash
dirsearch -u http://<TARGET_IP>
```

The scan identified a `/db` directory. Inside it, I found a schema file that contained an administrator username and a password hash.

## 2. Web application identification

I opened the website and found a login page. The application identified itself as phpIPAM, version 1.4.5.

I researched the identified version and found that the routing section was reported to be vulnerable to SQL injection.

## 3. SQL injection and command execution

The original notes record using the SQL injection vulnerability to write a PHP command-execution file to the web root.

The recorded SQL fragment was:

```sql
" UNION SELECT 1,2,3,0x3c3f7068702073797374656d28245f4745545b27636d64275d293b203f3e INTO OUTFILE '/var/www/html/shell.php';
```

The fragment decodes to PHP code that invokes a system command using a request parameter. The original notes report that the resulting file was accessible at:

```text
http://<TARGET_IP>/shell.php
```

I tested command execution by running a basic directory-listing command.

> **Reproducibility note:** The original notes do not include the full HTTP request, injection parameter, column mapping evidence, or database permissions. These details are necessary to reproduce the SQL injection reliably and should be added from the original lab session.

## 4. Reverse shell

After confirming command execution, I used a web-shell/reverse-shell payload generated with the help of `revshells.com` and obtained a shell on the target.

The exported notes do not contain the exact listener command, payload, or connection details, so these have not been invented here.

## 5. Moving to the Ollie account

I used the credentials recovered during the challenge to switch to the `ollie` account:

```bash
su - ollie
```

The notes mention that the password was retrieved from a service running on port `1337`. After switching users successfully, I retrieved the user flag.

**To verify:** Add how the password was discovered and the exact evidence linking it to the Ollie account. Do not publish reusable credentials.

## 6. Privilege escalation

I first checked sudo permissions:

```bash
sudo -l
```

This did not provide a useful path according to the original notes.

After further enumeration and research, I identified a file named `feedme` in `/usr/bin`. The notes describe it as an automatically executed file and report that modifying the relevant behavior allowed escalation to root.

I then obtained root access and retrieved the root flag.

> **To verify:** The original notes do not explain the file's ownership, permissions, execution mechanism, or the exact modification made. These are important technical details; add them from your lab evidence before publishing this as a reproducible privilege-escalation walkthrough.

## 7. Key takeaways

- Directory enumeration can expose application files and database artifacts.
- Identifying the exact web application and version helps narrow vulnerability research.
- SQL injection can have consequences beyond data disclosure when database permissions allow file writes.
- A web shell can provide an initial foothold, but the execution context may be limited.
- Local enumeration should include account discovery, file permissions, scheduled or automatic execution, and sudo permissions.

## Details to verify

- Include the relevant schema finding, with hashes and credentials redacted.
- Record the exact vulnerable routing request and the SQL injection parameter.
- Verify the SQL fragment and resulting PHP file contents.
- Add the reverse-shell listener and payload details from your own notes, if allowed by the room rules.
- Explain how the Ollie password was obtained.
- Document the `feedme` file's permissions, owner, execution context, and exact privilege-escalation path.
- Add redacted screenshots for the key findings.
