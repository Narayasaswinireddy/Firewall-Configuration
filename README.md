# Firewall-Configuration
Configuration and testing of Windows Defender Firewall rules to block inbound Telnet traffic on TCP port 23, understand network traffic filtering, and restore the original firewall configuration.

# Task 4 – Setup and Use a Firewall

## Objective
To configure and test basic firewall rules to control incoming network traffic using Windows Defender Firewall.

## Tools Used
- Windows Defender Firewall with Advanced Security
- Windows PowerShell
- Windows OS

## Steps Performed
1. Opened Windows Defender Firewall using `wf.msc`.
2. Examined existing inbound firewall rules.
3. Created a new inbound rule named Block Telnet Port 23.
4. Configured the rule to block incoming TCP traffic on port 23.
5. Applied the rule to Domain, Private and Public profiles.
6. Tested connectivity using PowerShell.
7. Observed an unsuccessful TCP connection to port 23.
8. Removed the test firewall rule to restore the original configuration.

## Testing Command

`Test-NetConnection -ComputerName 127.0.0.1 -Port 23`

## Observations
- PingSucceeded: True
- TcpTestSucceeded: False
- The TCP connection to port 23 was unsuccessful.
- The test alone does not establish whether the firewall or the absence of a listening service caused the connection failure.

## Why Block Telnet?
Telnet uses TCP port 23 and transmits data without encryption. Blocking unnecessary Telnet traffic reduces security risks.

## How a Firewall Filters Traffic
A firewall monitors incoming and outgoing network traffic and allows or blocks connections based on configured rules, protocols, ports and network profiles.

## Conclusion
Successfully configured, inspected and removed a Windows Firewall rule and performed a basic connectivity test. This task helped develop an understanding of firewall management and network traffic filtering.
