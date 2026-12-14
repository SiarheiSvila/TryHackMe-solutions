# TryHackMe: Valley

Room: https://tryhackme.com/room/valleype

## 1. Enumeration

Scan all ports, detect service versions and OS:

```bash
nmap -p- -sV -O $TARGET
```

Brute-force web directories:

```bash
gobuster dir -u http://$TARGET -w /usr/share/wordlists/dirb/common.txt
```

## 2. Web Discovery

### `/static/00`

```
http://$TARGET/static/00
```

Dev notes from `valleyDev`:

- add wedding photo examples
- redo the editing on #4
- remove `/dev1243224123123`
- check for SIEM alerts

### `/pricing/note.txt`

```
http://$TARGET/pricing/note.txt
```

> J,
> Please stop leaving notes randomly on the website
> -RP

### `/dev1243224123123/`

```
http://$TARGET/dev1243224123123/index.html
```

Returns a login page. Credentials found in the page source:

```
siemDev:california
```

### `/dev1243224123123/devNotes37370.txt`

```
http://$TARGET/dev1243224123123/devNotes37370.txt
```

Dev notes for the FTP server:

- stop reusing credentials
- check for any vulnerabilities
- stay up to date on patching
- change FTP port to normal port

The notes (and the filename) point to FTP running on a non-standard port: **37370**.

## 3. FTP

Connect to the FTP server on the non-standard port and download the packet captures:

```bash
ftp $TARGET 37370
ftp> mget *.pcapng
```

## 4. Packet Analysis (Wireshark)

**`siemFTP.pcapng`** - FTP credentials:

```
anonymous:anonymous
```

**`siemHTTP2.pcapng`** - `POST /index.html` contains HTTP credentials:

```
valleyDev:ph0t0s1234
```

## 5. Initial Access (SSH)

The `valleyDev` credentials were reused for SSH:

```bash
ssh valleyDev@$TARGET
```

> Note: the IP differs from the earlier steps because the machine was restarted.

The first flag (user flag) is in the home directory.

## 6. Lateral Movement

A `valleyAuthenticator` executable was found on the machine. It is packed with UPX, so unpack it first:

```bash
upx -d valleyAuthenticator
```

Then extract readable strings:

```bash
strings valleyAuthenticator
```

The username and password are stored encoded in the binary. After decoding:

```
valley:liberty123
```

## 7. Privilege Escalation

The `valleyAdmin` group runs a cron job that uses a local installation of the Python `base64` library. Since that library file is writable, modify its code to run a payload. When the cron job next runs, it executes the modified code with elevated privileges, which gives access to the second flag (root flag).

## Summary

| Step | Technique | Result |
|------|-----------|--------|
| Enumeration | nmap, gobuster | Hidden directories, FTP on port 37370 |
| Web | Dev notes, source inspection | Leaked paths and credentials |
| FTP | Anonymous login | `.pcapng` captures |
| Wireshark | Cleartext credentials | `valleyDev:ph0t0s1234` |
| SSH | Credential reuse | User shell, flag 1 |
| Reverse engineering | UPX unpack + `strings` | `valley:liberty123` |
| Cron abuse | Writable `base64` library | Flag 2 |
