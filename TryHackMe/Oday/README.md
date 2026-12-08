# Oday

## Challenge overview

This challenge involved a web server with a small number of exposed paths. Enumeration led to an SSH private key and a CGI endpoint. Further investigation identified a Shellshock vulnerability, which was used to obtain an initial shell. The final stage involved Linux kernel privilege-escalation research.

- **Platform:** TryHackMe
- **Challenge:** Oday
- **Topics:** Web enumeration, SSH key discovery, CGI, Shellshock, Linux privilege escalation
- **Difficulty:** Not recorded in the original notes
- **Target:** Use the IP address assigned by your active room session

## 1. Initial enumeration

I began with an Nmap scan:

```bash
nmap -A <TARGET_IP>
```

The original notes report two open ports: 20 and 80. The service details and complete scan output were not included in the export.

I opened the website and found a page showing a person named Ryan, a photograph, and social-media links. The home page did not reveal an obvious path forward.

## 2. Directory enumeration

I used Dirsearch to identify additional paths:

```bash
dirsearch -u http://<TARGET_IP>
```

Three notable paths were discovered:

| Path | Observation |
|---|---|
| `/secret` | Displayed a turtle image |
| `/cgi-bin/test.cgi` | Displayed a simple “Hello World” response |
| `/backup` | Exposed an SSH RSA private key |

The private key suggested that SSH access might be possible, but a username and, potentially, a key passphrase were still needed.

## 3. Identifying Shellshock

The CGI endpoint did not initially reveal useful information. I considered the server's older software environment and researched vulnerabilities associated with CGI and Bash.

This led me to Shellshock, a vulnerability affecting certain Bash versions when processing specially crafted environment variables.

I used the Nmap HTTP Shellshock script to test the CGI endpoint:

```bash
nmap <TARGET_IP> -p 80 \
  --script=http-shellshock \
  --script-args uri=/cgi-bin/admin.cgi
```

The original notes report that the test indicated a Shellshock vulnerability.

**To verify:** The endpoint discovered during enumeration was `/cgi-bin/test.cgi`, while the recorded Nmap test used `/cgi-bin/admin.cgi`. Confirm which endpoint was actually vulnerable and include the relevant Nmap output.

## 4. Initial command execution

I referred to the HackTricks Shellshock documentation while investigating the issue.

The original notes contain this attempted payload:

```text
() { :; } : echo; Content-Type: text/html; echo; /bin/cat /betc/passwd;
```

The notes also include a URL appended to the same line. The path `/betc/passwd` appears to contain a transcription error, and the complete HTTP request format was not preserved in the export. I have therefore retained the recorded text as a note rather than presenting it as a verified working command.

The original notes report that exploitation resulted in command execution and that a reverse shell provided access as `www-data`.

## 5. Retrieving the user flag

After obtaining the `www-data` shell, I found the user flag at:

```text
/home/ryan/user.txt
```

## 6. Linux privilege escalation

I then attempted common local privilege-escalation checks, including:

```bash
sudo -l
```

The original notes say that these checks did not reveal an obvious path.

I continued investigating the older Ubuntu environment and identified a kernel vulnerability that could allow privilege escalation. The notes report that exploiting this issue provided root access, after which I retrieved:

```text
/root/root.txt
```

**To verify:** The exported notes do not identify the kernel version, vulnerability identifier, exploit source, or exact steps used. Add these details from your lab session before publishing the privilege-escalation section as a reproducible walkthrough.

## 7. Key takeaways

- Directory enumeration can reveal exposed backup files and CGI endpoints.
- Private keys should be treated as sensitive even when found in a lab.
- Legacy CGI and Bash configurations can introduce serious security risks.
- A successful remote command execution vulnerability may provide an initial low-privilege shell.
- Kernel version and configuration checks can be important during Linux privilege-escalation assessment.

## Details to verify

- Add the full Nmap output and identify the service on port 20.
- Confirm whether `/cgi-bin/test.cgi` or `/cgi-bin/admin.cgi` was vulnerable.
- Verify the Shellshock request format and correct the apparent `/betc/passwd` transcription error using your original evidence.
- Record the exact kernel version and CVE or vulnerability identifier used for privilege escalation.
- Add redacted screenshots of the exposed key, vulnerability confirmation, initial shell, and privilege-escalation result.
