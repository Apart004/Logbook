









# December 26, 2026
Focus: TryHackMe — Mobile Spyware Case Study (Pegasus)

-What I did (TryHackMe): Completed the mobile spyware triage scenario on TryHackMe, identifying NSO Group's Pegasus spyware. Reviewed how zero-click exploits (such as iMessage attachment parser vulnerabilities like FORCEDENTRY) achieve initial access and privilege escalation without user interaction to harvest call logs, SMS messages, audio, and device location.
-Takeaway (TryHackMe): Zero-click mobile exploits bypass user-awareness training entirely—defending against them requires rapid OS patching, hardened lockdown modes, and network-level anomaly monitoring rather than relying solely on phishing detection.

-Daily Outcome: Completed Pegasus zero-click spyware scenario in THM Malware module. Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, and LeetCode tracks on hold.

# December 25, 2026
Focus: TryHackMe — Malware Case Studies & MITRE ATT&CK Mapping

-What I did (TryHackMe): Analyzed real-world malware case studies on TryHackMe, mapping RedLine Stealer (keylogger/infostealer), QakBot (modular C2 RAT and ransomware loader), and Agent Tesla (keylogging, screenshot capture, and credential exfiltration) to their respective MITRE ATT&CK tactics (TA0002 Execution, TA0006 Credential Access, TA0010 Exfiltration, TA0011 Command and Control).
-Takeaway (TryHackMe): Mapping malware families to MITRE ATT&CK tactics shifts L1 analysis beyond static signatures—allowing defenders to recognize multi-stage behavior (e.g., phishing loaders turning into C2 beacons and credential theft) and contain incidents earlier in the kill chain.

-Daily Outcome: Completed RedLine Stealer, QakBot, and Agent Tesla case studies in THM Malware module. Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, and LeetCode tracks on hold.

# December 24, 2026
Focus: TryHackMe — Malware Categories (Adware & Data Stealer)

-What I did (TryHackMe): Continued the Malware Categories task on TryHackMe, completing scenario-based triage questions distinguishing Adware (unwanted background pop-ups without data theft or encryption) from Data Stealers (silent harvesting and exfiltration of sensitive internal documents).
-Takeaway (TryHackMe): Differentiating low-impact noise (adware) from high-severity exfiltration threats (data stealers) is critical for L1 prioritization—unauthorized outbound data transfers require immediate containment and credential rotation.

-Daily Outcome: Completed Adware and Data Stealer scenario questions in THM Malware Categories task. Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, and LeetCode tracks on hold.

# December 23, 2026
Focus: TryHackMe — Malware Categories & Scenario Triage

-What I did (TryHackMe): Studied core malware categories on TryHackMe—including Adware, Spyware, Ransomware, Wipers, C2 malware, Data Stealers, Keyloggers, and Cryptominers—mapping each to its primary purpose, host/network indicators, and real-world examples (e.g., WannaCry, Lumma Stealer, Emotet, Coinhive). Completed scenario-based triage questions identifying Cryptominers via sustained CPU spikes and Ransomware via file encryption and extortion notes.
-Takeaway (TryHackMe): Recognizing behavioral indicators (e.g., sustained high CPU usage, unexpected outbound C2 beaconing, mass file modification/encryption) lets L1 analysts classify malware families rapidly before full reverse engineering begins.

-Daily Outcome: Completed Malware Categories task and scenario questions on THM. Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, and LeetCode tracks on hold.

# December 22, 2026
Focus: TryHackMe — Wireless Networking & Security (Evil Twin)

-What I did (TryHackMe): Continued the Wireless Networking & Security room on TryHackMe, analyzing rogue access point vectors including Evil Twin attacks. Reviewed how attackers clone legitimate SSIDs to lure client devices into connecting, enabling Man-in-the-Middle (MitM) traffic interception and captive portal credential harvesting.
-Takeaway (TryHackMe): SSIDs alone provide zero trust or authenticity—defending against Evil Twin attacks requires strong mutual authentication (e.g., WPA3-Enterprise / 802.1X), Wireless Intrusion Prevention Systems (WIPS), and VPN usage on untrusted public networks.

-Daily Outcome: Completed Evil Twin attack scenario in THM Wireless Networking & Security room. Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, and LeetCode tracks on hold.

# December 21, 2026
Focus: TryHackMe — Wireless Networking & Security Kickoff

-What I did (TryHackMe): Started a new TryHackMe room covering wireless networking and security fundamentals. Reviewed the core learning objectives: RF communication basics, key wireless protocols (Wi-Fi, Bluetooth, NFC, RFID), common wireless attack vectors, and baseline defensive hardening measures.
-Takeaway (TryHackMe): Unlike wired networks constrained by physical ports, wireless technologies broadcast over shared radio frequencies—making strong encryption, authentication, and physical/RF boundary monitoring essential to prevent interception and unauthorized access.

-Daily Outcome: Kicked off THM Wireless Networking & Security room. Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, and LeetCode tracks on hold.

# December 20, 2026
Focus: TryHackMe — Spear-Phishing & Credential Harvesting Lab

