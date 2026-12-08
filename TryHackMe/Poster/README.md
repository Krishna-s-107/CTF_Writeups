# Poster

## Challenge overview

The challenge involved a target running a relational database management system (RDBMS). The objective was to enumerate the exposed services, identify a way to gain access, and progress through the machine to retrieve the user and root flags.

- **Platform:** TryHackMe
- **Challenge:** Poster
- **Topics:** PostgreSQL, service enumeration, Metasploit, SSH, Linux privilege escalation
- **Difficulty:** Not recorded in the original notes
- **Target:** Use the IP address assigned by your active room session

## 1. Enumeration

I began with an Nmap service and version scan:

```bash
nmap -A <TARGET_IP>
```

The scan identified the following services:

| Port | Service | Observation |
|---|---|---|
| 80/tcp | HTTP | A web application was available |
| 5432/tcp | PostgreSQL | PostgreSQL 9.5.x was detected |

The PostgreSQL version was fingerprinted as one of the 9.5.8–9.5.10 or 9.5.17–9.5.23 ranges.

## 2. Web application inspection

I opened the target IP address in a browser and found a website with a sign-up form.

I tested the email field with a basic script-string input:

```html
<script>alert("hi")</script>
```

The application rejected it because the input was not a valid email address. After entering a syntactically valid email address, the site displayed a thank-you message.

I also inspected the page source. The form's `action` attribute was set to `#`. This observation alone did not establish a vulnerability, so I continued with the exposed database service.

## 3. PostgreSQL enumeration and access

I attempted to connect to PostgreSQL using the default `postgres` account. The room notes indicate that the task hint recommended using a Metasploit auxiliary scanner to enumerate PostgreSQL credentials.

The module used was:

```text
auxiliary/scanner/postgres/postgres_login
```

The scan identified a working PostgreSQL login in the lab. The original notes recorded the account as `postgres` and the database as `template1`; the password is intentionally not reproduced in this public writeup.

> **Security note:** Do not publish reusable passwords or credentials. The credential has been redacted from this repository.

## 4. Command execution

The next step used the Metasploit module:

```text
exploit/multi/postgres/postgres_copy_from_program_cmd_exec
```

The original notes report that this provided command execution in the context of the PostgreSQL service account.

I then used basic filesystem enumeration to inspect the accessible directories. The notes record discovery of another local account and a `user.txt` file.

## 5. SSH access and local enumeration

After discovering another account's credentials in the lab, I used SSH to access the machine. The actual username and password are not included here.

I transferred LinPEAS from my local machine using a temporary Python HTTP server, then executed it on the target to enumerate possible privilege-escalation paths.

The scan highlighted an HTML configuration file containing information associated with another user account, Alison.

## 6. Privilege escalation

Using the credentials discovered during local enumeration, I logged in as Alison.

I checked the account's sudo permissions:

```bash
sudo -l
```

The recorded output was:

```text
(ALL : ALL) ALL
```

This indicated that Alison could run commands as any user, including root. I used the permitted privilege to read the root flag.

## 7. Key takeaways

- Enumerate all exposed services, not only the website.
- PostgreSQL can expose security risks when weak or reused credentials are present.
- Database command-execution features can have serious consequences when improperly secured.
- Configuration files may contain sensitive information that enables lateral movement.
- Always inspect `sudo -l` when assessing Linux privilege boundaries.

## Details to verify

- Record the exact Nmap output and the precise PostgreSQL version.
- Add the exact LinPEAS finding that identified Alison's account information, without exposing reusable credentials.
- Add the exact commands used to transfer and execute LinPEAS.
- Add screenshots with sensitive credentials and flags redacted, if publication rules require it.
- The original notes mention both a `user.txt` discovery and later access as Alison; clarify which account owned the user flag and how it was retrieved.
