# Network Security Threats: Types, Impacts, Detection, and Prevention

**Internship:** Oasis Infobyte – Security Analyst Internship (OIBSIP)  
**Intern:** Naol Mesfin  
**Topic:** Network Security Threats Research  
**Date:** December 2026

## 1. Introduction

Network security is the practice of protecting computer networks, connected devices, and transmitted information from unauthorized access, misuse, modification, and disruption.

As organizations increasingly depend on computer networks and internet-based services, network security threats have become an important concern. Attackers may exploit software vulnerabilities, weak authentication, insecure network configurations, or human error to compromise systems.

Understanding common network security threats helps security analysts identify suspicious activities, assess potential risks, and recommend appropriate protective measures.

This report examines common network security threats, their methods, potential impacts, detection approaches, and prevention techniques.

## 2. Common Network Security Threats

### 2.1 Malware

Malware refers to malicious software designed to damage systems, steal information, disrupt operations, or gain unauthorized access.

Common forms include:

- **Viruses:** Malicious programs that attach themselves to legitimate files and spread when those files are executed.
- **Worms:** Malware that can spread between systems without requiring direct user interaction.
- **Trojans:** Malicious programs disguised as legitimate software.
- **Ransomware:** Malware that encrypts or otherwise makes data unavailable and demands payment.
- **Spyware:** Software designed to secretly collect information about users or their activities.

**Potential impact:** Data theft, financial losses, system disruption, unauthorized access, and loss of important information.

**Detection and prevention:**
- Use updated antivirus and endpoint protection software.
- Keep operating systems and applications patched.
- Avoid downloading files from untrusted sources.
- Monitor unusual system and network activity.
- Maintain regular offline or otherwise protected backups.

### 2.2 Phishing and Social Engineering

Phishing is a social engineering technique in which attackers impersonate trusted individuals or organizations to trick users into revealing sensitive information or performing unsafe actions.

Common examples include fraudulent emails, fake login pages, malicious attachments, and deceptive links.

**Potential impact:** Credential theft, unauthorized account access, malware infection, and exposure of confidential information.

**Detection and prevention:**
- Verify unexpected messages and website addresses.
- Avoid opening suspicious attachments and links.
- Use multi-factor authentication (MFA).
- Provide cybersecurity awareness training.
- Implement email filtering and protective DNS services.

### 2.3 Denial-of-Service and Distributed Denial-of-Service

A Denial-of-Service (DoS) attack attempts to make a network service or system unavailable by overwhelming its resources or exploiting weaknesses.

A Distributed Denial-of-Service (DDoS) attack uses multiple systems to generate unwanted traffic toward a target.

Examples include SYN floods, UDP floods, and HTTP floods.

**Potential impact:** Network congestion, service interruption, financial losses, and reduced availability of online services.

**Detection and prevention:**
- Monitor unusual traffic volumes and connection patterns.
- Apply rate limiting and traffic filtering.
- Use firewalls and intrusion prevention systems.
- Deploy suitable DDoS protection services.
- Establish incident response and recovery procedures.

### 2.4 Man-in-the-Middle Attacks

A Man-in-the-Middle (MitM) attack occurs when an attacker intercepts communication between two parties without their knowledge.

The attacker may monitor, redirect, or modify communication.

Examples include attacks involving insecure public Wi-Fi networks, compromised routers, and fraudulent network access points.

**Potential impact:** Exposure of credentials, interception of sensitive information, and manipulation of transmitted data.

**Detection and prevention:**
- Use HTTPS and properly configured TLS.
- Avoid connecting to untrusted wireless networks.
- Verify digital certificates.
- Use secure VPN connections where appropriate.
- Protect network devices and wireless access points.

### 2.5 DNS Spoofing and DNS Cache Poisoning

The Domain Name System (DNS) translates human-readable domain names into IP addresses.

DNS spoofing occurs when false DNS information is introduced to redirect users to incorrect or malicious destinations. DNS cache poisoning is one method of manipulating cached DNS records.

**Potential impact:** Users may be redirected to fraudulent websites, exposed to malware, or tricked into submitting sensitive information.

**Detection and prevention:**
- Use trusted DNS resolvers.
- Implement DNS Security Extensions (DNSSEC) where supported.
- Monitor unusual DNS responses and configuration changes.
- Protect DNS administration accounts using MFA.
- Restrict unauthorized changes to DNS infrastructure.

### 2.6 IP and MAC Address Spoofing

Spoofing occurs when an attacker falsifies identifying information to impersonate another device or network entity.

- **IP spoofing:** Manipulating the source IP address in network packets.
- **MAC spoofing:** Changing a device's reported MAC address to imitate another network interface.

**Potential impact:** Unauthorized access attempts, bypassing weak network controls, misleading logs, and facilitating other attacks.

**Detection and prevention:**
- Monitor unusual address changes and duplicate IP assignments.
- Apply network access controls.
- Use appropriate switch security features.
- Apply ingress and egress filtering.
- Maintain accurate network inventories.

### 2.7 Password and Credential Attacks

Credential attacks attempt to obtain or misuse authentication information to access protected systems.

Common methods include password guessing, brute-force attempts, credential stuffing, and password spraying.

**Potential impact:** Account compromise, unauthorized access to network resources, data theft, and privilege escalation.

