# Task 1 – Basic Network Scanning with Nmap

## Internship Details

- Organization: Oasis Infobyte
- Role: Security Analyst Intern
- Difficulty Level: Beginner

## Objective

To identify open ports, running services and operating system information on a local virtual machine and analyse potential security risks.

## What is Nmap?

Nmap (Network Mapper) is an open-source network discovery and security assessment tool used to identify active hosts, open ports, network services and operating system information.

## Tools Used

- Kali Linux
- Oracle VirtualBox
- Nmap 7.98
- GitHub

## Installation and Verification

Nmap was already installed in Kali Linux. Its installation and version were verified using the terminal.

## Methodology

1. Verified Nmap installation.
2. Performed a basic network scan.
3. Performed service version detection.
4. Performed operating system detection.
5. Analysed the results.
6. Documented findings and security recommendations.

## Scan Results

| Scan Type | Findings |
|---|---|
| Basic Scan | 1000 TCP ports closed |
| Service Version Scan | No services detected |
| OS Detection Scan | Inconclusive |
| Host Status | Active |

## Security Analysis

No open ports were identified within the scanned TCP port set. This indicates limited observed network service exposure. However, further security assessments are required to evaluate overall system security.

## Importance of Network Scanning

- Identifies exposed network services.
- Supports vulnerability management.
- Helps reduce the attack surface.
- Supports security audits and risk assessments.
- Helps verify security controls.

## Ethical Guidelines

All testing was performed exclusively on my local virtual machine for educational purposes. Network scanning must only be conducted on systems with proper authorization.

## Learning Outcomes

- Understanding network scanning fundamentals.
- Identifying port states and service exposure.
- Understanding operating system detection limitations.
- Performing basic security risk analysis.
- Preparing professional security documentation.

## Project Files

- nmap_scan_results.txt
- screenshots/
- README.md

## Conclusion

This project provided hands-on experience in basic network security assessment using Nmap. It also helped develop security analysis, risk identification and documentation skills.
