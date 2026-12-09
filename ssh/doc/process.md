# SSH Service Enumeration in a Lab

## Lab setup

The Kali machine and the Metasploitable target are connected to the same LAN using bridged network adapters. Each machine should have its own IP address on that network. Bridged mode places each VM on the LAN; it does not guarantee that the machines can reach one another, so verify their addresses and network connectivity first.

Kali IP address:

![Kali IP address](../images/IP%20Kali.png)

## Discover the target

Use Nmap host discovery to identify the Metasploitable VM on the lab network. Only scan networks and systems you are authorized to assess.

![Nmap host discovery](../images/HostDiscovery.png)

The target IP shown in the lab:

![Metasploitable IP address](../images/metaIP.png)

## Check for SSH

Scan the target's SSH port to check whether the service is reachable and identify the SSH version Nmap reports. In this scan, TCP port 22 is open and Nmap identifies SSH as the service.

![Nmap SSH scan result](../images/scanResult.png)

An open port indicates that a service is listening; it does not by itself prove that the service is vulnerable or that a login will succeed.

## Verify SSH credentials with Metasploit

Start Metasploit with `msfconsole`, then find and select the SSH login scanner:

```text
search type:auxiliary ssh_login
use auxiliary/scanner/ssh/ssh_login
info
show options
```

The search result number can vary between Metasploit versions, so select the module by its full path rather than assuming it is result `4`.

Set the target and the lab credentials. Use `RHOSTS` for the target address and `PASSWORD` for the password option:

```text
set RHOSTS <target-ip>
set USERNAME <lab-username>
set PASSWORD <lab-password>
run
```

The module checks the supplied credentials against SSH. If authentication succeeds, it can open an SSH command-shell session. This is an authenticated SSH session, not a reverse shell, and the session has only the permissions of the account used to log in. It does not automatically provide root or sudo access.

![Metasploit SSH login options](../images/options.png)

![Metasploit SSH login results](../images/session.png)

![Successful SSH session](../images/success.png)

## Review the logs

Review the Metasploitable VM's authentication and SSH logs to see whether the login was recorded. Depending on the system's logging configuration, entries may include the login result, account name, and source IP address of the Kali machine. Logs are useful for both monitoring and incident investigation.

![SSH log](../images/log.png)

## Nmap scan output

The following is the scan output captured during this lab. Nmap reports TCP port 22 as open and identifies the SSH service; operating-system guesses and service-version detection are estimates and may not be exact.

```text
# Nmap 7.991 scan initiated Wed Dec  9 01:13:33 2026 as: /usr/lib/nmap/nmap --privileged -A -T4 -p 22 -oA scan -vvv 10.10.35.129
Nmap scan report for 10.10.35.129
Host is up, received arp-response (0.0012s latency).
Scanned at 2026-12-09 01:13:33 EST for 2s

PORT   STATE SERVICE REASON         VERSION
22/tcp open  ssh     syn-ack ttl 64 OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
| ssh-hostkey:
|   1024 60:0f:cf:e1:c0:5f:6a:74:d6:90:24:fa:c4:d5:6c:cd (DSA)
|   2048 56:56:24:0f:21:1d:de:a7:2b:ae:61:b1:24:3d:e8:f3 (RSA)
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Device type: general purpose
Running: Linux 2.6.X
OS details: Linux 2.6.9 - 2.6.33
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

# Nmap done at Wed Dec  9 01:13:35 2026 -- 1 IP address (1 host up) scanned in 2.58 seconds
```
