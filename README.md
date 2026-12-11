# TryHackMe CTF Writeups

A collection of my hands-on cybersecurity lab notes and Capture The Flag (CTF) writeups. This repository documents the approaches, tools, observations, and lessons from the challenges I complete.

The writeups are based on my own lab notes. Where an original note did not contain enough information to reproduce a step, I have marked it as **To verify** rather than filling in details that were not recorded.

## Writeups

| Challenge | Main topics | Writeup |
|---|---|---|
| Poster | PostgreSQL enumeration, command execution, SSH, Linux privilege escalation | [Poster](TryHackMe/Poster/README.md) |
| Injectics | Web enumeration, SQL injection, Twig SSTI | [Injectics](TryHackMe/Injectics/README.md) |
| Ollie | Directory enumeration, phpIPAM, SQL injection, command execution, privilege escalation | [Ollie](TryHackMe/Ollie/README.md) |
| Oday | Web enumeration, SSH key discovery, Shellshock, Linux privilege escalation | [Oday](TryHackMe/Oday/README.md) |
| IDE | Anonymous FTP, Codiad 2.8.4, remote code execution, credential discovery, systemd/service privilege escalation | [IDE](TryHackMe/IDE/README.md) |

## Tools and techniques documented

- Nmap
- Dirsearch
- FTP
- Caido
- PostgreSQL client (`psql`)
- Metasploit Framework
- LinPEAS
- SSH
- Browser developer tools / page source
- Twig template injection testing
- Codiad vulnerability research
- Linux service and systemd permission analysis

Tools and techniques will be added as I complete more rooms.

## Writeup structure

Each challenge writeup aims to include:

1. Challenge overview
2. Enumeration and information gathering
3. Vulnerability analysis
4. Exploitation / solution approach
5. Privilege escalation, where applicable
6. Key takeaways
7. Items that need verification

## Disclaimer

These notes are for education and skill development. All testing described here should be performed only in the corresponding authorized CTF room or another environment where you have explicit permission.

Some challenge details, credentials, flag values, and target addresses may be temporary or sensitive to the lab. Flag values are intentionally not included; other sensitive details are omitted or generalized where appropriate. Follow the platform's rules before publishing flags or complete solutions.
