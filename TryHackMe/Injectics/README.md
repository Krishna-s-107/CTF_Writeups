# Injectics

## Challenge overview

This challenge involved a web application with separate administrator and general-user login areas. The investigation focused on input handling, SQL injection, application behavior, and a server-side template injection (SSTI) issue.

- **Platform:** TryHackMe
- **Challenge:** Injectics
- **Topics:** Web enumeration, SQL injection, Twig SSTI, server-side command execution
- **Difficulty:** Not recorded in the original notes
- **Target:** Use the IP address assigned by your active room session

## 1. Enumeration

I started with an Nmap service scan:

```bash
nmap -A <TARGET_IP>
```

The scan identified:

| Port | Service | Version / details |
|---|---|---|
| 22/tcp | SSH | OpenSSH 8.2p1 |
| 80/tcp | HTTP | Apache httpd 2.4.41 |

I opened the web application and found two login areas: an administrator login and a general-user login.

## 2. Login form behavior

I tested the general login form with a single-quote character (`'`). The application responded with an invalid-keyword message.

The administrator login returned a generic incorrect-username-or-password message.

I used Caido to intercept and inspect the HTTP requests. My initial attempts to submit always-true SQL conditions did not change the response.

The original notes also mention client-side JavaScript containing an exclusion/check statement that displayed the invalid-keyword alert. This was useful for understanding the application's input filtering, but client-side filtering should not be treated as a security boundary.

The notes record the following input as a login-bypass attempt:

```text
'||1=1—;
```

**To verify:** The dash characters and SQL comment syntax in the recorded payload may have been altered when taking notes. Confirm the exact request body and database behavior in the room before treating this as a reproducible payload. The original notes report that this step bypassed the login page.

## 3. Application source inspection

After reaching the index page, I inspected its source and found information about the application's mail-related functionality.

The notes describe an application behavior in which deleting the user table caused default credentials to be inserted again. I used this behavior to regain access to the administrator area with the default credentials.

> **Important:** The original notes do not include the exact database command, request, or evidence supporting this behavior. Do not reproduce destructive database actions outside the authorized lab. Add the precise sequence only after verifying it against your own room notes.

SSH access using the administrator account was unsuccessful; the server returned a permission-denied response.

## 4. Discovering the template engine

I performed directory and file discovery:

```bash
dirsearch -u http://<TARGET_IP>
```

The scan identified `composer.json`. This suggested that the application used PHP and Composer-managed dependencies.

I tested for server-side template evaluation with a simple arithmetic expression:

```twig
{{7*7}}
```

The application returned `49`, indicating that the expression was evaluated by the server. The room notes identify the template engine as Twig.

## 5. Server-side template injection

The original notes record the following Twig expression as the command-execution technique used in the challenge:

```twig
{{["id",""]|sort('passthru')}}
```

The notes report that this resulted in server-side command execution.

The recorded flag-reading expression was:

```twig
{{["cat flags/5d8af1dc14503c7e4bdc8e51a3469f48.txt",""]|sort('passthru')}}
```

The challenge's final flag was obtained using this technique. The flag value itself was not present in the exported notes and is therefore not reproduced here.

## 6. Key takeaways

- Compare how different login forms handle the same input.
- Intercept requests to understand what the browser actually sends to the server.
- Client-side filtering can be bypassed and must not replace server-side validation.
- Publicly accessible configuration and dependency files can reveal useful technology information.
- A harmless arithmetic expression can help identify server-side template evaluation.
- SSTI can become severe when an attacker can reach dangerous template functionality.

## Details to verify

- Confirm the exact SQL injection payload and request parameter from Caido history.
- Document the exact application behavior involving the user table and default credentials.
- Include the relevant `composer.json` dependency/version evidence, if available.
- Confirm the Twig payload syntax and the exact request location where it was evaluated.
- Add a redacted screenshot of the successful SSTI test and the final challenge result.
