# 🛡️ Enterprise SOC & Active Defense Simulation

## Project Overview

Designed and implemented a distributed Enterprise Security Operations Center (SOC) lab to simulate real-world cyberattacks and incident response across Windows and Linux environments. The infrastructure leveraged a Zero-Trust mesh VPN using Tailscale, enabling geographically separated virtual machines to communicate as a single enterprise network. The project focused on offensive security, centralized monitoring, threat detection, and automated incident response using Wazuh.

## Architecture

The lab consisted of the following systems:

* **Ubuntu Server** – Wazuh Manager (SIEM/XDR)
* **Windows Server 2019** – Domain services and RDP target
* **Metasploitable 3 / CentOS** – Vulnerable Linux target
* **Kali Linux** – Red Team attack workstation

All machines were securely connected through a Tailscale mesh VPN, creating a unified enterprise subnet.

## Technology Stack

* **SIEM/XDR:** Wazuh Manager, Wazuh Agents
* **Operating Systems:** Ubuntu Server, Windows Server 2019, CentOS/Metasploitable 3, Kali Linux
* **Offensive Security:** Metasploit Framework, Nmap, Hydra
* **Networking:** Tailscale (Zero-Trust VPN)
* **Automation:** Bash, PowerShell, Wazuh Active Response

## Attack Simulation

### Reconnaissance

Performed network enumeration using Nmap to identify:

* Open ports
* Running services
* Operating system fingerprints
* Network exposure

### Exploitation

Used the Metasploit Framework to exploit intentionally vulnerable services hosted on the Linux target, demonstrating post-exploitation workflows and attack validation.

### Credential Attacks

Simulated brute-force attacks against SSH and RDP services using Hydra with controlled password dictionaries to generate authentication events for SOC analysis.

## Security Monitoring

Configured Wazuh agents on Windows and Linux endpoints to forward:

* Windows Event Logs
* Sysmon telemetry
* Linux authentication logs
* System events
* Security alerts

Centralized all telemetry within the Wazuh Manager for investigation and correlation.

## Detection Engineering

Created and tuned Wazuh detection rules to identify:

* SSH brute-force attacks
* RDP brute-force attempts
* Port scanning activity
* Authentication failures
* Suspicious network behavior

Reduced false positives by customizing rule thresholds and alert conditions.

## Active Defense Automation

Implemented Wazuh Active Response to automatically mitigate attacks.

When five consecutive failed SSH or RDP login attempts were detected from the same IP address, Wazuh automatically executed firewall actions to temporarily block the attacker's IP address using:

* iptables (Linux)
* Windows Defender Firewall (Windows)

The block remained active for ten minutes before normal connectivity was restored.

## Skills Demonstrated

* Security Operations Center (SOC)
* SIEM Deployment and Administration
* Endpoint Detection and Response (EDR/XDR)
* Threat Detection Engineering
* Log Analysis
* Network Security Monitoring
* Active Response Automation
* Incident Response
* Linux Administration
* Windows Server Administration
* Bash Scripting
* PowerShell
* Network Enumeration
* Vulnerability Assessment
* Offensive Security
* Zero-Trust Networking

## Key Outcomes

* Built a distributed SOC environment simulating an enterprise network.
* Conducted end-to-end attack simulations from reconnaissance through exploitation.
* Centralized endpoint telemetry using Wazuh SIEM.
* Developed custom detection rules for common attack techniques.
* Automated incident response by dynamically blocking malicious IP addresses.
* Gained hands-on experience with enterprise SOC workflows, detection engineering, and Active Defense principles.
