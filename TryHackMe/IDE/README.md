# IDE

> **Room name:** IDE  
> **Platform:** TryHackMe  
> **Category:** Enumeration, Web Exploitation, Linux Privilege Escalation  
> **Difficulty:** Not recorded  
> **Status:** Draft — verify the marked details before publishing

## 1. Overview

This writeup documents a CTF machine where the initial enumeration exposed anonymous FTP access, SSH, and two HTTP services. The web service on port `62337` was identified as Codiad `2.8.4`. The path to root involved recovering information from an FTP-accessible file, exploiting the vulnerable Codiad instance to obtain a `www-data` shell, finding a user credential in shell history, and abusing a sudo permission to restart the `vsftpd` service after modifying its systemd unit file.

All steps below are based on the notes recorded during the challenge. Commands, credentials, flags, and some paths were not included in those notes, so they are not fabricated here.

## 2. Enumeration

### 2.1 Initial port scan

An Nmap service/version scan was run first:

```bash
nmap -A <TARGET_IP>
```

The scan identified:

- FTP with anonymous login permitted.
- SSH.
- HTTP on port `80`.

A full TCP port scan was then performed:

```bash
nmap -p- <TARGET_IP>
```

This revealed an additional web service on port `62337`.

> **To verify:** Add the exact Nmap output, discovered service versions, and any relevant scan options if you retained them.

### 2.2 Web enumeration

Both HTTP services were opened in a browser:

- **Port 80:** Displayed an Ubuntu default page.
- **Port 62337:** Displayed a login page identified as Codiad `2.8.4`.

Directory enumeration was performed against both ports using Dirsearch. The scan against port `80` did not reveal useful paths. The scan against port `62337` returned multiple paths, but no additional finding was identified from the results at that stage.

> **To verify:** Add the exact Dirsearch commands and any paths that later became relevant. Avoid publishing large, unfiltered scan output.

## 3. FTP Enumeration and Credential Discovery

Anonymous FTP login was available. The initial directory listing appeared empty. After navigating to the parent directory and listing hidden files, a file named `-` was discovered and downloaded for inspection.

Reviewing the downloaded file indicated that the password for the account `john` had been reset. Based on this clue, common passwords were tested for the account, and the password `password` was accepted.

> **Publishing note:** Confirm that the room permits disclosure of recovered credentials. If not, replace the password with `[REDACTED]` in the public version.
>
> **To verify:** Record the FTP commands used to connect, navigate, list hidden files, and download the file. Also confirm the exact file location and contents before publishing them.

## 4. Initial Access — Codiad 2.8.4

The Codiad version identified on port `62337` was researched, leading to the following public exploit repository:

- [Codiad Remote Code Execution Exploit — WangYihang](https://github.com/WangYihang/Codiad-Remote-Code-Execute-Exploit)

The exploit was used against the Codiad instance and resulted in command execution as the web server account, `www-data`.

The user flag file was located under `/home/drac`, but the `www-data` account could not read it directly. The flag value is intentionally omitted.

> **To verify:** Add the exact exploit invocation, required parameters, target URL, and evidence confirming the resulting `www-data` access. Only use the exploit in the authorized CTF environment.

## 5. Lateral Movement — `www-data` to `drac`

After obtaining the initial shell, the system was inspected for locally available information that could help access the `drac` account. The `.bash_history` file contained a password that allowed authentication as `drac`.

After switching to the `drac` account, the user flag file was accessible. The flag value is intentionally omitted.

**Credential handling:** The recovered password is intentionally not reproduced in this draft. Do not publish reusable or unrelated credentials. If the room explicitly permits sharing the challenge credential, decide whether to include it after reviewing the platform's disclosure rules.

> **To verify:** Confirm the path of the `.bash_history` file, how it was accessed, the authentication method used to become `drac`, and the exact command used to read the user flag. The flag value is intentionally not included in this writeup.

## 6. Privilege Escalation — `drac` to `root`

The sudo permissions available to `drac` were checked:

```bash
sudo -l
```

The output included this permission:

```text
(ALL : ALL) NOPASSWD: /usr/sbin/service vsftpd restart
```

This allowed `drac` to restart the `vsftpd` service through sudo without entering a password. The service's systemd unit file was then inspected. According to the challenge notes, `drac` had write permission on that file.

The unit file was modified to include a reverse-shell command. Because the systemd unit definition had changed, the systemd manager was asked to reload its unit configuration:

```bash
systemctl daemon-reload
```

The permitted service restart was then executed:

```bash
sudo /usr/sbin/service vsftpd restart
```

This caused the modified service definition to be applied and resulted in a root shell. The root flag file was located under `/root`. The flag value is intentionally omitted.

> **To verify carefully:** Add the exact unit-file path, ownership and permission evidence, the specific unit-file change, the listener setup, and the observed result. The current notes do not contain these details. Confirm that the service restart actually executed the modified unit and that the resulting shell had UID 0 before describing the path as verified.

## 7. Key Takeaways

- Anonymous FTP access can expose files outside the initially visible directory; inspect directory contents and permissions carefully.
- Version identification can guide vulnerability research, but findings should be validated against the target service.
- A vulnerable web application can provide an initial foothold under a low-privilege service account.
- Shell history files may expose sensitive information and should be protected with appropriate permissions and operational hygiene.
- A sudo rule that permits restarting a service can become dangerous when the service's unit file is writable by the permitted user.
- Systemd unit files and service-management permissions should be restricted to trusted administrators.

## 8. Tools and References

| Tool / Resource | Purpose |
|---|---|
| Nmap | Port and service enumeration |
| Dirsearch | Web path enumeration |
| FTP client | Anonymous FTP access and file retrieval |
| Codiad RCE exploit repository | Research and exploitation of the identified Codiad version |
| `sudo -l` | Reviewing permitted sudo commands |
| systemd / `service` | Understanding and testing service restart permissions |

### External reference

- [Codiad Remote Code Execute Exploit — GitHub](https://github.com/WangYihang/Codiad-Remote-Code-Execute-Exploit)

## 9. Completion

The IDE room was completed after obtaining access as `www-data`, moving to the `drac` account, and escalating privileges to root through the service-management misconfiguration described above. Flag values are not included in this repository.

---

*This writeup is for educational purposes and documents activity performed in an authorized CTF environment. Verify the room's spoiler and disclosure rules before publishing credentials, flags, or exploit details.*