**Detection and prevention:**
- Enforce strong and unique passwords.
- Enable multi-factor authentication.
- Apply account lockout or rate-limiting policies where appropriate.
- Monitor repeated failed login attempts.
- Restrict unnecessary administrative privileges.

## 3. Summary of Network Security Threats

| Threat | Main target | Possible impact |
|---|---|---|
| Malware | Devices and systems | Data theft and disruption |
| Phishing | Users and credentials | Account compromise |
| DoS/DDoS | Network services | Service unavailability |
| Man-in-the-Middle | Network communication | Data interception |
| DNS spoofing | DNS resolution | Malicious redirection |
| IP/MAC spoofing | Network identity | Impersonation |
| Credential attacks | User accounts | Unauthorized access |

## 4. Network Security Monitoring and Detection

Network security monitoring helps administrators identify suspicious communication, unusual traffic patterns, and possible attacks.

Several tools can support this process:

### 4.1 Nmap

Nmap is a network discovery and security auditing tool used to identify active hosts, open ports, and running services.

Security analysts can use Nmap to identify exposed services and investigate unnecessary open ports.

### 4.2 Wireshark

Wireshark is a packet analysis tool that captures and examines network traffic.

It helps analysts investigate:
- DNS queries and responses.
- TCP connection behavior.
- HTTP requests.
- TLS handshakes.
- Unusual communication patterns.

### 4.3 Firewalls

Firewalls control network traffic according to configured security rules.

They can restrict unauthorized incoming connections, allow approved services, and help reduce unnecessary network exposure.

### 4.4 Intrusion Detection and Prevention Systems

An Intrusion Detection System (IDS) monitors network or system activity for suspicious behavior and generates alerts.

An Intrusion Prevention System (IPS) can additionally take preventive action against detected threats, depending on its configuration.

### 4.5 Centralized Logging and Monitoring

Centralized logging helps security teams collect and correlate information from different devices and services.

Security analysts can use logs to investigate suspicious events, identify repeated authentication failures, and understand possible attack patterns.

## 5. Recommended Network Security Best Practices

Organizations should adopt multiple layers of security rather than depending on a single protective mechanism.

Recommended practices include:

1. **Regular updates:** Keep operating systems, applications, and network devices updated.
2. **Firewall configuration:** Restrict unnecessary incoming and outgoing network traffic.
3. **Strong authentication:** Use strong passwords and multi-factor authentication.
4. **Network segmentation:** Separate systems and user groups to limit unauthorized access and reduce the spread of incidents.
5. **Continuous monitoring:** Monitor network traffic, authentication events, and system logs.
6. **Data backups:** Maintain regular and protected backups.
7. **Security awareness:** Train users to recognize phishing and other social engineering techniques.
8. **Access control:** Apply the principle of least privilege.
9. **Incident response:** Establish procedures for detecting, reporting, investigating, and recovering from security incidents.
10. **Periodic security assessments:** Review network configurations and exposed services regularly.

## 6. Relationship to Practical Security Analysis

The concepts discussed in this report are relevant to practical network security activities.

The Nmap scanning exercise demonstrates how security analysts can identify exposed ports and running services.

The UFW firewall exercise demonstrates how host-based firewall policies can restrict incoming network connections and reduce unnecessary exposure.

The Wireshark traffic analysis exercise demonstrates how packet inspection can help analysts understand DNS, TCP, HTTP, and TLS communication.

Together, these activities illustrate three important aspects of network defense: network discovery, traffic control, and traffic analysis.

## 7. Conclusion

Network security threats can affect the confidentiality, integrity, and availability of information and network resources.

Threats such as malware, phishing, DoS/DDoS, Man-in-the-Middle attacks, DNS spoofing, address spoofing, and credential attacks can cause significant damage to individuals and organizations.

Effective network defense requires a combination of preventive measures, continuous monitoring, secure configurations, user awareness, and incident response.

Through this research, I developed a better understanding of common network security threats and the security practices used to detect, prevent, and mitigate them.

## 8. References

1. Canadian Centre for Cyber Security. *An Introduction to the Cyber Threat Environment.*  
   https://www.cyber.gc.ca/en/guidance/introduction-cyber-threat-environment

2. Canadian Centre for Cyber Security. *Domain Name System (DNS) Tampering.*  
   https://www.cyber.gc.ca/en/guidance/domain-name-system-dns-tampering-itsap40021

3. Canadian Centre for Cyber Security. *Distributed Denial-of-Service Attacks: Prevention and Preparation.*  
   https://www.cyber.gc.ca/en/guidance/distributed-denial-service-attacks-prevention-and-preparation-itsap80110

4. CISA, NSA, FBI, and MS-ISAC. *Phishing Guidance: Stopping the Attack Cycle at Phase One.*  
   https://www.ic3.gov/CSA/2023/231018.pdf

5. National Cyber Security Centre (UK). *Phishing Attacks: Defending Your Organisation.*  
   https://www.ncsc.gov.uk/guidance/phishing

6. OWASP Foundation. *Denial of Service Cheat Sheet.*  
   https://cheatsheetseries.owasp.org/cheatsheets/Denial_of_Service_Cheat_Sheet.html

---

**Ethical Considerations:** This report is based on cybersecurity research and defensive security practices. It does not involve unauthorized access, exploitation, or attacks against third-party systems.
