# Ollie

## Challenge Overview

This challenge involved compromising a web application identified as
**phpIPAM (v1.4.5)**. The investigation included port scanning,
directory enumeration, identifying a SQL injection vulnerability,
gaining remote command execution, obtaining a reverse shell, switching
to another local user, and escalating privileges to root.

-   **Platform:** TryHackMe
-   **Challenge:** Ollie
-   **Topics:** Nmap, Web Enumeration, phpIPAM, SQL Injection, Remote
    Code Execution (RCE), Reverse Shell, Linux Privilege Escalation
-   **Difficulty:** Not recorded in the original notes
-   **Target:** Use the IP address assigned by your active room session.

## 1. Enumeration

I started with an Nmap scan to identify the open ports and running
services:

``` bash
nmap -A <TARGET_IP>
```

The scan identified the following open ports:

  Port     Service   Version / Details
  -------- --------- ---------------------
  22/tcp   SSH       OpenSSH 8.2p1
  80/tcp   HTTP      Apache httpd 2.4.41

To identify additional open ports, I performed a full port scan:

``` bash
nmap -p- <TARGET_IP>
```

This scan revealed an additional port:

-   **1337/tcp** -- A service named `waste`.

I connected to the service using Netcat:

``` bash
nc <TARGET_IP> 1337
```

Through this service, I retrieved an administrator password, which was
later useful for moving to another local user.

## 2. Directory Enumeration

Next, I used Dirsearch to discover hidden directories and files on the
web server:

``` bash
dirsearch -u http://<TARGET_IP>
```

The enumeration revealed a `/db` directory.

Inside this directory, I discovered a schema file containing database
information. While examining the file, I found:

-   An administrator username.
-   A password hash.

These findings provided additional information about the application's
database and authentication setup.

## 3. Web Application Identification

I opened the website running on port 80 and inspected the login page.

The application identified itself as:

**phpIPAM -- IP Address Management (v1.4.5)**

I started researching vulnerabilities associated with this version of
phpIPAM and discovered a reported SQL injection vulnerability in the
routing section.

## 4. SQL Injection and Remote Code Execution

After identifying the SQL injection vulnerability, I investigated how it
could be used to achieve command execution on the server.

The original lab notes record using SQL injection to write a PHP
command-execution file into the web server's document root.

The resulting PHP file was accessible through:

``` text
http://<TARGET_IP>/shell.php
```

I accessed the page and tested whether command execution was working by
executing a basic `ls` command.

The test confirmed that I had achieved Remote Code Execution (RCE)
through the web application.

## 5. Reverse Shell

After confirming RCE, I used [revshells.com](https://www.revshells.com/)
to generate a reverse-shell payload.

I executed the payload through the command-execution functionality and
successfully obtained a reverse shell on the target machine.

This provided an initial foothold on the system.

## 6. Moving to the Ollie User

After obtaining the initial shell, I attempted to switch to the `ollie`
user.

I used the following command:

``` bash
su - ollie
```

When prompted for the password, I entered the password previously
retrieved from the service running on port 1337.

The authentication was successful, and I gained access to the `ollie`
account.

I then retrieved the **user flag**.

## 7. Privilege Escalation to Root

After obtaining the user flag, I started investigating possible
privilege-escalation methods.

First, I checked the available sudo permissions:

``` bash
sudo -l
```

However, this did not reveal a useful privilege-escalation path.

After exploring several dead ends, I referred to additional writeups for
hints and discovered an interesting file named `feedme` in `/usr/bin`.

Upon further investigation, I found that:

-   The `feedme` file was writable by the `ollie` user.
-   The file was automatically executed by a cron job.
-   The cron job executed the file with root privileges.

This meant that I could modify the contents of `feedme` as the `ollie`
user, while the modified file would subsequently be executed with root
privileges.

I took advantage of this misconfiguration to execute a reverse-shell
payload through the automatically executed file.

After the cron job executed the modified file, I successfully obtained a
shell with root privileges.

With root access, I navigated through the system and retrieved the
**root flag**, successfully completing the challenge.

## 8. Key Takeaways

-   **Port Enumeration:** Performing a full port scan with Nmap can
    reveal services running on non-standard ports that may otherwise go
    unnoticed.
-   **Directory Enumeration:** Tools such as Dirsearch can uncover
    exposed directories and files containing useful application or
    database information.
-   **Vulnerability Research:** Identifying the web application's name
    and version helps narrow down potential security vulnerabilities.
-   **SQL Injection:** SQL injection can lead to consequences beyond
    database exposure, including server-side command execution when the
    application and database configuration permit it.
-   **Reverse Shells:** Remote command execution can provide an initial
    foothold on a target system.
-   **Credential Reuse:** Credentials discovered through one service may
    be useful for accessing other accounts.
-   **Linux Privilege Escalation:** Writable files executed
    automatically by privileged processes can introduce serious security
    vulnerabilities.

## Conclusion

The Ollie challenge demonstrated how a web application vulnerability can
lead to initial system access and how improper file permissions combined
with a root-level cron job can result in complete system compromise.

Starting with basic enumeration, I identified an exposed service that
provided credentials, discovered a vulnerable phpIPAM application,
exploited SQL injection to obtain remote command execution, and gained
an initial shell.

Finally, I moved to the `ollie` account and identified a writable file
executed by a root-level cron job, which allowed me to escalate
privileges and retrieve the root flag.

**Challenge completed successfully!**
