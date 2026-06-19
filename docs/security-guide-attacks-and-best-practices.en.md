# Information Security: Types of Attacks, Defenses, and Best Practices

This guide complements the Avaliação Formadora IV report and serves as a reference on the main categories of cyberattacks, how to defend against each of them, and the best practices recommended when designing and building secure systems and applications.

> **Note:** this document is for educational and defensive purposes. The examples cited are generic and widely known from any introductory security material, intended only to illustrate concepts — there is no functional exploit code or operational attack instructions here.

## Table of Contents

1. [Malware](#1-malware)
2. [Phishing and Social Engineering](#2-phishing-and-social-engineering)
3. [Network Attacks](#3-network-attacks)
4. [Denial of Service (DoS/DDoS)](#4-denial-of-service-dosddos)
5. [Web Application Attacks](#5-web-application-attacks)
6. [Credential-Based Attacks](#6-credential-based-attacks)
7. [Vulnerability Exploitation and Supply Chain Attacks](#7-vulnerability-exploitation-and-supply-chain-attacks)
8. [Insider Threats](#8-insider-threats)
9. [Advanced Persistent Threats (APT)](#9-advanced-persistent-threats-apt)
10. [General Best Practices for Building Secure Systems](#10-general-best-practices-for-building-secure-systems)
11. [References](#references)

---

## 1. Malware

Malware (malicious software) is any program created to damage, spy on, or gain unauthorized access to a system.

- **Viruses** — code that attaches itself to legitimate files and replicates when the file is executed, potentially corrupting or destroying data.
- **Worms** — spread automatically across networks without needing a host file, exploiting vulnerabilities to replicate.
- **Trojans** — disguise themselves as legitimate programs to trick the user into installing them, opening an entry point for the attacker.
- **Ransomware** — encrypts the victim's files and demands a ransom payment to restore access.
- **Spyware** — collects information about the victim (passwords, browsing habits, personal data) without their knowledge.
- **Adware** — displays unwanted advertising and, in more serious cases, tracks user behavior.
- **Rootkits** — hide deep within the operating system to maintain persistent access and make detection harder.

**How to protect yourself:**
- Keep antivirus/EDR updated on all devices.
- Apply operating system and application updates regularly (patch management).
- Restrict permissions for installing and running unauthorized programs.
- Maintain regular, tested offline backups (essential against ransomware).
- Avoid running files from untrusted sources or unsolicited attachments.

## 2. Phishing and Social Engineering

Attacks that exploit human trust or error, rather than technical flaws, to obtain credentials, data, or system access.

- **Phishing** — fraudulent emails or messages posing as a trusted source to trick the victim into clicking malicious links or providing sensitive data.
- **Spear phishing** — a targeted version of phishing, personalized for a specific person or organization, usually after research on the victim.
- **Vishing and smishing** — variations of phishing carried out via voice call (vishing) or SMS (smishing).
- **Pretexting** — the attacker creates a false story (pretext) to convince the victim to provide information or perform an action.
- **Baiting** — using "bait" (such as a "lost" USB drive) to lure the victim into compromising their own system.

**How to protect yourself:**
- Periodic training and awareness for users on fraud signals (excessive urgency, language errors, suspicious senders, shortened links).
- Verifying sender and domain before clicking links or opening attachments.
- Multi-factor authentication (MFA), which reduces impact even if a password is stolen.
- Email filters and corporate anti-phishing solutions.
- Clear verification policies for sensitive requests (e.g., confirming through another channel before financial transfers).

## 3. Network Attacks

- **Man-in-the-Middle (MITM)** — the attacker positions themselves between two communicating parties, intercepting or altering exchanged data without either party noticing.
- **DNS spoofing / ARP spoofing** — manipulation of DNS responses or ARP tables to redirect the victim's traffic to a destination controlled by the attacker.
- **Packet sniffing** — capturing unencrypted network traffic to extract sensitive information.

**How to protect yourself:**
- Mandatory use of HTTPS/TLS for all communications.
- Certificate pinning in sensitive mobile apps (e.g., financial apps).
- Avoiding untrusted public Wi-Fi networks for sensitive transactions, or using a VPN.
- Network segmentation and monitoring of anomalous traffic.
- Disabling outdated and insecure protocols (e.g., plain HTTP, Telnet).

## 4. Denial of Service (DoS/DDoS)

Attacks aimed at making a system, service, or network unavailable by overwhelming it with traffic or requests — in the case of DDoS (Distributed Denial of Service), originating from multiple sources simultaneously, often through networks of compromised devices (botnets).

**How to protect yourself:**
- Using DDoS mitigation services and CDNs with built-in protection.
- Rate limiting and CAPTCHAs on critical endpoints.
- Scalable, redundant architecture (auto scaling, load balancing).
- Continuous traffic monitoring to quickly identify anomalous spikes.
- Well-defined incident response and business continuity plans.

## 5. Web Application Attacks

- **SQL Injection** — inserting malicious SQL commands into unvalidated input fields, potentially exposing or manipulating the entire database (classic teaching example: a login field that accepts a condition that is always literally true due to lack of validation).
- **Cross-Site Scripting (XSS)** — injecting malicious scripts into pages viewed by other users, potentially stealing sessions or cookies.
- **Cross-Site Request Forgery (CSRF)** — tricks an authenticated victim's browser into performing an unwanted action on another site without their consent.
- **Command Injection** — executing arbitrary commands on the server's operating system through unvalidated input.
- **Path Traversal** — manipulating file paths to access directories or files outside the folder allowed by the application.
- **Server-Side Request Forgery (SSRF)** — forces the server to make requests to internal or unauthorized destinations.

**How to protect yourself:**
- Using parameterized queries (prepared statements) — never concatenate user input directly into SQL commands.
- Validating and sanitizing all user input, both on the front end and back end.
- Proper output escaping/encoding (essential against XSS).
- Anti-CSRF tokens in forms and sensitive operations.
- Principle of least privilege for database accounts and server processes.
- Automated security testing (SAST/DAST) integrated into the CI/CD pipeline.
- Following the OWASP Top 10 as a minimum review baseline.

## 6. Credential-Based Attacks

- **Brute force** — systematic attempts to guess passwords by testing multiple combinations.
- **Credential stuffing** — using credential lists leaked from other services, exploiting password reuse by users.
- **Password spraying** — trying a few common passwords against many different accounts, avoiding lockouts from excessive attempts on a single account.

**How to protect yourself:**
- Multi-factor authentication (MFA) on all relevant accounts.
- Strong password policy, combined with progressive lockout after failed attempts.
- Monitoring suspicious logins (unusual geolocation, multiple attempts).
- Checking for leaked credentials (e.g., integration with known breach databases).
- Using password managers and discouraging password reuse across services.

## 7. Vulnerability Exploitation and Supply Chain Attacks

- **Exploits and zero-day vulnerabilities** — exploitation of security flaws that are still unknown or have no available fix from the vendor.
- **Privilege escalation** — a technique used after limited initial access to obtain higher permissions on the system.
- **Supply chain attacks** — compromising libraries, dependencies, or software vendors to distribute malicious code indirectly.

**How to protect yourself:**
- Continuous patch and security update management.
- Inventory and audit of third-party dependencies (SBOM — Software Bill of Materials).
- Verifying the integrity and provenance of packages/libraries before adopting them.
- Privilege segmentation and service accounts with minimum necessary permissions.
- Continuous monitoring of known vulnerabilities (CVE) in project dependencies.

## 8. Insider Threats

Risks originating from people with legitimate access to the system — employees, former employees, vendors, or partners — who, intentionally or accidentally, compromise information security.

**How to protect yourself:**
- Role-based access control (RBAC) and periodic permission reviews.
- Immediate access revocation when employees leave.
- Monitoring and auditing actions on critical systems.
- Segregation of duties for sensitive operations (no single person should hold total control in isolation).
- Organizational security culture and confidential reporting channels.

## 9. Advanced Persistent Threats (APT)

Sophisticated attack campaigns, typically conducted by well-funded groups, that combine multiple techniques (targeted phishing, custom malware, vulnerability exploitation) to gain prolonged, stealthy access to a network for the purpose of long-term espionage or sabotage.

**How to protect yourself:**
- Defense in depth (multiple layers of protection, not just the perimeter).
- Network segmentation to limit lateral movement in case of compromise.
- Behavioral anomaly detection (EDR/XDR, SIEM).
- Regularly tested incident response plans (simulations/tabletop exercises).
- Threat intelligence to track known tactics and indicators of compromise.

## 10. General Best Practices for Building Secure Systems

Regardless of the specific type of threat, a set of practices significantly reduces the attack surface of any system:

- **Privacy/Security by design** — think about security and privacy from the system's conception, not as a later step.
- **Principle of least privilege** — users, processes, and services should have only the minimum permissions necessary for their function.
- **Defense in depth** — combine multiple layers of protection (network, application, data, monitoring), so that the failure of one layer doesn't compromise the entire system.
- **Rigorous input validation** — never trust data coming from the client; validate type, format, and size at every layer.
- **Strong authentication and MFA** — whenever possible, require multiple authentication factors, especially for sensitive operations.
- **Encryption in transit and at rest** — using TLS for communication and encrypting sensitive stored data (e.g., payment data tokenization).
- **Secure session management** — tokens with appropriate expiration, invalidation on logout, and protection against session fixation/theft.
- **Patch and dependency management** — regularly update libraries, frameworks, and operating systems, monitoring known vulnerabilities.
- **Logging and continuous monitoring** — record relevant security events and review logs to quickly identify anomalous behavior.
- **Regular, tested backups** — ensure backup copies exist, are isolated from the main network, and can actually be restored.
- **Security testing throughout the development cycle** — code review, SAST/DAST, and penetration testing before deploying systems to production.
- **Incident response plan** — have defined processes to identify, contain, communicate, and remediate security incidents quickly.
- **Legal and regulatory compliance** — align security practices with LGPD and other applicable regulations, with a data protection officer and processes for handling data subject requests.
- **Security culture** — continuously train development teams and end users, since a large share of incidents still stem from human error.

## References

- OWASP Foundation. *OWASP Top 10*. Available at: https://owasp.org
- NIST. *Cybersecurity Framework (CSF)*. Available at: https://www.nist.gov/cyberframework
- CERT.br. *Cartilha de Segurança para Internet*. Available at: https://cartilha.cert.br
- ABNT NBR ISO/IEC 27001:2022 and ABNT NBR ISO/IEC 27002:2022 — Information security management systems.
- BRAZIL. Law No. 13,709/2018 — General Data Protection Law (LGPD).