-What I did (TryHackMe): Completed a practical spear-phishing lab on TryHackMe using the Social-Engineer Toolkit (SET) and Rainloop. Set up a custom HTML credential harvester on port 80 mapped to a typosquatted domain (tryacounting.thm), spoofed an internal sender alias (support@tryaccounting.thm), and crafted a password-expiration pretext targeting bob@tryaccounting.thm to capture POSTed credentials.
-Takeaway (TryHackMe): Email spoofing paired with convincing OSINT-backed pretexts and typosquatted domains easily bypasses human scrutiny—making SPF/DKIM/DMARC enforcement, phishing-resistant MFA, and strict sender verification critical defensive controls.

-Daily Outcome: Completed THM spear-phishing credential harvesting exercise. Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, and LeetCode tracks on hold.
# December 19, 2026
* Completed **Phishing & Social Engineering Fundamentals (Campaign Lifecycle, Metrics & Executive Reporting)** on TryHackMe, covering the 5-stage simulation workflow (Planning & Scoping through Reporting & Debriefing) and benchmarked risk metrics (`High risk` credential entry, `Attachment Detonation Rate`, `Focused security awareness training`). Appended to [`tracks/tryhackme.md`](../tracks/tryhackme.md#phishing--social-engineering-fundamentals--tryhackme-writeup)[cite: 1].
* Note ongoing/paused tracks: Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, Codelivly SOC Path, and LeetCode tracks on hold[cite: 1].


# December 18, 2026
* Continued **Phishing & Social Engineering Fundamentals** on TryHackMe (completed technical manipulation task covering URL masking, homograph attacks, `Typosquatting`, SMTP spoofing defenses `DKIM, DMARC, SPF`, login cloning, `.docm` macros, and GoPhish/EvilNginx/SET tooling). Appended to [`tracks/tryhackme.md`](../tracks/tryhackme.md#phishing--social-engineering-fundamentals--tryhackme-writeup)[cite: 1].
* Note ongoing/paused tracks: Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, Codelivly SOC Path, and LeetCode tracks on hold[cite: 1].

# December 16, 2026
* Continued **Phishing & Social Engineering Fundamentals** on TryHackMe (completed psychological principles & cognitive biases task mapping `Urgency`, `Authority`, `Curiosity`, and `Fear` scenarios). Appended to [`tracks/tryhackme.md`](../tracks/tryhackme.md#phishing--social-engineering-fundamentals--tryhackme-writeup)[cite: 1].
* Note ongoing/paused tracks: Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, Codelivly SOC Path, and LeetCode tracks on hold[cite: 1].

# December 15, 2026
* Started **Phishing & Social Engineering Fundamentals** on TryHackMe (completed introductory task covering email, smishing, and vishing channels alongside `Phishing`, `Spear Phishing`, and `Whaling` targeting tiers). Logged in [`tracks/tryhackme.md`](../tracks/tryhackme.md#phishing--social-engineering-fundamentals--tryhackme-writeup).
* Note ongoing/paused tracks: Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, Codelivly SOC Path, and LeetCode tracks on hold[cite: 1].

# December 14, 2026
* Completed **Metasploit Framework Fundamentals (Session Management & Post-Exploitation Bridges — 100%)** on TryHackMe, covering `background` (`CTRL+Z`), `sessions`, `sessions -i <id>`, `sessions -k 2` vs. `-K`, and routing `post/` modules via `SESSION` IDs[cite: 1]. Appended to [`tracks/tryhackme.md`](../tracks/tryhackme.md#metasploit-framework-fundamentals--tryhackme-writeup)[cite: 1].
* Note ongoing/paused tracks: Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, Codelivly SOC Path, and LeetCode tracks on hold[cite: 1].

# December 13, 2026
* Continued **Metasploit Framework Fundamentals** on TryHackMe (completed payload reset & execution questions covering `unset PAYLOAD`, `exploit`, and the `-z` session backgrounding flag)[cite: 1]. Appended to [`tracks/tryhackme.md`](../tracks/tryhackme.md#metasploit-framework-fundamentals--tryhackme-writeup)[cite: 1].
* Note ongoing/paused tracks: Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, Codelivly SOC Path, and LeetCode tracks on hold[cite: 1].

# December 12, 2026
* Continued **Metasploit Framework Fundamentals** on TryHackMe (completed module configuration and execution task covering `RHOSTS`/`RPORT`/`LHOST`/`LPORT`, local `set`/`unset` vs. global `setg`/`unsetg`, `show payloads`, `check`, and `exploit -z`). Appended to [`tracks/tryhackme.md`](../tracks/tryhackme.md#metasploit-framework-fundamentals--tryhackme-writeup)[cite: 1].
* Note ongoing/paused tracks: Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, Codelivly SOC Path, and LeetCode tracks on hold[cite: 1].

# December 11, 2026
* Continued **Metasploit Framework Fundamentals** on TryHackMe (completed `msfconsole` navigation, filtered module searching with `type:exploit`, 7-tier exploit rankings, `info` inspection, and `back` context switching). Appended to [`tracks/tryhackme.md`](../tracks/tryhackme.md#metasploit-framework-fundamentals--tryhackme-writeup)[cite: 1].
* Note ongoing/paused tracks: Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, Codelivly SOC Path, and LeetCode tracks on hold[cite: 1].

# December 10, 2026
* Continued **Metasploit Framework Fundamentals** on TryHackMe (completed payload architecture & naming questions verifying `Singles` self-contained delivery and the `/` staged path separator)[cite: 1]. Appended to [`tracks/tryhackme.md`](../tracks/tryhackme.md#metasploit-framework-fundamentals--tryhackme-writeup)[cite: 1].
* Note ongoing/paused tracks: Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, Codelivly SOC Path, and LeetCode tracks on hold[cite: 1].

# December 8, 2026
* Completed **Vulnerability Assessment & Scanning (Best Practices & Operational Hygiene — 100%)** on TryHackMe, wrapping up phased scanning workflows, credentialed visibility, feed updates, manual false-positive verification, and baseline report comparisons[cite: 1]. Appended to [`tracks/tryhackme.md`](../tracks/tryhackme.md#vulnerability-assessment--scanning-fundamentals--tryhackme-writeup)[cite: 1].
* Note ongoing/paused tracks: Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, Codelivly SOC Path, and LeetCode tracks on hold[cite: 1].

# December 7, 2026
* Completed **Vulnerability Assessment & Scanning (OpenVAS / Greenbone Security Assistant)** on TryHackMe, analyzing the `MyTarget` scan report (`Ubuntu 24.04`) across the Results and CVEs tabs (`phpinfo()` exposure `5.3`, Anonymous FTP `CVE-1999-0497`). Appended to [`tracks/tryhackme.md`](../tracks/tryhackme.md#vulnerability-assessment--scanning-fundamentals--tryhackme-writeup).
* Note ongoing/paused tracks: Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, Codelivly SOC Path, and LeetCode tracks on hold.

# December 6, 2026
* Completed **Vulnerability Assessment & Scanning (Web Server Vulnerability Scanning with Nikto)** on TryHackMe, scanning `http://MACHINE_IP:8080` to uncover `Apache/2.4.58` banner disclosure, missing `HttpOnly` cookie flags, `/static/` directory indexing, and an RFI vector in `/info.php?file=`. Appended to [`tracks/tryhackme.md`](../tracks/tryhackme.md#vulnerability-assessment--scanning-fundamentals--tryhackme-writeup)[cite: 2].
* Note ongoing/paused tracks: Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, Codelivly SOC Path, and LeetCode tracks on hold[cite: 2].

# December 5, 2026
* Completed **Vulnerability Assessment & Scanning (Practical Nmap Scanning & NSE Vulnerability Detection)** on TryHackMe, enumerating open services (`vsftpd 3.0.5`, `OpenSSH 9.6p1`, `WebSockify`, `VNC`, `Apache 2.4.58`) and confirming anonymous FTP access (`FTP code 230`) via `--script=ftp-anon`. Appended to [`tracks/tryhackme.md`](../tracks/tryhackme.md#vulnerability-assessment--scanning-fundamentals--tryhackme-writeup)[cite: 2].
* Note ongoing/paused tracks: Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, Codelivly SOC Path, and LeetCode tracks on hold[cite: 2].

# December 4, 2026
* Completed **Vulnerability Assessment & Scanning (Core Terminology — CVSS Scale, Misconfigurations vs. Software Flaws & Scanner Types)** on TryHackMe. Logged in [`tracks/tryhackme.md`](../tracks/tryhackme.md#vulnerability-assessment--scanning-fundamentals--tryhackme-writeup)[cite: 2].
* Note ongoing/paused tracks: Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, Codelivly SOC Path, and LeetCode tracks on hold[cite: 2].

# December 3, 2026
* Completed **Vulnerability Databases (Exploit-Focused Databases — ExploitDB & `CVE-2025-59342` PoC Metadata Triage)** on TryHackMe. Appended to [`tracks/tryhackme.md`](../tracks/tryhackme.md#vulnerability-databases--standardization--tryhackme-writeup)[cite: 2].
* Note ongoing/paused tracks: Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, Codelivly SOC Path, and LeetCode tracks on hold[cite: 2].

# December 2, 2026
* Completed **Vulnerability Databases (National Vulnerability Database — NVD Enrichment, `CVE-2025-67501` Walkthrough & `CVE-2021-44228` CVSS Triage)** on TryHackMe. Appended to [`tracks/tryhackme.md`](../tracks/tryhackme.md#vulnerability-databases--standardization--tryhackme-writeup)[cite: 2].
* Note ongoing/paused tracks: Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, Codelivly SOC Path, and LeetCode tracks on hold[cite: 2].



 December 1, 2026


* Completed **Vulnerability Databases (Standardized Building Blocks — CVE, CVSS, CPE, CWE, CNA & Severity vs. Risk)** on TryHackMe. Logged in [`tracks/tryhackme.md`](../tracks/tryhackme.md#vulnerability-databases--standardization--tryhackme-writeup)[cite: 2].
* Note ongoing/paused tracks: Manual Wazuh SOC Lab rebuild ongoing; SentinelX, GATE CSE, Codelivly SOC Path, and LeetCode tracks on hold[cite: 2].