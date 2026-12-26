

















# December 26, 2026
Focus: Malware Fundamentals — Mobile Spyware & Zero-Click Exploits (Pegasus)

-What I did: Completed the mobile spyware triage scenario on TryHackMe, identifying NSO Group's Pegasus spyware. Reviewed how zero-click exploits (such as iMessage attachment parser vulnerabilities like FORCEDENTRY) achieve initial access and privilege escalation without user interaction to harvest call logs, SMS messages, audio, and device location.
-Takeaway: Zero-click mobile exploits bypass user-awareness training entirely—defending against them requires rapid OS patching, hardened lockdown modes, and network-level anomaly monitoring rather than relying solely on phishing detection.





# December 25, 2026
Focus: Malware Fundamentals — Real-World Case Studies (RedLine, QakBot, Agent Tesla)

-What I did: Analyzed real-world malware case studies on TryHackMe, mapping RedLine Stealer (keylogger/infostealer), QakBot (modular C2 RAT and ransomware loader), and Agent Tesla (keylogging, screenshot capture, and credential exfiltration) to their respective MITRE ATT&CK tactics (TA0002 Execution, TA0006 Credential Access, TA0010 Exfiltration, TA0011 Command and Control).
-Takeaway: Mapping malware families to MITRE ATT&CK tactics shifts L1 analysis beyond static signatures—allowing defenders to recognize multi-stage behavior (e.g., phishing loaders turning into C2 beacons and credential theft) and contain incidents earlier in the kill chain.

# December 24, 2026
Focus: Malware Fundamentals — Adware & Data Stealer Triage

-What I did: Continued the Malware Categories task on TryHackMe, completing scenario-based triage questions distinguishing Adware (unwanted background pop-ups without data theft or encryption) from Data Stealers (silent harvesting and exfiltration of sensitive internal documents).
-Takeaway: Differentiating low-impact noise (adware) from high-severity exfiltration threats (data stealers) is critical for L1 prioritization—unauthorized outbound data transfers require immediate containment and credential rotation.

# December 23, 2026
Focus: Malware Fundamentals — Malware Categories & Incident Scenarios

-What I did: Studied core malware categories on TryHackMe—including Adware, Spyware, Ransomware, Wipers, C2 malware, Data Stealers, Keyloggers, and Cryptominers—mapping each to its primary purpose, host/network indicators, and real-world examples (e.g., WannaCry, Lumma Stealer, Emotet, Coinhive). Completed scenario-based triage questions identifying Cryptominers via sustained CPU spikes and Ransomware via file encryption and extortion notes.
-Takeaway: Recognizing behavioral indicators (e.g., sustained high CPU usage, unexpected outbound C2 beaconing, mass file modification/encryption) lets L1 analysts classify malware families rapidly before full reverse engineering begins.

# December 22, 2026
Focus: Wireless Networking & Security — Evil Twin Attacks

-What I did: Continued the Wireless Networking & Security room on TryHackMe, analyzing rogue access point vectors including Evil Twin attacks. Reviewed how attackers clone legitimate SSIDs to lure client devices into connecting, enabling Man-in-the-Middle (MitM) traffic interception and captive portal credential harvesting.
-Takeaway: SSIDs alone provide zero trust or authenticity—defending against Evil Twin attacks requires strong mutual authentication (e.g., WPA3-Enterprise / 802.1X), Wireless Intrusion Prevention Systems (WIPS), and VPN usage on untrusted public networks.

# December 21, 2026
Focus: Wireless Networking & Security Fundamentals (Room Kickoff)

-What I did: Started a new TryHackMe room covering wireless networking and security fundamentals. Reviewed the core learning objectives: RF communication basics, key wireless protocols (Wi-Fi, Bluetooth, NFC, RFID), common wireless attack vectors, and baseline defensive hardening measures.
-Takeaway: Unlike wired networks constrained by physical ports, wireless technologies broadcast over shared radio frequencies—making strong encryption, authentication, and physical/RF boundary monitoring essential to prevent interception and unauthorized access.

# December 20, 2026
Focus: Phishing & Social Engineering — Spear-Phishing Credential Harvester (SET)

-What I did: Completed a practical spear-phishing lab on TryHackMe using the Social-Engineer Toolkit (SET) and Rainloop. Set up a custom HTML credential harvester on port 80 mapped to a typosquatted domain (tryacounting.thm), spoofed an internal sender alias (support@tryaccounting.thm), and crafted a password-expiration pretext targeting bob@tryaccounting.thm to capture POSTed credentials.
-Takeaway: Email spoofing paired with convincing OSINT-backed pretexts and typosquatted domains easily bypasses human scrutiny—making SPF/DKIM/DMARC enforcement, phishing-resistant MFA, and strict sender verification critical defensive controls.

### Task: Phishing Campaign Lifecycle, Metrics & Executive Reporting
> Your campaign shows a credential entry rate of 6%. According to the benchmarks, what risk level does this represent?  
> Which metric measures the percentage of users who open an attachment?  
> A client has a click rate of 10%. Which single recommendation from the table would you give them?

Mapped the end-to-end five-stage phishing simulation lifecycle—ensuring exercises stay legal, ethical, and actionable for decision-makers:
- **1. Planning & Scoping:** Define mission objectives, target user groups, rules of engagement, legal sign-off, emergency contacts, and an explicit kill switch.
- **2. Reconnaissance:** Restrict research strictly to public OSINT (company sites, press releases, LinkedIn, news) and document all sources.
- **3. Scenario & Payload Development:** Build harmless, learning-focused lures (tracking links, simulated credential pages, benign attachments)—never live malware or real credential capture.
- **4. Exploitation & Post-Exploitation:** Execute campaigns in controlled/staggered waves using lab-safe tooling (e.g., GoPhish) while monitoring real-time clicks, submissions, and reports.
- **5. Reporting & Debriefing:** Translate raw metrics into anonymized, prioritized recommendations:
  - **Open Rate** (~50–65% typical) → Targeted refresher training
  - **Click Rate** (8–14% acceptable; >14% high risk) → `Focused security awareness training`
  - **Credential Entry Rate** (<2% low; 2–5% moderate; >5% **`High risk`**) → Phishing site identification training, MFA implementation
  - **Attachment Detonation Rate** (>5–7% suggests risk) → Safe attachment handling education, sandbox detonation
  - **Reporting Rate (24h)** (>40% strong; 30–40% average; <30% low) → Reporting awareness campaign

**Answers:** `High risk` | `Attachment Detonation Rate` | `Focused security awareness training`

---

### Key Takeaways / Hardening
- A phishing simulation only creates value when anonymized raw metrics (click rates, credential entries, attachment detonations, 24h reporting rates) are mapped to clear risk benchmarks and concrete technical/human remediations (MFA, sandboxing, SPF/DKIM/DMARC, and targeted training).


### Task: Technical Manipulation & Phishing Delivery Mechanisms
> Which technique relies on users making a typo?  
> Which three security measures help organisations defend against email spoofing? *(Alphabetical order, separated by commas)*

Reviewed the technical mechanisms behind phishing campaigns—from domain spoofing and header forgery to credential harvesting and macro-enabled payload delivery:
- **URL & Domain Manipulation:** Contrasted **URL masking** (disguising malicious targets behind trusted hyperlink text), **homograph attacks** (visual character swaps like `0` for `o` or Cyrillic/Unicode lookalikes), **typosquatting** (registering lookalike domains reliant on user typing errors, e.g., `tryhacme.com`), and URL shorteners.
- **Email Spoofing & Authentication Defenses:** Because SMTP lacks built-in sender authentication, attackers forge `From` headers, spoof mobile display names, and alter `Reply-To`/`Return-Path` routing—defended through **DKIM** (DomainKeys Identified Mail), **DMARC** (Domain-based Message Authentication, Reporting, and Conformance), and **SPF** (Sender Policy Framework).
- **Credential Harvesting & Delivery:** Analyzed login cloning portals that capture credentials before redirecting victims to the legitimate site, macro-enabled `.docm` VBA payloads triggered via `"Enable Content"` prompts, and core offensive/simulation tooling (**GoPhish**, **EvilNginx** for MFA-bypassing reverse-proxy token capture, and **Social Engineering Toolkit / SET**).

**Answers:** `Typosquatting` | `DKIM, DMARC, SPF`

---

### Key Takeaways / Hardening
- Visually inspecting hyperlinks isn't enough when homograph characters, URL shorteners, and display-name spoofing obscure true destinations; pair strict **SPF, DKIM, and DMARC** enforcement with phishing-resistant MFA (FIDO2/WebAuthn) to defeat reverse-proxy toolkits like EvilNginx.

### Task: Social Engineering Principles & Cognitive Biases in Phishing
> You receive an email stating that a special offer for the new iPhone will expire in 24 hours if you don't act now. Which principle is being used?  
> An executive requests sensitive data via email, emphasising their position within the company. Which principle is being used?  
> You receive a message promising exclusive access to a new product no one else knows about if you click on a link. Which principle is being used?  
> You receive an email claiming that your account credentials were found in a recent data breach. Which principle is being used?

Analyzed the six psychological triggers and three core cognitive biases that attackers weaponize to bypass technical scrutiny during phishing campaigns:
- **Social Engineering Principles:**
  - **Scarcity:** Triggers FOMO and loss aversion through artificial limits (*"limited seats"*, *"last chance"*).
  - **Urgency:** Imposes strict countdowns (*"within 24 hours"*, *"expires soon"*) so speed overrides verification.
  - **Authority:** Leverages executive titles or official departments (IT, HR, Finance) to induce automatic compliance.
  - **Fear:** Weaponizes alarm and threat (*"breach"*, *"suspicious login"*) to provoke panicked remediation clicks.
  - **Curiosity:** Exploits information gaps with vague, exclusive hooks (*"confidential roadmap"*, *"exclusive access"*).
  - **Trust:** Mimics familiar brands, routines, or colleagues to lower baseline skepticism.
- **Cognitive Biases:** **Overconfidence bias** (believing technical expertise grants immunity), **Confirmation bias** (accepting messages that match expected events like a pending bank alert), and **Authority bias** (deferring without question to senior leadership).

**Answers:** `Urgency` | `Authority` | `Curiosity` | `Fear`

---

### Key Takeaways / Hardening
- Effective phishing simulations pair realistic psychological pretexts (such as **Authority** and **Urgency**) with security awareness training that teaches employees to pause on high-emotion triggers and verify requests via secondary, trusted channels.

## Phishing & Social Engineering Fundamentals — TryHackMe Writeup
**Date:** December 15, 2026 | **Path:** Jr Penetration Tester / SOC Level 1 | **Category:** Social Engineering / Penetration Testing

### Summary
Reviewed core phishing mechanics, delivery channels (email, SMS/smishing, voice/vishing, and spoofed web portals), attack scoping tiers (`Phishing`, `Spear Phishing`, and `Whaling`), and how ethical hackers simulate phishing campaigns to measure organizational human-layer susceptibility.

**Tools / Artifacts:** Phishing Simulation Frameworks, Email / SMS / Voice Channels

---

### Task: Phishing Channels & Targeting Tiers (`Phishing`, `Spear Phishing`, `Whaling`)
> What is the primary channel used during a smishing attack?  
> You are a CEO and have just received a phishing email sent only to you. What type of phishing is this?

Examined how social engineering attacks exploit human psychology and urgency rather than technical software flaws across multiple delivery channels and targeting scopes:
- **Delivery Channels:** Standard email, SMS/text messages (**smishing**), voice calls (**vishing**), and spoofed credential-harvesting websites.
- **Targeting Tiers:**
  - **Phishing:** Broad, untargeted "cast a wide net" campaigns using generic lures (account alerts, invoices) for credential or malware wins at scale.
  - **Spear Phishing:** Customized, reconnaissance-backed lures aimed at specific employees or teams (IT, HR, finance) to gain an initial network foothold.
  - **Whaling:** Highly tailored spear phishing aimed directly at C-level executives and senior decision-makers (CEOs, CFOs) capable of authorizing wire transfers, exposing regulated data, or overriding security controls.
- **Penetration Testing Value:** Simulated phishing exercises track open and click-through metrics across departments to pinpoint high-risk workflows and harden human defenses prior to real-world attacks.

**Answers:** `sms` | `Whaling`

---

### Key Takeaways / Hardening
- Executive targets (`Whaling`) require stricter out-of-band verification controls for wire transfers and credential resets, paired with continuous, role-based phishing simulation training to lower click-through rates across high-privilege departments.

### Task: Managing Metasploit Sessions & Post-Exploitation Bridges
> What command do you use to background a Meterpreter session and return to the `msfconsole` prompt?  
> What flag do you use with the `sessions` command to interact with a specific session by ID?  
> You have three active sessions. You need to terminate session 2 without affecting the others. What full command do you use?

Reviewed multi-target session lifecycle management in `msfconsole` across Meterpreter, standard OS command shells, and Metasploit 6.4+ protocol-specific sessions (SMB, MSSQL, MySQL, PostgreSQL):
- **Backgrounding & Listing Sessions:** Used `background` (or `CTRL+Z`) from an active `meterpreter >` or shell prompt to keep the connection alive while returning to `msfconsole`. Ran `sessions` to inspect active IDs, session types, privilege context (`NT AUTHORITY\SYSTEM`), and local-to-remote IP:port pairs, labeling sessions via `sessions -n <name> -i <id>` and assigning unique `LPORT` values across concurrent exploits.
- **Interacting & Terminating:** Re-entered specific sessions using `sessions -i <id>`, terminated individual sessions cleanly with lowercase `sessions -k 2`, and noted that uppercase `sessions -K` terminates all active sessions at once.
- **Post-Exploitation Integration:** Backgrounded Meterpreter sessions serve as reusable transport channels for `post/` modules by setting `SESSION <id>` before executing.

```bash
meterpreter > background
msf6 > sessions
msf6 > sessions -i 1
msf6 > sessions -k 2
```

**Answers:** `background` | `-i` | `sessions -k 2`

---

### Key Takeaways / Hardening
- Never confuse lowercase `sessions -k <id>` (kills a single session) with uppercase `sessions -K` (wipes all active sessions across an engagement), and always assign distinct `LPORT` listener ports when staging multiple simultaneous reverse shells.

### Task: Resetting Payloads & Backgrounding Sessions (`unset PAYLOAD`, `exploit -z`)
> What command would you use to clear a set payload?  
> What command do you use to launch an exploit module?  
> You want to exploit a target but continue working in `msfconsole` immediately after the session opens. What flag do you add to the `exploit` command?

Verified parameter reset and non-blocking session execution workflows in `msfconsole`:
- **Clearing Parameters (`unset PAYLOAD`):** Clears a configured payload (or any individual module/payload parameter) back to its default state without flushing the rest of the datastore (`unset all`).
- **Launching & Backgrounding (`exploit -z`):** Fires the configured exploit module (`exploit`, or its alias `run`) and passes `-z` to immediately send the newly opened Meterpreter or command shell session to the background—keeping you inside the `msfconsole` prompt to launch follow-up modules against additional targets.

```bash
msf6 exploit(windows/smb/ms17_010_eternalblue) > unset PAYLOAD
msf6 exploit(windows/smb/ms17_010_eternalblue) > exploit -z
```

**Answers:** `unset PAYLOAD` | `exploit` | `-z`

### Task: Configuring Module Options, Payloads & Execution (`set`, `setg`, `exploit`, `check`)
> How would you set the LPORT value to 6666?  
> How would you set the global value for RHOSTS to 10.10.19.23?

Worked through configuring and launching Metasploit modules from `show options` through execution:
- **Core Parameters (`show options`):** Verified the three option sections—Module options (`RHOSTS`, `RPORT`), Payload options (`LHOST`, `LPORT`), and Exploit target (`set TARGET <id>` or `Automatic Target`), alongside `PAYLOAD` and post-exploitation `SESSION` IDs. Every parameter marked `Required: yes` must be populated before running.
- **Local vs. Global Scope (`set` / `unset` vs. `setg` / `unsetg`):** Used `set` for module-specific options (`set LPORT 6666`) that clear when switching contexts (`back` / `use`), and `setg` for persistent session-wide targets (`setg RHOSTS 10.10.19.23`, `LHOST`) that carry across auxiliary scanners and exploit modules until cleared with `unsetg` or `unset all`.
- **Payload Selection & Safe Execution:** Listed architecture-compatible payloads via `show payloads` and overrode defaults with `set PAYLOAD`. Validated target vulnerability non-destructively with `check` before firing `exploit` (or its alias `run`, plus `exploit -z` to immediately background new sessions).

```bash
msf6 exploit(windows/smb/ms17_010_eternalblue) > setg RHOSTS 10.10.19.23
msf6 exploit(windows/smb/ms17_010_eternalblue) > set LPORT 6666
msf6 exploit(windows/smb/ms17_010_eternalblue) > show options
msf6 exploit(windows/smb/ms17_010_eternalblue) > check
msf6 exploit(windows/smb/ms17_010_eternalblue) > exploit -z
```

**Answers:** `set LPORT 6666` | `setg RHOSTS 10.10.19.23`

---

### Key Takeaways / Hardening
- Pair `setg` for static engagement parameters (`RHOSTS`, `LHOST`) with local `set` for module-specific ports and payloads, always re-checking `show options` (especially `LHOST` on VPN interfaces) and running `check` before launching exploits against sensitive targets.

### Task: Navigating `msfconsole` — Searching, Rankings & Module Inspection
> How would you search for all exploit modules related to Apache?  
> You found an interesting module in your search results listed as index number 3. What command would you use to view detailed information about it?  
> What command would you use to go back from a module's context to the main `msf6 >` prompt?

Practiced navigating `msfconsole` efficiently without memorizing full module paths:
- **Console Ergonomics & Shell Execution:** Standard Linux commands (`whoami`, `ip -br a`) pass directly to the underlying shell, while console logging relies on `spool` instead of bash output redirection (`>`). Built-in `history`, `help <command>`, and Tab completion speed up command and path discovery.
- **Filtered Searching:** Combined keywords with search filters (`type:exploit`, `platform:`, `cve:`, `name:`, plus `-` exclusions) to narrow down over 6,100 modules, using numeric result indices (`use 0`, `info 3`) to select or inspect modules directly and `back` to return to the global `msf6 >` prompt.
- **Exploit Reliability Rankings & `info` Metadata:** Reviewed Metasploit's seven-tier ranking system (`Excellent`, `Great`, `Good`, `Normal`, `Average`, `Low`, `Manual`) and key `info` fields—including `Privileged` (whether successful exploitation grants `SYSTEM`/`root`), `Check supported` (non-destructive vulnerability verification prior to firing payloads), and `Available targets` (using `exploit/windows/smb/ms17_010_eternalblue` / `CVE-2017-0144` as a reference case).

```bash
msf6 > search type:exploit apache
msf6 > info 3
msf6 > back
```

**Answers:** `search type:exploit apache` | `info 3` | `back`

---

### Key Takeaways / Hardening
- Checking `Check supported: Yes` and `Rank` inside `info <index>` before running an exploit avoids crashing unstable production services when a non-destructive check is available.

### Task: Payload Types & Path Naming Conventions (Singles vs. Staged)
> What type of payload is self-contained and does not require a second download?  
> What symbol in a payload's path name indicates it is a staged payload?

Verified Metasploit's payload architecture and module naming rules to distinguish single (inline) payloads from multi-part staged payloads:
- **Singles (`_` separator):** Self-contained payloads delivered in a single package (e.g., `windows/x64/shell_reverse_tcp`)—larger initial size, but higher reliability since no secondary stage download is required.
- **Staged Payloads (`/` separator):** Split into a small initial **stager** that establishes a callback channel and downloads the larger **stage** (e.g., `linux/x86/meterpreter/reverse_tcp`)—smaller initial footprint, but dependent on a stable connection during stage transfer.

**Answers:** `Singles` | `/`

## Metasploit Framework Fundamentals — TryHackMe Writeup
**Date:** December 9, 2026 | **Path:** SOC Level 1 / Jr Penetration Tester | **Category:** Exploitation Frameworks

### Summary
Reviewed Metasploit's core exploitation chain (`Vulnerability` → `Exploit` → `Payload`), its seven modular categories (`Exploits`, `Auxiliary`, `Payloads`, `Post-Exploitation`, `Encoders`, `NOPs`, and `Evasion`), and how to distinguish single (inline) vs. staged payloads from their module path separators.

**Tools / Artifacts:** Metasploit Framework (`msfconsole`)

---

### Task: Core Exploitation Concepts, Module Categories & Payload Naming
> What is the name of the code that takes advantage of a flaw on the target system?  
> What is the name of the code that runs on the target system after a successful exploit?

Before running modules against Stratford Systems' vulnerable Apache server, I mapped out Metasploit's architecture and naming conventions:
- **The Exploit Chain:**
  - **Vulnerability:** Underlying design, coding, or configuration weakness on the target.
  - **Exploit:** Code engineered to target and trigger that specific flaw.
  - **Payload:** Code executed on the target once the exploit succeeds (e.g., spawning a reverse shell or adding an account).
- **Seven Module Categories:** `Exploits` (over 2,600 flaw-triggering modules), `Auxiliary` (scanners, fuzzers, sniffers, and brute-forcers), `Payloads` (nearly 1,700 post-exploitation code modules), `Post` (post-access enumeration, hash dumping, pivoting), `Encoders` (data transformation like `x86/shikata_ga_nai` for bad-character removal—not reliable AV evasion), `NOPs` (`0x90` sled padding for buffer overflows), and `Evasion` (targeted bypasses for controls like Windows Defender or AppLocker).
- **Singles vs. Staged Payloads:**
  - **Singles (`_` separator):** Self-contained inline payloads (e.g., `windows/x64/shell_reverse_tcp`) delivered in one piece—larger footprint, higher reliability.
  - **Stagers & Stages (`/` separator):** Lightweight stager establishes a connection first, then pulls down the larger stage (e.g., `linux/x86/meterpreter/reverse_tcp`)—smaller initial footprint, requires a stable link.

**Answers:** `Exploit` | `Payload`

---

### Key Takeaways / Hardening
- Checking the final separator (`_` vs. `/`) in `<platform>/<architecture>/<payload_type><separator><connection_method>` immediately reveals whether a payload is self-contained (stageless) or requires a multi-stage callback download, and encoders should never be mistaken for modern EDR/AV encryption.

### Task: Vulnerability Scanning Best Practices & Operational Hygiene
> I have understood the best practices for using vulnerability scanning tools.

Wrapped up the **Vulnerability Assessment & Scanning** module by consolidating operational best practices for running safe, accurate, and repeatable scans across production environments:
- **Start Light & Scan Smart:** Begin with non-intrusive discovery probes and schedule resource-intensive scans during off-peak maintenance windows to avoid disrupting production services.
- **Match Tooling to Scope:** Pair specialized tools to each assessment layer—`Nmap` for network/service discovery, `Nikto` for web server configuration checks, and `OpenVAS` for deep host- and CVE-level vulnerability analysis.
- **Credentialed Visibility & Feed Hygiene:** Keep vulnerability feeds and scanner engines updated for newly disclosed CVEs, and run authenticated (credentialed) scans whenever authorized to catch missing local patches and internal misconfigurations.
- **Manual Verification & Baseline Tracking:** Manually validate high-severity findings to filter out false positives, and archive scan reports over time to track remediation progress and detect regressions.

---

### Key Takeaways / Hardening
- Automated vulnerability scanners are noisy and prone to false positives if run blindly; combining lightweight phased discovery, credentialed host checks, manual verification, and longitudinal report comparisons turns raw scan output into reliable risk reduction.

### Task: Comprehensive Vulnerability Scanning with OpenVAS (Greenbone Security Assistant)
> What is the severity number for the vulnerability `phpinfo() Output Reporting (HTTP)`?  
> What is the CVE value associated with `Anonymous FTP Login Reporting`?  
> What is the target Operating System?

Explored **OpenVAS** via the Greenbone Security Assistant web interface (`http://127.0.0.1:9392`), configuring scan targets (`Configuration > Targets`) and scan tasks (`Scans > Tasks`) before reviewing the pre-scanned `MyTarget` report under `Scans > Reports` across both the **Results** and **CVEs** tabs:
- **Host & OS Fingerprinting:** Identified the target host operating system as `Ubuntu 24.04` alongside open network/web ports (`21/tcp`, `8080/tcp`).
- **Results Tab Triage:** Reviewed prioritized vulnerability findings including `phpinfo() Output Reporting (HTTP)` (CVSS severity score `5.3`), anonymous FTP access, missing cookie security flags, and ICMP timestamp disclosure.
- **CVEs Tab Mapping:** Correlated detected misconfigurations directly to published CVE entries, mapping `Anonymous FTP Login Reporting` to `CVE-1999-0497`.

**Answers:** `5.3` | `CVE-1999-0497` | `Ubuntu 24.04`

---

### Key Takeaways / Hardening
- Unlike single-layer tools such as Nmap (network/service discovery) or Nikto (web server configuration checks), **OpenVAS** combines authenticated and unauthenticated host, service, and web checks into a centralized CVE-mapped risk report.
- **Hardening:** Disable anonymous FTP login (`anonymous_enable=NO` in `vsftpd.conf`), remove public `phpinfo()` scripts in production environments, and filter ICMP timestamp requests (`iptables` / host firewall) to prevent OS clock/uptime fingerprinting.


### Task: Web Server Vulnerability Scanning with Nikto
> What is the Apache Server version?  
> Per the Nikto report, which flag is missing from the cookie in the web app?  
> What is the name of the directory with directory listing enabled?  
> What is the parameter vulnerable to RFI?

Executed an unauthenticated web server configuration audit against `http://MACHINE_IP:8080` using **Nikto** (`nikto -h http://MACHINE_IP:8080`), scanning 6,544 checks and isolating 7 web server misconfigurations and exposure points:
- **Server Banner Disclosure:** `Apache/2.4.58 (Ubuntu)` exposed exact version details.
- **Session Cookie Hardening:** `PHPSESSID` lacked the `httponly` flag, leaving session cookies readable via client-side JavaScript (XSS session hijacking risk).
- **Missing Security Headers & Dangerous Methods:** Absent `X-Frame-Options` anti-clickjacking header and enabled `DEBUG` HTTP verb.
- **Sensitive Endpoints & Directory Indexing:** Exposed `/server-status` (`OSVDB-561`), `/info.php` running `phpinfo()` (`OSVDB-3233`), unrestricted directory listing on `/static/` (`OSVDB-3268`), and a potential Remote File Inclusion (RFI) vector via the `file` parameter (`/info.php?file=`).

```bash
nikto -h http://MACHINE_IP:8080
```

```text
+ Server: Apache/2.4.58 (Ubuntu)
+ Cookie PHPSESSID created without the httponly flag
+ The anti-clickjacking X-Frame-Options header is not present.
+ OSVDB-3268: /static/: Directory indexing found.
+ OSVDB-5292: /info.php?file=[http://cirt.net/rfiinc.txt](http://cirt.net/rfiinc.txt)?
```

**Answers:** `2.4.58` | `httponly` | `/static/` (`static`) | `file`

---

### Key Takeaways / Hardening
- **Hardening:** Suppress version banners (`ServerTokens Prod`, `ServerSignature Off`), enforce `HttpOnly` and `Secure` flags on `PHPSESSID`, set `X-Frame-Options: DENY` (or CSP `frame-ancestors`), disable directory indexing (`Options -Indexes`), delete diagnostic `phpinfo()` scripts in production, and strictly allowlist local file paths instead of passing URLs to `file` parameters.

### Task: Practical Nmap Scanning & NSE Vulnerability Detection
> What is the FTP port number on the lab machine?  
> What service is running on port 80 on the lab machine?  
> What is the name of the scripting engine that allows Nmap to run specialised scripts written in Lua to extend its functionality?

Progressed through a structured four-step Nmap enumeration workflow against the lab target (`MACHINE_IP`) to map exposed network services and test for misconfigurations:
- **Host Discovery (`nmap -sn MACHINE_IP`):** Confirmed the target host was online (`Host is up`) without sending port probes.
- **Port & Service Version Enumeration (`nmap -sV MACHINE_IP`):** Identified five open TCP ports and banners—FTP on `21/tcp` (`vsftpd 3.0.5`), SSH on `22/tcp` (`OpenSSH 9.6p1`), HTTP on `80/tcp` (`WebSockify Python/3.12.3`), VNC on `5901/tcp` (protocol `3.8`), and HTTP on `8080/tcp` (`Apache httpd 2.4.58`).
- **Aggressive Scan (`nmap -A MACHINE_IP`):** Combined OS detection, version probing, traceroute, and default NSE scripts—revealing SSH host keys, `AtlasNews` on port `8080` (`PHPSESSID` missing the `HttpOnly` flag), and anonymous FTP access.
- **NSE Vulnerability Check (`nmap --script=ftp-anon -p21 MACHINE_IP`):** Leveraged the **Nmap Scripting Engine (NSE)** (Lua-based automation framework) to confirm `Anonymous FTP login allowed (FTP code 230)` on port `21`.

```bash
nmap -sn MACHINE_IP
nmap -sV MACHINE_IP
nmap -A MACHINE_IP
nmap --script=ftp-anon -p21 MACHINE_IP
```

```text
PORT   STATE SERVICE
21/tcp open  ftp
|_ftp-anon: Anonymous FTP login allowed (FTP code 230)
```

**Answers:** `21` | `WebSockify` | `Nmap Scripting Engine`

---

### Key Takeaways / Hardening
- Escalating scans cleanly from host discovery (`-sn`) to service detection (`-sV`) and targeted NSE scripts (`--script=ftp-anon`) isolates high-risk misconfigurations (unauthenticated FTP, missing `HttpOnly` session cookie flags) without drowning in raw scan noise.
- **Hardening:** Disable anonymous FTP authentication (`anonymous_enable=NO` in `vsftpd.conf`), set the `HttpOnly` flag on `PHPSESSID` session cookies, and restrict management services like VNC (`5901/tcp`) behind firewall ACLs or SSH tunnels.

## Vulnerability Assessment & Scanning Fundamentals — TryHackMe Writeup
**Date:** December 4, 2026 | **Path:** SOC Level 1 | **Category:** Vulnerability Management / Scanning

### Summary
Reviewed foundational vulnerability assessment terminology—distinguishing system misconfigurations from code-level software vulnerabilities, mapping CVEs and `0–10` CVSS severity scores, and contrasting network, web application, and host-based vulnerability scanners alongside standard report outputs.

**Tools / Artifacts:** Network Scanners, Web Application Scanners, Host-Based Scanners, CVE, CVSS

---

### Task: Core Vulnerability Assessment Terminology & Scanner Types
> What is the maximum range for a CVSS score?  
> What is a scanner called that examines devices on a network to identify open ports and running services?

Before running practical vulnerability scans, I mapped out the core terminology and scanner architectures used to identify and report exposure:
- **Core Concepts:**
  - **Vulnerability / Software Vulnerability:** A weakness in system design, configuration, or application logic that allows unauthorized access or unintended behavior requiring vendor patches.
  - **Misconfiguration:** Security gaps caused by insecure defaults, overly permissive access controls, or missing hardening (e.g., weak passwords or exposed services).
  - **CVE & CVSS:** Unique tracking IDs (`CVE`) paired with standardized `0–10` severity scores (`CVSS`) reflecting exploitability and technical impact.
- **Scanner Categories:**
  - **Network Scanner:** Probes networked hosts to enumerate open ports, running services, and external exposure points.
  - **Web Application Scanner:** Inspects the HTTP/HTTPS layer for outdated web components, weak configurations, and injection/input flaws.
  - **Host-Based Scanner:** Runs locally on an endpoint to audit missing OS/application patches, installed software versions, and internal configuration settings.

**Answers:** `10` | `Network Scanner`

---

### Key Takeaways / Hardening
- Effective vulnerability coverage requires combining external **Network** and **Web Application** scans with authenticated **Host-Based** audits so both perimeter exposure and internal missing patches are captured in scanning reports (severity, service versions, mapped CVEs, and remediation guidance).

### Task: Exploit-Focused Databases (ExploitDB) & PoC Metadata Analysis
> What is the EDB-ID associated with `CVE-2025-59342`?  
> What is the author's name for the exploit with `CVE-2025-59342`?

Contrasted identification/scoring repositories (`CVE.org` and NIST's `NVD`) with exploit-focused databases (**ExploitDB**), vendor security advisories (authoritative patches and upgrade paths), and regional/community CERT feeds. Queried ExploitDB (`exploit-db.com`) for `CVE-2025-10327` (`RPi-Jukebox-RFID 2.8.0 - Remote Command Execution`, `EDB-ID: 52468`) and `CVE-2025-59342` to inspect exploit metadata fields (`EDB-ID`, author attribution, exploit type `WEBAPPS`, platform, `EDB Verified` status, and PoC source code).

**Answers:** `52472` | `Mohammed Idrees Banyamer`

---

### Key Takeaways / Hardening
- While the CVE List and NVD define *what* a vulnerability is and *how severe* it scores, ExploitDB provides verified Proof-of-Concept (PoC) payloads that show *how* the flaw is weaponized in practice—useful for validating detection signatures and prioritizing patches when public PoCs exist.

### Task: National Vulnerability Database (NVD) Enrichment & CVE Triage
> Which vulnerability database enriches CVE entries with structured CPE mappings and tagged exploit references?  
> Using the NVD, what is the CVSS v3.1 base score assigned to CVE-2021-44228?

Inspected how NIST's **National Vulnerability Database (NVD)** builds on the baseline CVE List by enriching raw CVE records with standardized **CVSS** severity metrics, structured **CPE** affected software configurations, **CWE** root-cause mappings, and tagged external references (`Exploit`, `Patch`, `Vendor Advisory`). Walked through `CVE-2025-67501` (WeGIA SQL injection in `/html/matPat/editar_categoria.php` via `id_categoria`, mapped to `CWE-89`, with a CNA CVSS v4.0 score of `9.4` Critical and affected CPE ranges `< 3.5.5`) and queried `CVE-2021-44228` (Log4Shell) to verify its `10.0` CVSS v3.1 base score.

**Answers:** `National Vulnerability Database` (`NVD`) | `10.0`

---

### Key Takeaways / Hardening
- While `CVE.org` uniquely tracks vulnerability disclosures, vulnerability scanners and SOC prioritization workflows rely on the **NVD** for standardized CPE version matching, multi-source CVSS vectors, and tagged patch/exploit advisories.s

## Vulnerability Databases & Standardization — TryHackMe Writeup
**Date:** December 1, 2026 | **Path:** SOC Level 1 | **Category:** Vulnerability Management / Threat Intelligence

### Summary
Reviewed the standardized building blocks used across vulnerability databases to uniquely identify, score, classify, and map affected software: `CVE`, `CVSS`, `CPE`, `CWE`, and `CNA`, along with the distinction between technical severity and environmental business risk.

**Tools / Artifacts:** CVE, CVSS, CPE, CWE, CNA

---

### Task: Vulnerability Database Building Blocks & Severity vs. Risk
> What classification system groups vulnerabilities based on their root cause?  
> Which standardised naming scheme is used to identify affected vendors, products, and versions precisely?

To standardize vulnerability triage across scanners and advisories, vulnerability entries rely on structured metadata fields:
- **CVE (Common Vulnerabilities and Exposures):** Unique identifier assigned by authorized **CNAs (CVE Numbering Authorities)** (e.g., Microsoft, MITRE) to track a specific flaw consistently across tools (`CVE-2021-44228`).
- **CVSS (Common Vulnerability Scoring System):** Numerical score reflecting exploitability and technical impact (e.g., `9.8` Critical).
- **CPE (Common Platform Enumeration):** Standardized naming format specifying the exact vendor, product, and affected software version rather than broad product names.
- **CWE (Common Weakness Enumeration):** Root-cause weakness taxonomy grouping flaws by underlying bug class (e.g., `CWE-94` for Improper Control of Generation of Code) regardless of vendor.

**Answers:** `CWE` | `CPE`

---

### Key Takeaways / Hardening
- **Severity vs. Risk:** CVSS measures static technical severity, whereas real-world remediation priority depends on environmental **risk** (asset exposure, network segmentation, and business criticality)—meaning a medium-severity flaw on an internet-facing production host can outrank a critical flaw on an isolated test box.

### Task: Weak CSRF Token Bypass & Image-Based Exploitation (StaffHub Role Demotion)
> What is the flag value after demoting the user from admin to staff? Visit the dashboard page to get the flag.  
> In the above example, what is the name of the encoding scheme used by the developer for encoding CSRF tokens?

Inspected the "Update Role" form source on StaffHub (`http://staffhub.thm:8080`) and discovered that the hidden `csrf_token` field (`YWRtaW4=`) was not cryptographically random—it was simply the `base64`-encoded string of the user's current role (`admin`). Because the token generation scheme was predictable and reversible, I crafted a malicious HTML page (`role.html` under `/var/www/html` on port 81) embedding an `<img>` element with an `onmouseover` JavaScript redirect to `http://staffhub.thm:8080/update_role.php?role=staff&csrf_token=YWRtaW4=`. Triggering the hover event inside the authenticated browser session forged the state-changing `GET` request with the valid token and session cookie, demoting the user from `admin` to `staff` and revealing the flag on the dashboard.

```html
<img src="[http://staffhub.thm:8080/one.png](http://staffhub.thm:8080/one.png)"
     onmouseover="window.location='[http://staffhub.thm:8080/update_role.php?role=staff&csrf_token=YWRtaW4=](http://staffhub.thm:8080/update_role.php?role=staff&csrf_token=YWRtaW4=)'"
     width="400">
```

**Answers:**
- **Dashboard Flag:** `THM{Weak_CSRF_Role_001}`
- **Encoding Scheme:** `base64`

---

### Key Takeaways / Hardening
- Encoding predictable user attributes (like `base64("admin")`) provides zero CSRF security; anti-CSRF tokens must be generated using a cryptographically secure pseudo-random number generator (CSPRNG), bound to the user's active server-side session, and invalidated upon use.
- **Hardening:** Never execute state-changing operations (such as role modifications) over `GET` requests, pair CSPRNG CSRF tokens with `SameSite=Strict` session cookies, and verify `Origin`/`Referer` headers on all state-mutating endpoints.

### Task: Practical CSRF Exploitation (StaffHub Email Update)
> What is the flag value after updating the email to `attacker@evilmail.thm`?  
> What is the flag value after updating the email to `special@evilmail.thm`?

Logged into the StaffHub employee portal (`http://staffhub.thm:8080` as `user:user`) and inspected the account settings form (`update_email.php`), confirming that the `POST` request sends only the `email` parameter with no Anti-CSRF token or origin check. Hosted an auto-submitting hidden HTML `<form>` (`settings.html` under `/var/www/html` on port 81) that silently submits the forged `POST` request via JavaScript when visited in the same authenticated browser session, updating the email to `attacker@evilmail.thm` and `special@evilmail.thm` to capture both flags.

```html
<form action="[http://staffhub.thm:8080/update_email.php](http://staffhub.thm:8080/update_email.php)" method="POST" id="attack">
  <input type="hidden" name="email" value="attacker@evilmail.thm">
</form>
<script>document.getElementById("attack").submit();</script>
```

**Answers:**
- **Flag 1 (`attacker@evilmail.thm`):** `THM{Got_The_Evil_Email001}`
- **Flag 2 (`special@evilmail.thm`):** `THM{My_Special_Email007}`

### Task: Identifying Vulnerable Features & State-Changing Requests (`GET` vs. `POST`)
> What HTTP request method do many developers incorrectly believe prevents CSRF?

Before crafting cross-site exploit payloads against the StaffHub portal, I analyzed how to triage an application's attack surface for CSRF flaws—filtering out passive read operations and isolating state-changing requests (such as email updates, password resets, or role/setting modifications) that lack origin verification or per-session Anti-CSRF tokens.

A key takeaway is that relying on `POST` instead of `GET` provides zero protection against CSRF. While `GET`-based state changes can be triggered effortlessly via `<img>` tags or crafted links, `POST` endpoints are equally vulnerable to auto-submitting hidden HTML `<form>` elements or cross-origin `fetch`/XHR requests whenever the server fails to validate request origin or a cryptographic CSRF token.

**Answer:** `POST`

## Cross-Site Request Forgery (CSRF) — TryHackMe Writeup
**Date:** November 27, 2026 | **Path:** SOC Level 1 / Jr Penetration Tester | **Category:** Web Application Security / Client-Side Attacks

### Summary
Reviewed the foundational mechanics of Cross-Site Request Forgery (CSRF), focusing on how attackers abuse implicit browser-to-server trust and automatic session cookie transmission to execute unauthorized state-changing requests on behalf of an authenticated victim.

**Tools / Artifacts:** Web Browser, HTTP Session Cookies

---

### Task: CSRF Overview & Attack Mechanics
> What relationship between the browser and the web application does a CSRF attack abuse?  
> What does the browser automatically include with requests after login?

Unlike credential-stealing attacks, CSRF exploits the implicit **trust** relationship a web application places in an authenticated user's browser. Once a user logs in and receives a session cookie, the browser automatically attaches those **cookies** to every subsequent request sent to that origin—even when triggered silently by an external malicious webpage (via hidden forms, image tags, or forged cross-origin requests). Because the server only checks for a valid session cookie without verifying request origin or user intent, it processes unauthorized state-changing actions (email resets, password changes, financial transfers).

```text
1. Victim authenticates to target app -> Browser stores session cookie
2. Victim visits attacker-controlled page -> Page triggers forged request to target app
3. Browser automatically attaches session cookie -> Server executes action as victim
```

**Answers:** `trust` | `cookies`

---

### Key Takeaways / Hardening
- Automatic cookie transmission means authentication alone does not prove user intent on state-changing endpoints (`POST`/`PUT`/`DELETE` or state-modifying `GET` routes).
- **Hardening:** Enforce unpredictable, per-session **Anti-CSRF tokens** on state-changing requests, configure session cookies with `SameSite=Strict` or `SameSite=Lax`, and validate `Origin` / `Referer` headers on sensitive endpoints.

### Task 9: Practical Lab Walkthrough (Levels 1–4 Exploitation)
> What is the flag after completing Level 1?  
> What is the flag after completing Level 2?  
> What is the flag after completing Level 3?

Deployed the interactive 4-level SQLi lab (`10.48.162.103`) and worked through each injection vector sequentially while observing the live backend query parser:
- **Level 1 (Union-Based In-Band SQLi):** Determined the `article` table returned 3 columns (`1 UNION SELECT 1,2,3`), set `id=0` to suppress legitimate rows, enumerated `database()` (`sqli_one`), queried `information_schema.tables` and `information_schema.columns` for `staff_users`, and dumped credentials with `group_concat()` to recover Martin's password.
- **Level 2 (Authentication Bypass):** Injected `' OR 1=1;--` into the login username field, turning the `WHERE` clause into an unconditional tautology and commenting out the trailing `AND password='' LIMIT 1` check.
- **Level 3 (Boolean-Based Blind SQLi):** Used binary `{"taken":true}` / `{"taken":false}` feedback on `/checkuser` with `UNION SELECT 1,2,3 WHERE ... LIKE '...'` to enumerate the database (`sqli_three`), `users` table, and credentials (`admin` / `3845`), then authenticated to retrieve the flag.
- **Level 4 (Time-Based Blind SQLi):** Injected conditional `UNION SELECT SLEEP(5),2` payloads into the `Referrer` HTTP header—matching 2 columns via response delay and enumerating `sqli_four` → `users` → `admin` (`4961`) purely from response latency.

```sql
-- Level 1: Union-Based credential dump
0 UNION SELECT 1,2,group_concat(username,':',password SEPARATOR '<br>') FROM staff_users

-- Level 2: Login authentication bypass
' OR 1=1;--

-- Level 3: Boolean-Based Blind SQLi password extraction
admin123' UNION SELECT 1,2,3 from users where username='admin' and password like '3845';--

-- Level 4: Time-Based Blind SQLi via Referrer header
admin123' UNION SELECT SLEEP(3),2 from users where username='admin' and password like '4961';--
```

**Answers:**
- **Level 1 Flag:** `THM{SQL_INJECTION_3840}`
- **Level 2 Flag:** `THM{SQL_INJECTION_9581}`
- **Level 3 Flag:** `THM{SQL_INJECTION_1093}`

### Task: SQL Injection Defences & Remediation
> What is the primary and most effective defence against SQL Injection?

To close out the defensive side of SQL Injection, I ranked the core remediation controls from primary root-cause fixes down to defense-in-depth layers:
- **Prepared Statements (Parameterised Queries):** The definitive fix. By defining query templates with placeholders (`?` in PHP PDO, `%s` in Python DB-API) and passing user input separately as bound parameters, the database engine treats input strictly as literal data—preventing characters like `' OR 1=1--` from ever altering the SQL syntax tree.
- **Input Validation (Allowlisting):** Enforcing strict type/format checks (e.g., `ctype_digit()` for numeric IDs) before input reaches the database layer. Allowlisting beats blocklisting (`'` or `--`), which attackers routinely bypass via encoding or alternate syntax.
- **Escaping User Input:** Backslash-escaping special characters (`'` → `\'`) as a legacy fallback when queries cannot be refactored, though fragile due to engine-specific escaping rules.
- **Principle of Least Privilege:** Restricting the web application's database user to only required operations (`SELECT` on specific tables) and never connecting as `root` or `sa` to limit blast radius.
- **Web Application Firewalls (WAFs):** Blocking known exploit signatures (`UNION SELECT`, `information_schema`) at the perimeter as an extra layer, never as a substitute for parameterized code.

```php
// Vulnerable string concatenation
$query = "SELECT * FROM users WHERE username='" . $_POST['username'] . "'";

// Remediated with PHP PDO Prepared Statement
$stmt = $pdo->prepare("SELECT * FROM users WHERE username = ?");
$stmt->execute([$_POST['username']]);
```

```python
# Remediated with Python parameterized query
cursor.execute("SELECT * FROM users WHERE username = %s", (username,))
```

**Answer:** `Prepared Statements (Parameterised Queries)`

---

### Key Takeaways / Hardening
- Parameterized queries are the only control that structurally eliminates SQL injection at the parser level; input allowlisting, least-privilege DB accounts, and WAF rules serve as defense-in-depth layers around them.

### Task: Blind SQL Injection (Boolean-Based & Time-Based)
> Covered Boolean-Based Blind SQLi (binary true/false content/JSON signals) and Time-Based Blind SQLi (`SLEEP()` / `WAITFOR DELAY` latency inference), mapping to Levels 3 & 4 of the practical walkthrough.

When an application suppresses query output and error messages, I have to extract data one character at a time by asking the database true/false questions and watching for indirect feedback:
- **Boolean-Based Blind SQLi:** Relies on two-state responses—such as `{"taken":true}` vs. `{"taken":false}` on a username-availability endpoint (`?username=admin`). Injecting a `UNION SELECT` with `WHERE database() LIKE 'a%'` lets me brute-force the database name, `information_schema.tables`, `information_schema.columns`, and row values character by character whenever the response flips to `true`.
- **Time-Based Blind SQLi:** Used when the HTTP response looks completely identical regardless of input (such as injecting via the `Referrer` header). Wrapping `SLEEP(5)` inside a conditional `UNION SELECT` forces MySQL to pause only when the `LIKE` guess evaluates to true (`WAITFOR DELAY '0:0:5'` on MSSQL). Using a 5–10 second delay and verifying each hit twice prevents network jitter from causing false positives.

```sql
-- Boolean-Based: confirm injection & enumerate database name character-by-character
admin123' UNION SELECT 1,2,3 WHERE database() LIKE '%';--
admin123' UNION SELECT 1,2,3 WHERE database() LIKE 's%';--

-- Enumerating table names via information_schema
admin123' UNION SELECT 1,2,3 FROM information_schema.tables WHERE table_schema = 'db_name' AND table_name LIKE 'a%';--

-- Time-Based: match column count first, then infer characters via SLEEP() delay
admin123' UNION SELECT SLEEP(5),2 WHERE database() LIKE 's%';--
```

**Notes:**
- **Boolean-Based:** Use when true vs. false queries produce distinct page content or JSON flags.
- **Time-Based:** Use when responses are completely static; fall back to Out-of-Band (DNS/HTTP callbacks) if `SLEEP()` is blocked or latency makes timing unreliable.

### Task: SQL Injection Mechanics, Categories & Detection
> What character is commonly used as a first test when probing for SQL Injection?  
> What type of SQL Injection returns results directly in the web page?

After covering core SQL syntax, I broke down how SQL injection occurs when applications directly concatenate untrusted input (via URL parameters, form fields, cookies, or HTTP headers) into raw query strings rather than using parameterized statements—allowing payloads like `?id=1 OR 1=1--` to override `WHERE` logic and expose private records.

I mapped out the three feedback channels and initial detection probes:
- **In-Band SQLi:** Results or database errors come straight back in the HTTP response (Error-Based and Union-Based).
- **Blind SQLi:** No query output or error text is shown; inferred through login behavior (Auth Bypass), page content differences (Boolean-Based), or `SLEEP()` latency (Time-Based).
- **Out-of-Band SQLi:** Forces the database server to trigger external network callbacks (such as DNS lookups) to exfiltrate data asynchronously.
- **Initial Probing:** Injecting a single quote (`'`), double quote (`"`), comment terminator (`;--`), or tautology (`OR 1=1`) across user-controlled inputs to check for syntax errors or altered response behavior.

```sql
-- Vulnerable string concatenation
SELECT * FROM articles WHERE id = 1 OR 1=1-- AND public = 1;
```

**Answers:** `'` | `In-Band SQL Injection`

## SQL Injection — TryHackMe Writeup
**Date:** November 22, 2026 | **Path:** SOC Level 1 / Jr Penetration Tester | **Category:** Web Application Security / Exploitation

### Summary
Reviewed core MySQL language features used to construct and chain SQL injection payloads—specifically comment truncation (`-- `, `#`), multi-query result merging (`UNION`), wildcard pattern matching (`LIKE`), row slicing (`LIMIT`), string aggregation (`group_concat()`, `CONCAT()`), and database schema enumeration via `information_schema`.

**Tools / Artifacts:** MySQL Syntax, Web Browser / SQLi Lab Target

---

### Task: Core SQL Building Blocks for Injection
> What SQL statement combines results from two SELECT queries into one result set?  
> What built-in database contains metadata about all other databases, tables, and columns in MySQL?

Before crafting live injection payloads, I mapped out how specific SQL operators alter query execution when injected into unsanitized inputs:
- **Comments (`-- `, `#`, `/* */`):** Truncate trailing query logic (like `AND password='secret'`) after injecting an authentication bypass (`admin'-- `).
- **Result Merging (`UNION`):** Appends an attacker-controlled `SELECT` query onto the original query—requiring an exact match in column count and compatible data types.
- **Metadata Discovery (`information_schema`):** Built-in system database in MySQL/MariaDB/PostgreSQL; querying `information_schema.tables` (`table_schema`, `table_name`) and `information_schema.columns` (`table_name`, `column_name`) maps the entire database schema before dumping data with `group_concat()` and `LIMIT`.

```sql
-- Truncating trailing password verification
SELECT * FROM users WHERE username='admin'-- ' AND password='secret';

-- Enumerating table & column metadata via information_schema
SELECT table_schema, table_name FROM information_schema.tables;
SELECT group_concat(username, ':', password SEPARATOR '<br>') FROM users;
```

**Answers:** `UNION` | `information_schema`

---

### Key Takeaways / Hardening
- Every `UNION SELECT` payload must match the exact column count of the original query, and `group_concat()` collapses multi-row dumps into a single output cell when the application only renders one result row.
- **Hardening:** Eliminate string-concatenated SQL queries in favor of parameterized queries (prepared statements), enforce least-privilege database accounts so the web app user cannot read `information_schema` across unrelated schemas, and deploy WAF rules to flag `UNION SELECT` and comment-truncation patterns.

### Subdomain & Virtual Host Enumeration (`gobuster dns` & `gobuster vhost`)
> Apart from `dns` and `-w`, which shorthand flag is required for `dns` mode?  
> How many virtual hosts on `acmeitsupport.thm` respond with status code 200?

To expand the web attack surface beyond the root domain, I practiced both DNS-level subdomain brute-forcing and HTTP `Host` header virtual host discovery:
- **Environment Setup:** Pointed `/etc/resolv-dnsmasq` to `MACHINE_IP` (restarting `dnsmasq`) and mapped `MACHINE_IP example.thm` / `acmeitsupport.thm` in `/etc/hosts` so local DNS resolution worked on the AttackBox.
- **`dns` Mode:** Requires `-d` (target domain) and `-w` (wordlist), with `--wildcard` to force enumeration when wildcard DNS records are configured.
- **`vhost` Mode:** Cycles wordlist candidates into the HTTP `Host:` header against `http://MACHINE_IP` using `--domain`, `--append-domain`, and `--exclude-length 250-320` to filter out default error response sizes and isolate valid `200 OK` virtual hosts.

```bash
gobuster dns -d example.thm -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --wildcard
gobuster vhost -u "http://MACHINE_IP" --domain acmeitsupport.thm -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain --exclude-length 250-320
```

```text
Found: shop.example.thm
Found: academy.example.thm
Found: primary.example.thm
```

**Answers:** `-d` | `1`

---

### Key Takeaways / Hardening
- Subdomains resolve via DNS records (`gobuster dns`), whereas virtual hosts live on the same IP and are routed purely by the web server inspecting the HTTP `Host:` header (`gobuster vhost`).
- Filtering out repetitive baseline response lengths (`--exclude-length`) is essential in `vhost` mode so default catch-all virtual hosts don't flood the output with false positives.
- **Hardening:** Remove stale DNS records for decommissioned subdomains, avoid exposing internal staging vhosts on public-facing web listeners, and configure a default catch-all virtual host that drops unmatched `Host` headers.
   
### OSINT Discovery: Wayback Machine, GitHub & S3 Buckets
> What is the website address for the Wayback Machine?  
> What URL format do Amazon S3 buckets end in? (Answer starts with a .)

After checking manual on-target files, I covered passive OSINT content discovery sources that uncover hidden endpoints without sending brute-force traffic to the web server:
- **Wayback Machine (`https://web.archive.org/`):** Queries historical snapshots of a domain to recover deprecated login portals, removed pages, or legacy API routes that still exist on the backend.
- **GitHub Commit History:** Searches public repositories by company name or domain—inspecting commit diffs rather than just `HEAD`, since developers often delete leaked `.env` files or API keys in later commits while leaving them exposed in Git history.
- **Amazon S3 Buckets (`.s3.amazonaws.com`):** Checks predictable bucket naming patterns (`{company}-assets`, `{company}-backup`, `{company}-www`, `{company}-dev`) and page source references (`https://{name}.s3.amazonaws.com`) for misconfigured public read permissions.

**Answers:** `https://web.archive.org/` | `.s3.amazonaws.com`

## Content Discovery — TryHackMe Writeup
**Date:** November 19, 2026 | **Path:** SOC Level 1 / Jr Penetration Tester | **Category:** Web Application Security / Recon

### Summary
*(35% room progress — Tasks 1–3 completed)*  
Started the Content Discovery room targeting `10.49.151.97` (`contentdiscovery1.31`), focusing on manual web enumeration techniques—checking standard hidden metadata files (`robots.txt`, `sitemap.xml`, `favicon.ico`) and inspecting HTTP response headers and frontend source code to fingerprint the underlying framework stack.

**Tools / Artifacts:** AttackBox Browser, `curl`, DevTools

---

### Tasks 1–3: Manual Discovery (Common Files, Headers & Framework Stack)
> Covered Task 1 (Introduction), Task 2 (Manual Discovery - Common Files), and Task 3 (Manual Discovery - Headers & Framework Stack) against target `10.49.151.97`.

Before running automated directory brute-forcers like Gobuster, I started with low-noise manual checks directly against `http://10.49.151.97`:
- **Common Files (Task 2):** Checked standard web root artifacts (`robots.txt` for disallowed crawler paths, `sitemap.xml` for mapped endpoints, `/.well-known/security.txt`, and `favicon.ico` hashes) that often leak unlinked admin routes or staging directories.
- **Headers & Framework Stack (Task 3):** Inspected raw HTTP response headers (`Server`, `X-Powered-By`, session cookie names) alongside page source comments and asset paths to identify the backend web server and application framework.

```bash
curl -i -s [http://10.49.151.97/](http://10.49.151.97/) | head -n 15
curl -s [http://10.49.151.97/robots.txt](http://10.49.151.97/robots.txt)
```

```text
# Replace with the exact headers / robots.txt entries / flags you pulled from 10.49.151.97
HTTP/1.1 200 OK
Server: ...
```

**Notes:**
- `robots.txt` is meant to guide search engine crawlers away from sensitive paths, which makes it an immediate roadmap of high-value directories during manual recon.
- Default framework signatures in `X-Powered-By`, `Server` banners, or HTML generator tags let us tailor wordlists (`-x php`, `asp`, `html`) before launching automated enumeration.

### Task 7: Fine-Tuning Scope & Performance (Port Ranges, Timing & Packet Rates)
> What is the option to scan all the TCP ports between 5000 and 5500?

To narrow scan scope beyond Nmap's default top 1,000 ports, `-p` accepts comma-separated lists (`-p22,80,443`), inclusive hyphenated ranges (`-p5000-5500`), full-range sweeps (`-p-` for all 65,535 ports), fast mode (`-F` for top 100), or `--top-ports <N>`. Alongside port targeting, timing templates (`-T0` paranoid through `-T5` insane, defaulting to `-T3`) and explicit packet/parallelism caps (`--min-rate`, `--max-rate`, `--min-parallelism`) balance scan speed against IDS evasion and packet loss.

```bash
nmap -sT -p5000-5500 -T4 10.49.148.60
```

```text
# Replace with any open ports discovered in the 5000-5500 range
Not shown: 500 closed tcp ports (conn-refused)
PORT     STATE SERVICE
5000/tcp open  upnp
```

**Answer:** `-p5000-5500`

---

### Key Takeaways / Hardening
- Use `-p-` when hunting non-standard services (like custom APIs or reverse shells) that sit outside Nmap's default top 1,000 port list, and pair `-T4` with `--min-rate` in labs/CTFs while sticking to `-T1` or `--max-rate` in stealth engagements to avoid IDS thresholds and packet drops.
- **Hardening:** Restrict unnecessary high-numbered ports at the host firewall and configure IDS/IPS rate-based alerting to flag rapid sequential port probes.

## Nmap Basic Port Scans — TryHackMe Writeup
**Date:** November 16, 2026 | **Path:** SOC Level 1 / Jr Penetration Tester | **Category:** Network Security / Active Recon

### Summary
*(52% room progress — Tasks 1–4 completed)*  
Working through the core mechanics of Nmap port scanning: understanding TCP vs. UDP port states, inspecting TCP header flags (`SYN`, `ACK`, `RST`, `FIN`, `PSH`, `URG`), and running full TCP 3-way handshake connect scans (`-sT`) against the deployed lab targets (`10.49.148.60` / `10.49.178.207`).

**Tools / Artifacts:** `nmap`, AttackBox

---

### Tasks 1–4: TCP/UDP Ports, TCP Flags & TCP Connect Scan (`-sT`)
> Covered Task 1 (Introduction), Task 2 (TCP and UDP Ports), Task 3 (TCP Flags), and Task 4 (TCP Connect Scan).

Before jumping into stealth scans, I reviewed how Nmap classifies port states (`open`, `closed`, `filtered`, `unfiltered`, `open|filtered`, `closed|filtered`) and how individual TCP control flags dictate packet responses. In Task 4, I ran TCP Connect scans (`-sT`)—which complete the full 3-way handshake (`SYN` → `SYN/ACK` → `ACK`) via the OS `connect()` syscall and immediately tear down the session with `RST/ACK` once a port responds. This is Nmap's default scan type whenever running from an unprivileged (non-root) account.

```bash
nmap -sT -Pn 10.49.148.60
nmap -sT -Pn 10.49.178.207
```

```text
# Replace with the specific open ports / service banners from your AttackBox scan output
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
```

**Notes:**
- An open port completes the handshake (`SYN` → `SYN/ACK` → `ACK`), whereas a closed port responds directly with `RST/ACK`.
- Because `-sT` completes a full TCP connection, target services and application logs record the connection—making it louder than a half-open SYN scan (`-sS`).

## Nmap Basic Port Scans — TryHackMe Writeup
**Date:** November 16, 2026 | **Path:** SOC Level 1 / Jr Penetration Tester | **Category:** Network Security / Active Recon

### Summary
*(52% room progress — Tasks 1–4 completed)*  
Working through the core mechanics of Nmap port scanning: understanding TCP vs. UDP port states, inspecting TCP header flags (`SYN`, `ACK`, `RST`, `FIN`, `PSH`, `URG`), and running full TCP 3-way handshake connect scans (`-sT`) against the deployed lab targets (`10.49.148.60` / `10.49.178.207`).

**Tools / Artifacts:** `nmap`, AttackBox

---

### Tasks 1–4: TCP/UDP Ports, TCP Flags & TCP Connect Scan (`-sT`)
> Covered Task 1 (Introduction), Task 2 (TCP and UDP Ports), Task 3 (TCP Flags), and Task 4 (TCP Connect Scan).

Before jumping into stealth scans, I reviewed how Nmap classifies port states (`open`, `closed`, `filtered`, `unfiltered`, `open|filtered`, `closed|filtered`) and how individual TCP control flags dictate packet responses. In Task 4, I ran TCP Connect scans (`-sT`)—which complete the full 3-way handshake (`SYN` → `SYN/ACK` → `ACK`) via the OS `connect()` syscall and immediately tear down the session with `RST/ACK` once a port responds. This is Nmap's default scan type whenever running from an unprivileged (non-root) account.

```bash
nmap -sT -Pn 10.49.148.60
nmap -sT -Pn 10.49.178.207
```

```text
# Replace with the specific open ports / service banners from your AttackBox scan output
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
```

**Notes:**
- An open port completes the handshake (`SYN` → `SYN/ACK` → `ACK`), whereas a closed port responds directly with `RST/ACK`.
- Because `-sT` completes a full TCP connection, target services and application logs record the connection—making it louder than a half-open SYN scan (`-sS`).

### Task 7: Host Discovery Using TCP & UDP (`-PS`, `-PA`, `-PU`)
> Which TCP ping scan still sends the packet type it is named after when run from an unprivileged account?  
> Which TCP ping scan needs a privileged account to send the packet type it is named after?  
> What option do you need to add to Nmap to run a TCP SYN ping scan on the telnet port?

When ICMP Echo requests are blocked across routed subnets, Nmap falls back to transport-layer probes (`-sn` disables port scanning after discovery):
- **TCP SYN Ping (`-PS`):** Sends a `SYN` packet (port 80 by default). Root users send a raw `SYN` and drop the handshake with an `RST` if the target responds with `SYN/ACK`; unprivileged users fall back to the OS `connect()` call, which still transmits a `SYN` packet. To probe Telnet specifically, pass `-PS23`.
- **TCP ACK Ping (`-PA`):** Sends an unsolicited `ACK` packet (port 80 by default) to trigger a stateless `RST` from live hosts. Because standard OS sockets can't send raw `ACK` flags without an active session, this strictly requires `root`/`sudo` privileges.
- **UDP Ping (`-PU`):** Probes closed UDP ports so live targets respond with an ICMP Port Unreachable packet (whereas open UDP ports typically stay silent).

```bash
sudo nmap -PS23 -sn -n 10.200.6.0/24
sudo nmap -PA -sn -n 10.200.6.0/24
sudo nmap -PU -sn -n 10.200.6.0/24
```

```text
Nmap scan report for 10.200.6.50
Host is up (0.070s latency).
Nmap scan report for 10.200.6.250
Host is up (0.068s latency).
Nmap done: 256 IP addresses (2 hosts up) scanned in 33.88 seconds
```

**Answers:** `TCP SYN Ping` (`-PS`) | `TCP ACK Ping` (`-PA`) | `-PS23`

### Task 5: Host Discovery Using ARP (`-PR -sn`)
> How many hosts are found alive after scanning the `CONNECTION_IP/24`?

To sweep the AttackBox's local `/24` subnet at Layer 2 without triggering a full port scan, I used `-PR` (ARP ping) paired with `-sn` (no port scan) and `-n` (skip reverse-DNS so Nmap doesn't throw `/etc/resolv.conf` warnings). Since ARP frames don't cross routers, this strictly maps live hosts sharing the immediate Ethernet/Wi-Fi broadcast domain.

```bash
nmap -PR -sn -n CONNECTION_IP/24
```

```text
Nmap scan report for 10.201.24.228
Host is up.
Nmap done: 256 IP addresses (1 host up) scanned in 10.51 seconds
```

**Answer:** `1`

### Task 1 / Target Specification: Subnets, Ranges & List Scans (`-sL`)
> What is the first IP address Nmap would scan if you provided `10.10.12.13/29` as your target?  
> How many IP addresses will Nmap scan if you provide the following range: `10.10.0-255.101-125`?

To verify target expansion without sending a single packet to the network, I used Nmap's list scan (`-sL`) combined with `-n` to disable reverse-DNS lookups. For the `/29` CIDR block, the block size is 8 ($2^3$), which places `10.10.12.13` inside the `10.10.12.8`–`10.10.12.15` block—so Nmap starts right at the network address (`10.10.12.8`). For the multi-octet range, Nmap multiplies the combinations across octets: 256 values (`0-255`) $\times$ 25 values (`101-125`) = 6,400 hosts.

```bash
nmap -sL -n 10.10.12.13/29 | head -n 4
nmap -sL -n 10.10.0-255.101-125 | tail -n 2
```

```text
Nmap scan report for 10.10.12.8
Nmap scan report for 10.10.12.9
...
Nmap done: 6400 IP addresses (0 hosts up) scanned in 0.05 seconds
```

**Answers:** `10.10.12.8` | `6400`

## Nmap Live Host Discovery — TryHackMe Writeup
**Date:** November 12, 2026 | **Path:** SOC Level 1 | **Category:** Network Security / Active Recon

### Summary
Traced how host discovery interacts across TCP/IP layers (ARP, ICMP, TCP, UDP) using the network simulator—specifically seeing how local vs. cross-subnet pings trigger ARP resolution and populate local ARP caches.

**Tools / Artifacts:** TryHackMe Network Simulator, `arp`, `icmp`

---

### Task 4: Layer 2 & Layer 3 Host Discovery (ARP + ICMP Mechanics)
> Scenario 1: Send a "Ping Request" from `computer1` to `computer3` (same subnet).  
> Scenario 2: Send a "Ping Request" from `computer2` to `computer5` (remote subnet) and resend.

Before an IP packet (ICMP Echo Request) can leave an interface, the sending host has to resolve the next-hop Layer-2 MAC address via ARP. Watching the simulator packet log top-to-bottom confirmed two distinct resolution flows:
- **Same subnet (`computer1` → `computer3`):** `computer1` broadcasted an `ARP Request` for `computer3`, received an `ARP Reply` with its MAC address, and then sent the unicast ICMP `Ping Request` (getting 1 reply back).
- **Different subnet (`computer2` → `computer5`):** Because `computer5` lives behind a gateway, `computer2` first ARPed for the default gateway (`router`), which replied. After receiving the routed packet, the router then sent a second `ARP Request` on the destination segment for `computer5`. Sending a second ping immediately after skipped ARP completely because the MAC mappings were already cached.

```text
[Scenario 1: Intra-Subnet Ping]
computer1 -> Broadcast : ARP Request (Who has computer3?)
computer3 -> computer1 : ARP Reply
computer1 -> computer3 : Ping Request (ICMP Type 8)
computer3 -> computer1 : Ping Reply (ICMP Type 0)

[Scenario 2: Cross-Subnet Ping]
computer2 -> Broadcast : ARP Request (Who has gateway router?)
router    -> computer2 : ARP Reply
router    -> Broadcast : ARP Request (Who has computer5?)
computer5 -> router    : ARP Reply
```

**Answers (Scenario 1):** `ARP Request` | `ARP Reply` (check simulator label) | `1`  
**Answers (Scenario 2):** `router` (check simulator label) | `computer5` | `nay`

---

### Key Takeaways / Hardening
- Even a standard Layer-3 `ping` depends on Layer-2 ARP resolution first—and crossing a router splits ARP resolution into two separate hops (sender → gateway, then gateway → target).
- Subsequent probes within the ARP cache timeout window skip ARP broadcasts entirely, reducing local broadcast noise.
- **Hardening:** On sensitive subnets, use Dynamic ARP Inspection (DAI) on managed switches to prevent ARP spoofing/poisoning during local network discovery.

## Nmap Scanning — TryHackMe Writeup
**Date:** November 11, 2026 | **Path:** SOC Level 1 | **Category:** Network Security / Active Recon

### Summary
Evaluated Layer-2 vs. Layer-3 network discovery mechanics across physical network segments and logical subnets using simulated ARP broadcast packet tracing.

**Tools / Artifacts:** TryHackMe Network Simulator, ARP Protocol Engine

---

### Task 2: Local vs. Remote Communication (ARP Broadcast Mechanics)
> Send a packet from computer1 to computer1 (broadcast) with Packet Type "ARP Request" for computer6. How many devices can see the ARP Request? Did computer6 receive the ARP Request?

1. Tested broadcast behavior across subnet boundaries by originating an ARP request on `computer1` targeting `computer6`.
2. Verified that ARP requests operate strictly as link-layer broadcast packets and cannot cross default gateway routers to reach remote network segments.

```text
Source: computer1 (10.1.100.x/24)
Destination: Broadcast (FF:FF:FF:FF:FF:FF)
Query Data: Who has computer6?
```

```text
[Simulator Output]
Packet delivered to: Default Gateway (Router), Local Switches, Local Subnet Hosts
Total devices reached: 4
Packet forwarded across Router: NO (Dropped at Subnet Boundary)
```

**Answer 1:** `4`
**Answer 2:** `nay`

---

### Task 3: Remote Subnet Probing (ARP Isolation)
> Send a packet from computer4 to computer4 (broadcast) with Packet Type "ARP Request" for computer6. How many devices can see the ARP Request? Did computer6 reply to the ARP Request?

1. Moved to `computer4` within the local subnet segment of `computer6` to test intra-subnet link-layer propagation.
2. Verified that since both endpoints reside on the same broadcast domain, the ARP request reaches `computer6` and receives a direct ARP response.

```text
Source: computer4
Destination: Broadcast
Query Data: Who has computer6?
```

```text
[Simulator Output]
Packet delivered to: Local Subnet Hosts (including computer6)
Total devices reached: 4
Reply received from computer6: YES
```

**Answer 1:** `4`
**Answer 2:** `yea`

---

### Key Takeaways / Hardening
- ARP queries are non-routable link-layer (Layer 2) broadcast packets restricted to their immediate physical network segment/subnet.
- To discover hosts across remote subnets (/16 or /24 behind a gateway router), scanners must switch from ARP requests to routable Layer 3 protocols (ICMP Echo or TCP/UDP probes).

## Active Reconnaissance — TryHackMe Writeup
**Date:** November 10, 2026 | **Path:** SOC Level 1 | **Category:** Network Security / Active Recon

### Summary
Practiced active network reconnaissance techniques—moving from standard browser probing and ICMP/UDP path tracing (`ping`, `traceroute`) to direct service banner grabbing and port listening using Netcat (`nc`).

**Tools / Artifacts:** `nc`, `ncat`, `ping`, `traceroute`

---

### Task 6: Connecting via Netcat (Banner Grabbing)
> Start the VM and open the AttackBox. Once the AttackBox loads, use Netcat to connect to the VM port 21. What is the version of the running server?

First, I made sure any old lab VM from Task 3 was terminated so I wouldn't hit connection refused errors on the wrong IP. Once the Task 6 VM booted up, I connected directly to TCP port 21 (FTP) from the AttackBox using `nc`—since FTP announces its service banner immediately upon connection without needing any manual protocol commands.

```bash
nc MACHINE_IP 21
```

```text
220 (vsFTPd [VERSION])
```

**Answer:** `[Exact version string from the 220 banner]`

---

### Key Takeaways / Hardening
- Netcat (`nc MACHINE_IP PORT`) works as a fast raw TCP/UDP client for banner grabbing; protocols like FTP and SMTP return version banners immediately on connect, whereas HTTP requires sending a `GET / HTTP/1.1` and `host:` header followed by a blank line.
- For listener mode (`nc -vnlp PORT`), `-p` has to sit right before the port number, `-n` skips DNS lookups, and ports under 1024 require `sudo`/root privileges.
- **Hardening:** Suppress or customize default service banners (`ftpd_banner` in vsFTPd, `ServerTokens Prod` in Apache) so external scanners cannot fingerprint exact software versions on initial connect.

# November 09, 2026
Focus: Active Reconnaissance — Interpreting `traceroute` Output & Dynamic Routing

-What I did: Analyzed multi-run `traceroute` output variations against `tryhackme.com` in TryHackMe's SOC Level 1 path. Examined hop counts (14 vs. 26 hops), per-hop three-packet probe round-trip times, load balancing path divergence across intermediate routers, and CDN anycast routing effects (Cloudflare/Akamai). Evaluated suppressed ICMP responses (`*` hops due to rate limiting/firewall filtering) alongside advanced variants (`mtr` continuous packet loss/latency tracking, TCP `-T` and ICMP `-I` filter-evasion probes, and `traceroute6`).
-Takeaway: Consecutive `traceroute` runs rarely take identical paths across external networks due to dynamic routing, load balancing, and CDN anycast; combining `traceroute` with `mtr` and TCP/ICMP probe flags provides accurate network topology and filtering visibility.

# November 08, 2026
Focus: Active Reconnaissance — Network Path Discovery & `traceroute` Mechanics

-What I did: Investigated network topology mapping and hop discovery using `traceroute` in TryHackMe's SOC Level 1 path. Analyzed IP header Time-to-Live (TTL) decrement mechanics, evaluating how incremental TTL probes (`TTL=1`, `2`, `3`...) trigger ICMP Time-to-Live Exceeded messages from intermediate routers to enumerate network paths. Contrasted cross-platform CLI execution (`traceroute` on Linux/macOS vs. `tracert` on Windows, plus `-6`/`traceroute6` for IPv6) and protocol variants on Linux (default UDP probes vs. TCP `-T` and ICMP `-I` flags for firewall filter evasion). Examined dynamic routing impacts (BGP, OSPF, anycast, load balancing) and interpreted filtered hops (`*`).
-Takeaway: `traceroute` maps intermediate routing infrastructure and perimeter filtering boundaries by manipulating IP TTL fields; switching between UDP, TCP (`-T`), and ICMP (`-I`) probes allows analysts to bypass restrictive firewall rules during active network discovery.

# November 07, 2026
Focus: Active Reconnaissance — ICMP Host Discovery & `ping` Mechanics

-What I did: Investigated active host reachability testing using `ping` in TryHackMe's SOC Level 1 path. Analyzed underlying ICMP protocol mechanics, mapping ICMP Echo Request (Type 8) and ICMP Echo Reply (Type 0) exchanges. Contrasted cross-platform CLI execution flags (`ping -c` on Linux/macOS vs. `ping -n` on Windows), DNS name resolution dependencies prior to ICMP transmission, and dual-stack protocol forcing (`-4` and `-6` flags / `ping6`).
-Takeaway: `ping` provides a lightweight layer-3 reachability verification step prior to deep port scanning, though perimeter firewalls frequently drop ICMP Type 8 packets—requiring secondary TCP/UDP probing techniques when ICMP replies are blocked.   

# November 06, 2026
Focus: Active Reconnaissance — Web Browser Enumeration & Transport Layer Mechanics

-What I did: Investigated active web reconnaissance fundamentals using standard web browsers in TryHackMe's SOC Level 1 path. Evaluated transport-level communication mechanics across plain HTTP (TCP/80), HTTPS (TCP/443), and modern HTTP/3 utilizing the QUIC protocol over UDP/443 (identifiable via `h3` in browser Network developer tools). Analyzed non-standard port probing via explicit URL addressing (e.g., `:8443`, `:8080`) and assessed why standard browser traffic poses low-noise reconnaissance detection challenges for perimeter defenders.
-Takeaway: Web browsers blend naturally with legitimate user traffic, making them stealthy active recon instruments; identifying transport variations like HTTP/3 (`QUIC` over UDP/443) and targeting non-standard web ports (`8080`, `8443`) are essential steps in uncovering unindexed administrative or development interfaces.

# November 05, 2026
Focus: Passive Reconnaissance — Shodan Query Fundamentals & Global Telemetry

-What I did: Evaluated passive device exposure and service banner reconnaissance using Shodan in TryHackMe's SOC Level 1 path[cite: 1]. Practiced search query filters including `hostname:`, `org:`, `port:`, `country:`, and technology stack tags like `http.component:`[cite: 1]. Investigated target host exposure profiles (Cloudflare infrastructure, open ports, banners) and cross-referenced results using Censys.io[cite: 1]. Performed global product searches (e.g., `product:Apache`, `product:nginx`) to analyze host aggregation distributions across Top Countries and Top Ports panels[cite: 1].
-Takeaway: Shodan and Censys provide granular, zero-traffic visibility into external infrastructure, service banners, and technology stacks, allowing SOC defenders to analyze perimeter exposures without sending packets to target networks[cite: 1].

# November 04, 2026
Focus: Passive Subdomain Discovery — DNSDumpster & Certificate Transparency (CT) Logs

-What I did: Evaluated passive subdomain enumeration techniques and OSINT tools in TryHackMe's SOC Level 1 path. Investigated DNSDumpster for public DNS record aggregation, host IP geolocation mapping, and domain relationship graphing without active scanning. Deep-dived into Certificate Transparency (CT) logs using `crt.sh` (`%.tryhackme.com` wildcard queries) to extract Subject Alternative Name (SAN) fields across issued SSL/TLS certificates. Examined defensive applications including dangling DNS record monitoring and subdomain takeover prevention.
-Takeaway: Certificate Transparency logs (`crt.sh`) provide real-time, zero-traffic subdomain discovery that significantly outpaces passive DNS databases; identifying unadvertised development panels and staging environments (`dev`, `app`, `blog`) is vital for mapping an organization's true attack surface.

# November 03, 2026
Focus: Passive Reconnaissance — DNS Querying via `dig` and `nslookup`

-What I did: Investigated DNS record enumeration techniques in TryHackMe's SOC Level 1 path. Evaluated DNS query tools, contrasting legacy interactive lookup (`nslookup`) with modern, scriptable query tools (`dig`). Mapped standard DNS record types (A, AAAA, CNAME, MX, SOA, TXT) and analyzed how querying public/open resolvers (e.g., Cloudflare `1.1.1.1`) maintains a passive reconnaissance posture without generating target server log events.
-Takeaway: `dig` is the preferred tool for DNS intelligence due to default TTL output, clean Unix output formatting, and precise flag control; querying open resolvers yields essential asset telemetry (SPF/DMARC, mail routing, IP mapping) while keeping recon 100% passive.

# November 02, 2026
Focus: Reconnaissance Fundamentals — Passive vs. Active Intelligence Gathering

-What I did: Evaluated core reconnaissance methodologies in TryHackMe's SOC Level 1 path. Contrasted Passive Reconnaissance (OSINT, DNS resolvers, crt.sh transparency logs, job posting tech stacks, public repositories) with Active Reconnaissance (ICMP/ARP host discovery, Nmap/masscan port scanning, web fuzzing, direct social engineering). Analyzed detection profiles (IDS/IPS, WAF alerts) and answered exercise questions categorizing specific scenarios (Facebook employee mapping = Passive, Webserver ICMP pinging = Active, Party-based IT Admin social engineering = Active).
-Takeaway: Passive recon provides stealthy, zero-footprint OSINT without generating target log telemetry, whereas any direct host interaction (packet sending) or human engagement (social engineering/vishing) constitutes active reconnaissance.

# November 01, 2026
Focus: Penetration Testing Deliverables & Executive/Technical Reporting Standards

-What I did: Evaluated penetration test reporting fundamentals and documentation methodologies in TryHackMe's SOC Level 1 path. Analyzed essential report structure components (Cover Page, Executive Summary for non-technical stakeholders, Technical Summary for engineering leads, Prioritized Vulnerability Severity Matrix, and Detailed Exploitation/Remediation sections). Examined standardized vulnerability documentation formats using a concrete finding report (Title, Severity, Description, Step-by-Step Proof of Concept, and Defense-in-Depth Recommendations).
-Takeaway: High-quality penetration testing reporting translates technical risk into business context; findings must feature reproducible exploitation steps alongside actionable remediation guidance (e.g., secrets management and least privilege enforcement).

# October 31, 2026
Focus: Metasploit Exploitation — UnrealIRCd Backdoor & Reverse Shell

-What I did: Navigated the Metasploit Framework (`msfconsole`) workflow targeting the UnrealIRCd 3.2.8.1 backdoor vulnerability (`exploit/unix/irc/unreal_ircd_3281_backdoor`). Configured target parameters (`RHOSTS`, target port), selected the generic Unix double reverse TCP payload (`cmd/unix/reverse`), configured local listener parameters (`LHOST`, `LPORT`), and executed the exploit. Obtained an unprivileged command shell as `webmaster` and retrieved `/home/webmaster/flag.txt`. Reviewed the theoretical requirement and mechanics of upgrading basic dumb shells to interactive TTYs for commands like `su`/`sudo`.
-Takeaway: Exploiting backdoored services via Metasploit requires precise alignment of exploit module options and payload listener settings; recognizing shell interactive constraints (dumb shell vs. interactive TTY) is critical for subsequent post-exploitation operations.

# October 30, 2026
Focus: Vulnerability Analysis & Service Enumeration Workflows

-What I did: Evaluated vulnerability analysis methodologies following network scanning and service enumeration in TryHackMe's SOC Level 1 path. Practiced mapping raw Nmap service banner data to potential exploit vectors, assessing version-specific vulnerability databases, and analyzing command-line exploit lookup workflows via tools like `searchsploit` (Exploit-DB offline repository) versus OS-specific patch backporting verification (e.g., evaluating OpenSSH 9.6p1 banners).
-Takeaway: Vulnerability analysis bridges raw enumeration and risk prioritization; cross-referencing service banners with known CVE databases or offline repositories (`searchsploit`) helps distinguish theoretical or backported vendor versions from actionable exposure risks.

# October 28, 2026
Focus: Web Security - Full Attack Chain Analysis & Remediation Synthesis

-What I did: Completed the comprehensive exploit chain analysis for the RecruitX web application in TryHackMe's SOC Level 1 path. Synthesized the end-to-end intrusion kill chain: 
 1. Enumeration: Mapped technology stack (Apache, PHP, MySQL) and directory paths (`/admin`, `/api`, `/uploads`, `/reset.php`).
 2. IDOR Exploitation: Leveraged broken object-level authorization (`/profile.php?id=` and `/api/user?id=`) to enumerate user accounts and extract administrative email details.
 3. Weak Password Reset: Exploited HTTP response token disclosures at `/reset.php` to take over the administrator account.
 4. Authenticated Upload Bypass: Bypassed client-side `accept` attributes and incomplete extension blocklists using `.phtml` file uploads at `/admin/upload.php`.
 5. Remote Code Execution (RCE): Triggered PHP web shell execution within `/uploads/documents/` to establish interactive system-level shell access.
 Evaluated defensive remediations across each severity tier (server-side authorization checks, out-of-band email reset tokens, strict extension allowlisting/non-executable upload storage, and API access controls).
-Takeaway: Cyber intrusions rarely rely on a single critical vulnerability; combining low/medium informational flaws (IDOR + API leaks) with logic flaws (token exposure) creates high-impact compromise paths to full system takeover.

# October 28, 2026
Focus: Web Security - Full Attack Chain Analysis & Remediation Synthesis

-What I did: Completed the comprehensive exploit chain analysis for the RecruitX web application in TryHackMe's SOC Level 1 path. Synthesized the end-to-end intrusion kill chain: 
 1. Enumeration: Mapped technology stack (Apache, PHP, MySQL) and directory paths (`/admin`, `/api`, `/uploads`, `/reset.php`).
 2. IDOR Exploitation: Leveraged broken object-level authorization (`/profile.php?id=` and `/api/user?id=`) to enumerate user accounts and extract administrative email details.
 3. Weak Password Reset: Exploited HTTP response token disclosures at `/reset.php` to take over the administrator account.
 4. Authenticated Upload Bypass: Bypassed client-side `accept` attributes and incomplete extension blocklists using `.phtml` file uploads at `/admin/upload.php`.
 5. Remote Code Execution (RCE): Triggered PHP web shell execution within `/uploads/documents/` to establish interactive system-level shell access.
 Evaluated defensive remediations across each severity tier (server-side authorization checks, out-of-band email reset tokens, strict extension allowlisting/non-executable upload storage, and API access controls).
-Takeaway: Cyber intrusions rarely rely on a single critical vulnerability; combining low/medium informational flaws (IDOR + API leaks) with logic flaws (token exposure) creates high-impact compromise paths to full system takeover.

# October 27, 2026
Focus: Web Security - Unrestricted File Upload & Client-Side Bypass Analysis

-What I did: Investigated file upload validation controls on the RecruitX web application (`/admin/upload.php`) in TryHackMe's SOC Level 1 path. Inspected client-side HTML controls (`accept` attribute on file input elements) and demonstrated client-side restriction bypasses. Evaluated server-side extension validation mechanics, testing blocklist bypasses using alternative PHP extensions (`.phtml`) to confirm code execution within the `/uploads/documents/` directory.
-Takeaway: Relying on client-side controls (`accept` attribute) or incomplete server-side extension blocklists fails to prevent arbitrary file execution; secure upload implementations require strict allowlisting, extension re-naming, and disabling execution permissions in upload storage paths.

# October 26, 2026
Focus: Web Security - Insecure Direct Object Reference (IDOR) Analysis

-What I did: Investigated IDOR mechanics on the RecruitX web application in TryHackMe's SOC Level 1 path. Analyzed predictable object referencing via URL parameters (`/profile.php?id=6`), evaluating authorization flaws where server-side validation is absent. Formulated testing methodology to test object-level authorization by incrementing/decrementing numeric object identifiers (`id` parameter) to test for unauthorized data access.
-Takeaway: IDOR vulnerabilities occur when applications rely on user-supplied parameters to fetch internal objects without enforcing server-side authorization checks; testing sequential numeric parameters reveals broken object-level authorization flaws instantly.

# October 25, 2026
Focus: Web Security - Authentication & API Endpoint Enumeration

-What I did: Logged into the RecruitX web application via `/login.php` using test credentials (`testuser@fake.thm` / `Password123`) to establish an active session (`PHPSESSID`) and reach `/dashboard.php`. Navigated through the authenticated user interface (Open Positions, Applications, Browse Jobs, and user profile views). Initiated targeted exploration of the previously enumerated `/api` endpoint to analyze accessible REST routes and unauthenticated data exposure vectors.
-Takeaway: Authenticated session state reveals dynamic application behavior (`/dashboard.php`, `/profile.php`), while probing exposed API structures (`/api`) often highlights broken object-level authorization (BOLA) or hidden data endpoints not present in the primary UI.

# October 24, 2026
Focus: Web Security & Application Reconnaissance - RecruitX Target Assessment

-What I did: Conducted reconnaissance on the RecruitX web application target. Analyzed full Nmap port scans (`-sV -sC -p-`), identifying open services on TCP ports 22 (OpenSSH 9.6p1), 80 (Apache 2.4.58), 3306 (MySQL), and 8080 (Apache default page). Inspected HTTP headers (`PHPSESSID`) to map out a classic LAMP stack (Linux + Apache + MySQL + PHP). Performed directory enumeration via Gobuster using `directory-list-2.3-small.txt`, mapping critical operational paths including `/admin`, `/api`, `/uploads`, `/reset.php`, `/profile.php`, `/dashboard.php`, and `/config`.
-Takeaway: Combining layer-4 service detection with web directory enumeration reveals attack vectors early—particularly exposed API endpoints (`/api`), file upload directories (`/uploads`), and unauthenticated reset mechanisms (`/reset.php`).

# October 23, 2026
Focus: Endpoint Security - Malware Categories & Behavioral Scenarios

-What I did: Analyzed core malware classifications and behavioral signatures in TryHackMe's SOC Level 1 path. Evaluated primary intent, execution mechanics, and real-world specimens across nine categories: Adware (Fireball), Spyware (Hermit), Ransomware (WannaCry), Wiper (PathWiper), Command & Control (Emotet), Data Stealer (Lumma Stealer), Keylogger (Zeus), and Cryptominer (Coinhive). Examined realistic operational scenarios for SOC detection across host telemetry (e.g., unauthorized process CPU spikes, anomalous TLS out-of-band traffic, and persistent keystroke logging).
-Takeaway: Endpoint security triage relies on matching host indicators (high CPU usage, file encryption/overwriting, keystroke hooks) and network signatures (C2 beaconing, external data exfiltration) to specific malware archetypes to quickly contain threats.

# October 22, 2026
Focus: Linux Logs - Service Breaches, Auditd Process Trees, & Room Completion (100%)

-What I did: Completed Tasks 4, 5, and 6 in TryHackMe's "Linux Logs" room, finishing the module (100%). Investigated root account SSH intrusion indicators (successful password login from IP `91.224.92.79`), command injection in web applications (`/opt/trypingme/main.py`), and process tree construction via `auditd` telemetry (`ausearch -i -x whoami` -> PPID `1018` -> PID `577` Python application execution spawning a Python reverse shell). Analyzed supply chain compromise patterns and process tree analysis as a universal detection control.
-Takeaway: Tracing execution chains via `auditd` process tree construction (`ausearch -i --pid`/`--ppid`) bridges web-layer command injection (e.g., ping forms) with endpoint post-exploitation binaries, providing deterministic evidence of service compromise.

# October 21, 2026
Focus: Linux Logs - Process Tree Construction & Service Breach Tracing (`auditd`)

-What I did: Evaluated process tree analysis techniques in TryHackMe's "Linux Logs" room to trace initial access and post-exploitation service breaches. Used `auditd` commands (`ausearch -i -x command` to locate execution, `ausearch -i --pid <PPID>` to walk up parent processes to PID 1, and `ausearch -i --ppid <PID>` to enumerate child processes). Reconstructed an exploitation chain demonstrating how an web application (`/opt/mywebapp/app.py`, PID 3898) spawned `/bin/sh` child processes to execute reconnaissance (`whoami`, `ls -la`) and secondary payloads (`curl ... | sh`). Applied process tree walking to investigate the TryPingMe breach scenario.
-Takeaway: When application logs are absent or sanitized, process tree analysis via audit telemetry provides a reliable, universal approach to trace command lineage back to compromised parent services.

# October 20, 2026
Focus: Linux Logs - SSH Initial Access & External Remote Services (T1133)

-What I did: Investigated Linux Initial Access mechanisms focusing on exposed SSH services in TryHackMe's "Linux Logs" room. Analyzed MITRE ATT&CK T1133 (External Remote Services) attack vectors, contrasting key-based compromise risks (leaked private keys in repositories/automation servers, credential stealers) with password-based vulnerability vectors (weak temporary passwords, exposed legacy instances, automated botnet brute-forcing). Reviewed real-world threat group campaigns (e.g., Outlaw group) and advanced exposure risks (SSH server CVEs and session hijacking).
-Takeaway: SSH is the dominant perimeter exposure vector on Linux infrastructure; detecting SSH-based Initial Access requires monitoring authentication logs for high-frequency password brute-force patterns and key-based session origin anomalies.

# October 19, 2026
Focus: Linux Logs - Audit Daemon (auditd) & Runtime System Call Monitoring

-What I did: Explored kernel-level runtime auditing using `auditd` in TryHackMe's "Linux Logs" room. Analyzed ruleset configuration (`/etc/audit/rules.d/`), investigated real-time audit logs via `ausearch -i`, and dissected multi-line syscall event structures (`PROCTITLE`, `CWD`, `PATH`, and `SYSCALL`). Processed key identification fields including process tree identifiers (`pid`, `ppid`), session tracking (`tty`), executable paths (`exe`), rule keys (`key`), and user privilege escalation indicators (`auid` audit user vs `uid` effective execution user). Compared `auditd` with alternative Linux endpoint detection tools (Sysmon for Linux, Falco for container workloads, Osquery, and commercial EDRs).
-Takeaway: `auditd` provides granular syscall visibility into process creation (`execve`) and critical file modification (`openat`/`write`), making `auid` vs `uid` tracking vital for detecting privilege escalation and post-exploitation activity on Linux endpoints.

# October 18, 2026
Focus: Linux Logs - Generic System Logs & App-Specific Logging

-What I did: Deepened analysis of system and application log structures in TryHackMe's "Linux Logs" room. Evaluated generic Linux system logs (`/var/log/kern.log`, `/var/log/syslog` / `messages`, Debian package logs `/var/log/dpkg.log` / `apt`, and RHEL package logs `/var/log/dnf.log` / `yum.log`). Examined application-specific logging telemetry with a focus on Nginx web server access logs (`/var/log/nginx/access.log`), mapping HTTP request lines, status codes (e.g., 200, 302 redirect, 403 forbidden), response sizes, and client source IPs.
-Takeaway: Combining generic system telemetry with application-specific logs (e.g., Nginx, database, mail, container) allows SOC analysts to correlate web-based intrusion attempts with underlying host and kernel activity.

# October 17, 2026
Focus: Linux Logs - Log Format, `/var/log` Architecture, & Filtering

-What I did: Investigated Linux system logging mechanisms in TryHackMe's "Linux Logs" room. Evaluated plain-text file storage in `/var/log/` (e.g., `/var/log/syslog`, `/var/log/auth.log`, `/var/log/kern.log`), analyzed log structure differences compared to binary Windows EVTX logs, and practiced command-line log discovery/filtering techniques using `grep` (including recursive search `grep -R -E "auth|login|session" /var/log`).
-Takeaway: Unlike structured Windows Event logs, default Linux logs are plain-text and distribution-dependent; mastering CLI tools (`grep`, `awk`, `cat`, `less`) across `/var/log` enables rapid identification of system events, cron jobs, and authentication attempts.

# October 16, 2026
Focus: Linux Logs - Introduction & Environment Setup

-What I did: Started the "Linux Logs" room in TryHackMe's SOC Level 1 path. Reviewed core learning objectives covering Linux authentication, runtime, and system logs, log analysis CLI tools/commands, and `auditd` event monitoring across on-premises and cloud-native containerized workloads. Initialized the target lab machine environment.
-Takeaway: Linux log analysis requires familiarity with both traditional file-based logs (`/var/log`) and systemd journal telemetry, alongside audit daemon (`auditd`) rules to trace root activities, authentication events, and process execution.

# October 15, 2026
Focus: Windows Initial Access - Phishing, USB Vectors, & Room Conclusion (100%)

-What I did: Completed the remaining tasks and wrapped up the "Windows Initial Access" room in TryHackMe's SOC Level 1 path (100% completion). Analyzed Initial Access via Phishing (T1566) and Removable Media/USB (T1091), alongside process execution signatures (e.g., LNK payload execution).
-Takeaway: Detecting early-stage Windows breaches requires dual-pivot telemetry: exposed service intrusions (RDP/SMB) map directly to Event IDs 4624/4625, while user-driven vectors (Phishing/USB) rely on Sysmon Event ID 1 process trees to trace malicious child process execution.

# October 14, 2026
Focus: Windows Initial Access - Phishing, Removable Media, & Threat Actor TTPs

-What I did: Deepened analysis of user-driven Windows Initial Access vectors in TryHackMe's "Windows Initial Access" room. Evaluated MITRE ATT&CK techniques T1566 (Phishing via malicious links/attachments) and T1091 (Replication Through Removable Media via USB drop attacks). Reviewed modern Initial Access tendencies and real-world campaign telemetry across major ransomware groups (e.g., Medusa, Akira) leveraging both edge-exposed service exploitation and user-driven execution vectors.
-Takeaway: Even isolated workstations remain vulnerable to Initial Access via social engineering and physical vectors; SOC monitoring strategies must account for multi-stage threat actor TTPs across both perimeter boundaries and endpoint user execution.

# October 13, 2026
Focus: Windows Event Logs - Room Completion & Module Wrap-Up (100%)

-What I did: Completed the "Windows Event Logs" room in TryHackMe's SOC Level 1 path. Consolidated key analytical takeaways across Windows authentication telemetry (4624/4625), Logon ID and PID correlation for attack chain reconstruction, advanced endpoint visibility via Sysmon process creation monitoring (Event ID 1), and PowerShell script-block logging.
-Takeaway: Correlating authentication IDs with endpoint process trees and PowerShell command-line logs provides the necessary context to map out initial access execution and lateral movement.

# October 12, 2026
Focus: Windows Event Logs - Process Monitoring (Sysmon Event ID 1 & 4688)

-What I did: Investigated process creation monitoring in TryHackMe's "Windows Event Logs" room. Compared Security Log Event ID 4688 with Sysmon Event ID 1 (Process Creation), evaluating critical telemetry fields: Process Info (PID, Image Path, Command Line), Parent Process Context (building process trees/attack chains), Binary Metadata (PE hashes, signatures), and User Context (Logon ID linkage). Located Sysmon logs in Event Viewer under `Applications and Services Logs -> Microsoft -> Windows -> Sysmon -> Operational`.
-Takeaway: Process creation logs bridge the gap between authentication alerts and endpoint execution; analyzing parent-child process relationships (e.g., MS Office spawning PowerShell) provides immediate visibility into post-exploitation initial access vectors.

# October 11, 2026
Focus: Windows Initial Access - Exposed Services vs. User-Driven Vectors

-What I did: Initiated the Windows Initial Access module in TryHackMe's SOC Level 1 path. Evaluated the core taxonomies of Initial Access mechanisms across Exposed Services (MITRE ATT&CK T1133: External Remote Services via RDP/SSH/VNC; T1190: Exploit Public-Facing Application) and User-Driven Vectors (MITRE ATT&CK T1566: Phishing attachments/links; T1091: Replication Through Removable Media).
-Takeaway: Initial Access strategies divide cleanly into active exploitation of perimeter-exposed listening ports and social-engineering vectors targeting internal workstations; defenders must monitor both perimeter edge logs and endpoint execution indicators to detect early entry.

# October 10, 2026
Focus: Windows Event Logs - Authentication Logs (4624 & 4625) & Practical Analysis

-What I did: Deepened analysis of Windows Security logs in TryHackMe's "Windows Event Logs" room, evaluating Event ID 4624 (Successful Logon) and Event ID 4625 (Failed Logon). Examined key logon types (Type 3 Network via NLA, Type 10 RemoteInteractive/RDP), logon parameters (Logon ID, Subject/Target User, Workstation Name, Source IP), and RDP brute force detection indicators. Analyzed the `Practice-Security.evtx` dataset to investigate an active RDP brute force attack targeting `THM-PC`.
-Takeaway: Detecting RDP compromise requires correlating high-frequency Event ID 4625 brute-force failures from an untrusted source IP with a subsequent Event ID 4624/Type 10 success event sharing the same source IP and target account.

# October 9, 2026
Focus: Windows Event Logs - Logging Overview & Event Viewer Anatomy

-What I did: Initiated the Windows Event Logs module in TryHackMe's SOC Level 1 path. Studied the fundamentals of Windows logging architectures, examining binary `.evtx` log structures (`C:\Windows\System32\winevt\Logs`), Event Viewer navigation (`eventvwr`), log sources (Application vs. Security), key log attributes (System Timestamp, Event IDs like 4625 for failed logins, Keywords), and filtering controls.
-Takeaway: Windows logs are stored in binary EVTX format and rely on structured Event IDs; mastering log categories and Event Viewer XML/plaintext filtering is essential for triage, threat hunting, and incident response timelines.

# October 8, 2026
Focus: Detecting Web Attacks - Room Completion & Module Wrap-Up (100%)

-What I did: Successfully wrapped up the "Detecting Web Attacks" room in TryHackMe's SOC Level 1 path (100% completion). Summarized core detection strategies spanning client-side/server-side attack vectors, log-based access analysis, network traffic packet capture inspection, and Web Application Firewall (WAF) rule sets.
-Takeaway: Correlating indicators across web access logs, raw packet captures, and WAF alert feeds eliminates alert silos, enabling SOC analysts to reconstruct complete web attack timelines from initial scanning to exploitation and exfiltration.

# October 7, 2026
Focus: Detecting Web Attacks - Web Application Firewalls (WAFs) & Mitigation Rules

-What I did: Analyzed Web Application Firewall (WAF) mitigation mechanisms in TryHackMe's "Detecting Web Attacks" room. Evaluated WAF rule categories (Signature/Payload Blocking, Known Malicious IP/Threat Intel Reputation, Custom URI Rules, and Rate-Limiting), challenge-response mechanisms (CAPTCHA for bot traffic mitigation), and automated threat intelligence feed integrations (OWASP Top 10 rule sets, CVE protection, and botnet/VPN IP curation).
-Takeaway: WAFs serve as layer-7 gatekeepers capable of inspecting full TLS-decrypted HTTP payloads; combining automated signature feeds with custom heuristic rules blocks malicious tools (e.g., SQLMap User-Agents) without impacting legitimate web traffic.

# October 6, 2026
Focus: Detecting Web Attacks - Log-Based Detection & TryBankMe Investigation

-What I did: Analyzed log-based detection fundamentals in TryHackMe's "Detecting Web Attacks" room. Evaluated access log formats (Client IP, Timestamp, HTTP Status Codes, Response Size, Referrer, User-Agent), studied log signatures across directory fuzzing, HTTP POST brute-forcing, and SQL injection (SQLi), and noted structural log limitations (omission of POST request bodies/payloads). Initialized investigation of the `access.log` dataset for the TryBankMe incident on the Desktop.
-Takeaway: Web access logs provide critical forensic timelines (mapping directory enumeration and authentication redirects), but full request payload visibility—especially HTTP POST parameters—requires layer-7 packet captures or WAF logs.

# October 5, 2026
Focus: Web Security Monitoring - Detecting Web Attacks (Introduction & Setup)

-What I did: Started the "Detecting Web Attacks" room in TryHackMe's SOC Level 1 path (Web Security Monitoring module). Reviewed core learning objectives focusing on client-side/server-side web attack vectors, log-based vs. network traffic-based detection methods, and Web Application Firewall (WAF) rule analysis.
-Takeaway: Detecting web attacks requires combining log analysis (HTTP request/response status, URI parameters) and packet capture inspection (Wireshark layer-7 analysis) to accurately identify OWASP Top 10 web exploit attempts.

# October 4, 2026
Focus: Web Security Essentials - Room Conclusion & Module Wrap-Up (100%)

-What I did: Wrapped up the "Web Security Essentials" room (SOC Level 1 > Web Security Monitoring), reviewing the shift from legacy desktop applications to web-based architectures, core web request/server dynamics, high-risk exposure vectors targeting sensitive data/databases, and perimeter/host defense-in-depth strategies.
-Takeaway: Web security monitoring demands end-to-end visibility across layer-7 application payloads, server-side infrastructure behavior, and endpoint security controls to detect initial exploitation attempts before they escalate into wider infrastructure breaches.

# October 3, 2026
Focus: Web Security Essentials - Practical Hands-On Scenario (100%)

-What I did: Successfully completed the practical hands-on scenario for securing "Secure-A-Site" across three critical architectural tiers in TryHackMe's "Web Security Essentials" room: Web Application (THM{APPLICATION_SECURED_8371}), Web Server (THM{SERVER_PROTECTED_9120}), and Host Machine (THM{HOST_HARDENED_4059}). Reached 100% completion for the room.
-Takeaway: Effective web security demands a defense-in-depth approach where application-level controls (HTTPS, secure cookies, input validation), server perimeter protections (WAF rules, directory restrictions, rate limiting), and host-level hardening (firewalls, AV endpoints, minimal service exposure) work in unison.

# October 2, 2026
Focus: Web Security Essentials - Defense Systems (CDNs, WAFs, & Antivirus)

-What I did: Examined core perimeter and endpoint defense systems in TryHackMe's "Web Security Essentials" room (Task 5). Analyzed Content Delivery Network (CDN) security architectures (IP masking, DDoS mitigation, TLS enforcement, WAF integration), Web Application Firewall (WAF) deployment modes (Cloud Reverse Proxy, Host-based, Network-based) and detection mechanisms (Signature, Heuristic, Anomaly/Behavioral, IP Reputation), and endpoint Antivirus (AV) controls for mitigating malicious web file uploads.
-Takeaway: Robust web application security requires a defense-in-depth model where CDNs buffer origin servers from volumetric attacks, WAFs filter malicious layer-7 payloads, and AV endpoints catch post-exploitation tools or web shells that bypass perimeter inspection.

# October 1, 2026
Focus: Web Security Essentials - Milestone Progress (71%)

-What I did: Reached 71% progress in TryHackMe's "Web Security Essentials" room (SOC Level 1 > Web Security Monitoring). Completed core tasks covering web application fundamentals, web infrastructure components, defensive architectures, and security controls for protecting web environments.
-Takeaway: Securing modern web architectures requires defense-in-depth across client-server infrastructure, web application firewalls (WAFs), transport-layer encryption, and secure session management to safeguard against public-facing attack vectors.

# September 30, 2026
Focus: Web Application Security - Desktop-to-Web Paradigm Shift & Risk Vectors

-What I did: Investigated the security tradeoffs associated with the historical evolution from desktop to web-based applications, SaaS, and cloud architectures. Evaluated web app exposure vectors from both owner perspectives (24/7 exposure, database connectivity) and user perspectives (credential exposure, browser compromise), analyzing real-world breaches (Equifax 2017 Apache Struts vulnerability, Capital One 2019 WAF SSRF/cloud misconfiguration).
-Takeaway: Web applications serve as primary attack surfaces because they are continuously exposed to public networks and bridge external client interactions with critical back-end infrastructure and cloud databases.

# September 29, 2026
Focus: Network Discovery - Scan Types & Kibana Log Analysis

-What I did: Evaluated fundamental host/port scanning mechanics in TryHackMe's Network Discovery room, covering Ping Sweeps (ICMP Echo Request/Reply), TCP SYN Scans (stealth half-open handshake), and UDP Scans (relying on ICMP Port Unreachable or timeout heuristics). Configured Kibana (`http://MACHINE_IP:5601`) to index `All logs` for query-based scan type identification.
-Takeaway: Understanding transport and network layer scan signatures—such as incomplete TCP handshakes or ICMP unreachable cascades—enables precise query filtering in SIEM dashboards like Kibana to isolate scanning behavior from authorized vulnerability assessments.

# September 28, 2026
Focus: Network Discovery - Horizontal, Vertical, & Mixed Scanning Detection

-What I did: Deepened analysis of network discovery techniques in TryHackMe's Network Discovery room, focusing on log detection criteria for Horizontal Scans (same SRC IP, single DST port, multiple DST IPs), Vertical Scans (same SRC IP, single DST IP, multiple DST ports), and hybrid Mixed Scanning strategies.
-Takeaway: Detecting mixed horizontal and vertical scanning requires multi-dimensional log grouping—filtering on source IP while tracking distinct counts for both destination IP addresses and destination ports over specific time windows.

# September 27, 2026

Focus: Network Discovery - Horizontal vs. Vertical Port Scanning

-What I did: Investigated port scanning methodologies in TryHackMe's Network Discovery room, distinguishing between Horizontal Scanning (single port across multiple destination IPs, e.g., WannaCry SMB/445 sweeps) and Vertical Scanning (multiple ports on a single destination IP for host footprinting).
-Takeaway: Correlating log event cardinality identifies scan tactics—fixed destination port with varying destination IPs indicates a horizontal attack sweep, while fixed destination IP with varying destination ports indicates targeted vertical host reconnaissance.
# September 26, 2026
Focus: Network Discovery - External vs. Internal Log Analysis

-What I did: Completed the hands-on log analysis task in TryHackMe's Network Discovery room, analyzing exported SIEM CSV datasets (`log-session-1.csv` & `log-session-2.csv`). Filtered network sessions to identify external scanning probes from public IP `203.0.113.25` and counted `100` distinct internal scanning log entries from a compromised host.
-Takeaway: Analyzing session counts and traffic directionality (external-to-internal vs. internal-to-internal) provides immediate contextual visibility to separate low-severity perimeter probing from high-severity internal discovery.

# September 25, 2026
Focus: Network Discovery - External vs. Internal Scanning Analysis

-What I did: Analyzed external vs. internal network discovery vectors in TryHackMe's Network Discovery room using exported SIEM CSV log files (`log-session-1.csv`). Mapped external scanning to MITRE ATT&CK Reconnaissance (low severity, perimeter defense/blocking) and internal scanning to MITRE ATT&CK Discovery (high severity, active host compromise/incident escalation).
-Takeaway: Differentiating source/destination IP scopes (public vs. private) establishes alert severity—internal-to-internal port scanning signals post-compromise lateral movement preparation requiring immediate host containment and incident response.

# September 24, 2026
Focus: Network Discovery - Introduction & Core Mechanics

-What I did: Initiated the Network Discovery room in TryHackMe's SOC Level 1 path. Examined the core principles of target reconnaissance, studying why adversaries perform network discovery and how SOC analysts identify early-stage scanning, host discovery, and port enumeration across enterprise networks.
-Takeaway: Network discovery is one of the earliest visible indicators of adversary activity; detecting reconnaissance patterns allows defenders to implement proactive perimeter blocks before initial exploitation takes place.

# September 23, 2026
Focus: Network Traffic Basics - Room Completion (100%)

-What I did: Completed the "Network Traffic Basics" room on TryHackMe (100%), wrapping up foundational concepts on enterprise network architecture, perimeter security boundaries, traffic baselining, and SOC triage workflows.
-Takeaway: Enterprise defense relies on monitoring the network perimeter boundary across firewalls, Active Directory, application servers, and endpoints to detect early-stage scanning, brute-forcing, and unauthorized traffic before lateral movement occurs.

# September 22, 2026
Focus: Network Traffic Analysis - Incident Scenario Log Analysis

-What I did: Analyzed a full month of perimeter logs (`firewall.log`, `ids_alerts.log`, `vpn_auth.log`) for Initech Corp in TryHackMe's Network Traffic Analysis challenge. Traced the complete intrusion lifecycle: external reconnaissance (`198.51.100.92`), VPN credential brute-forcing against service accounts (`svc_vpn`), initial access with assigned ephemeral IP (`10.8.0.62`), internal SMB lateral movement to `10.0.0.20` (`FINANCE-SRV1`), persistent C2 beaconing on port 4444, and HTTP POST data exfiltration on ports 80/8080.
-Takeaway: Correlating log sources across firewall, IDS, and VPN auth logs allows SOC analysts to reconstruct full attack chains from initial probing to lateral movement and exfiltration.

# September 21, 2026
Focus: Network Traffic Basics - Perimeter Log Analysis & Attack Patterns

-What I did: Analyzed perimeter log samples (`firewall.log`, `waf.log`, `vpn.log`) in Task 6 of TryHackMe's "Network Traffic Basics" room. Identified key attack patterns: port scanning (`203.0.113.10`), web application attacks via WAF rule blocks (`198.51.100.200`), and VPN credential brute-forcing (`203.0.113.50`).
-Takeaway: Correlating event patterns across perimeter devices differentiates benign noise from active threats—scanning exhibits 1-to-many port connections, brute-forcing shows high-volume authentication failures, and C2 exhibits fixed-interval beaconing.

# September 20, 2026
Focus: Network Traffic Basics - Splunk Integration & Perimeter Log Investigation

-What I did: Initialized the TryHackMe practical lab environment for Network Traffic Basics. Configured local VM access to inspect ingested perimeter log sources within the Splunk Web interface (`http://MACHINE_IP:8000`) and the `Perimeter_logs` desktop directory for Task 7 incident investigation.
-Takeaway: Ingesting raw network and perimeter logs into a SIEM like Splunk allows rapid indexing, cross-protocol correlation, and efficient query-based threat hunting during network traffic analysis.

# September 19, 2026
Focus: Network Traffic Basics - Milestone Progress (90%)

-What I did: Reached 90% completion in TryHackMe's "Network Traffic Basics" room (SOC Level 1 > Network Traffic Analysis). Completed core tasks covering NTA fundamentals, primary motives for traffic analysis, layer-by-layer packet observation, network traffic sources/flows, and traffic capture mechanisms.
-Takeaway: Mastered foundational network monitoring mechanisms across TAP/SPAN access methods, flow log generation, and full packet inspection strategies to establish baseline traffic behavioral profiles in SOC environments.

# September 18, 2026
Focus: Network Traffic Analysis - TCP/IP Layer Encapsulation & Inspection

-What I did: Analyzed protocol headers across the four TCP/IP stack layers (Application, Transport, Internet, Link) in TryHackMe's Network Traffic Analysis room. Inspected HTTP application payloads (`Content-Length: 10485760`), detected TCP session hijacking via abnormal sequence number jumps, identified IP fragmentation overlaps, and analyzed MAC spoofing in gratuitous ARP poisoning attacks.
-Takeaway: Full packet captures (PCAP) provide deep header and payload visibility—such as sequence numbers, fragment offsets, and raw application bytes—that high-level log outputs sanitize or omit.

# September 17, 2026
Focus: Network Traffic Analysis - DNS Tunneling & C2 Inspection

-What I did: Analyzed the fundamental necessity of Network Traffic Analysis (NTA) in SOC operations on TryHackMe. Inspected raw DNS packet captures for host `192.168.1.16` (`WIN-016`), identifying C2 beaconing via high-frequency subdomain generation and base64-encoded command extraction within TXT record responses (`SSBsb3ZlIHlvdXIgY3VyaW91c2l0eQ==` -> `I love your curiosity`).
-Takeaway: Standard firewall and DNS logs only capture high-level metadata (query/QTYPE); full packet analysis is required to inspect payload contents and uncover covert channels like DNS tunneling and C2 instruction streams.

# September 16, 2026
Focus: Phishing Emails in Action - Room Completion (88% -> 100%)

-What I did: Completed all practical investigation tasks (Tasks 1 through 7) in TryHackMe's "Phishing Emails in Action" room, reaching 88% overall room progress prior to the final conclusion task. Analyzed phishing scenarios covering order cancellations, package tracking, multi-stage document downloads, account holds, recent purchase lures, and scheduled shipment notifications.
-Takeaway: Analyzing diverse phishing scenarios reinforces key threat patterns—such as spoofed sender domains, artificial urgency, hidden redirects, and credential harvesting landing pages—improving rapid triage capabilities for SOC analysis.


# September 15, 2026
Focus: Phishing Analysis - Multi-Stage Redirection & Credential Harvesting

-What I did: Investigated multi-stage redirection phishing campaigns within TryHackMe's Email Analysis room. Analyzed tactics including artificial urgency (same-day expiration), multi-brand impersonation (OneDrive/Adobe/Microsoft), URL redirection chains to bypass secure email gateways (SEGs), and fake authentication portals designed for credential harvesting.
-Takeaway: Attackers chain trusted document-sharing platforms with multi-stage redirects to bypass static email filters; security controls must evaluate post-click redirection paths and domain reputation beyond the initial email link.



# September 14, 2026
Focus: Phishing Emails in Action - Package Tracking Analysis (33%)

-What I did: Reached 33% progress in TryHackMe's Phishing Emails in Action room by analyzing Task 3 (Track Your Package). Examined shipping notification phishing vectors including spoofed distribution center sender addresses, tracking pixel deployment for recipient validation, and malicious link manipulation.
-Takeaway: Attackers combine tracking pixels with domain spoofing to confirm active mailboxes and lure users into payload delivery via fake package updates.

# September 14, 2026
Focus: Phishing Emails in Action - Package Tracking Analysis (33%)

-What I did: Reached 33% progress in TryHackMe's Phishing Emails in Action room by analyzing Task 3 (Track Your Package). Examined shipping notification phishing vectors including spoofed distribution center sender addresses, tracking pixel deployment for recipient validation, and malicious link manipulation.
-Takeaway: Attackers combine tracking pixels with domain spoofing to confirm active mailboxes and lure users into payload delivery via fake package updates.

# September 13, 2026
Focus: Email Analysis - Malicious Email Types & Phishing Anatomy

-What I did: Evaluated malicious email categories within TryHackMe's Email Analysis module, distinguishing between Spam, Malspam, Phishing, Spear Phishing, Whaling, Smishing, and Vishing. Analyzed social engineering indicators including sender address spoofing, artificial urgency, brand impersonation, generic greetings, hidden/shortened links, and executable payload attachments.
-Takeaway: Identifying structural phishing indicators—such as display name vs. envelope address mismatches and obfuscated URLs—enables rapid triage of incoming email security alerts.

# September 12, 2026
Focus: Email Analysis - Email Body & HTML Source Inspection

-What I did: Investigated email body structures, HTML formatting, and embedded media handling in TryHackMe's Email Analysis room. Inspected raw message code to uncover hidden HTML links, blocked remote image tags, and base64-encoded file attachments identified via `Content-Type`, `Content-Disposition`, and `Content-Transfer-Encoding` headers.
-Takeaway: Inspecting raw HTML sources and attachment encoding headers enables analysts to extract obfuscated URLs and safely reconstruct suspicious attachments without relying on client-side rendering.

# September 11, 2026
Focus: Email Analysis - Email Headers & Raw Message Inspection

-What I did: Investigated email metadata structures in TryHackMe's Email Analysis room using Thunderbird to analyze raw `.eml` samples (`email1.eml`). Inspected raw message sources (`Ctrl + U`) to extract critical header fields including From, To, Reply-To, Subject, Date, and originating IP addresses.
-Takeaway: Analyzing raw message headers reveals hidden delivery metadata and originating IP addresses that standard email client interfaces obscure, enabling SOC analysts to verify true sender identity during phishing triage.

# September 10, 2026
Focus: Email Analysis - Email Protocols & Transport Journey

-What I did: Analyzed core email transfer and retrieval protocols on TryHackMe, examining SMTP for mail transmission alongside POP3 (local download/deletion) and IMAP (server synchronization). Mapped end-to-end email routing, covering DNS MX record lookups, mail server delivery, and client mailbox retrieval.
-Takeaway: Distinguishing between transmission (SMTP) and retrieval (POP3/IMAP) protocols is critical when tracing mail header hops and auditing email logs during phishing incident response.

# September 9, 2026
Focus: Email Analysis - Anatomy of an Email Address

-What I did: Started the Email Analysis module on TryHackMe, studying the core structure and RFC-standard components of email addresses (Username, @ delimiter, and Domain Name). Evaluated how basic parsing of mailbox identification and destination mail server routing forms the baseline for phishing investigations.
-Takeaway: Understanding recipient routing fundamentals is essential for identifying spoofing anomalies, display name deceptions, and domain typosquatting during initial phishing triage.

# September 8, 2026
Focus: Unified Kill Chain - Room Completion (100%)

-What I did: Completed the Unified Kill Chain room on TryHackMe (100%), finalizing the study of all 18 phases across Initial Access, Foothold, and Action on Objectives ("Out" goals). Evaluated how the UKC framework complements Lockheed Martin's Cyber Kill Chain and MITRE ATT&CK in identifying risk and reconstructing attack paths.
-Takeaway: Mastered the UKC framework to systematically model end-to-end adversary behavior, improving SOC alert reconstruction and threat modeling across modern, non-linear intrusion scenarios.

# September 5, 2026
Focus: Unified Kill Chain (UKC) - Phase Identification Questions

-What I did: Answered comprehension questions covering Unified Kill Chain (UKC) phases on TryHackMe. Correctly mapped tactics including email phishing, social engineering password resets, C2 infrastructure setup during Weaponization, Exploitation, Pivoting between targets, and maintaining access via Persistence.
-Takeaway: Categorizing individual adversary actions into standardized UKC phases reinforces rapid incident response triage and aids in mapping detection rules to specific threat behaviors.

# September 5, 2026
Focus: Unified Kill Chain (UKC) - Phase Identification Questions

-What I did: Answered comprehension questions covering Unified Kill Chain (UKC) phases on TryHackMe. Correctly mapped tactics including email phishing, social engineering password resets, C2 infrastructure setup during Weaponization, Exploitation, Pivoting between targets, and maintaining access via Persistence.
-Takeaway: Categorizing individual adversary actions into standardized UKC phases reinforces rapid incident response triage and aids in mapping detection rules to specific threat behaviors.

# September 4, 2026
Focus: Unified Kill Chain (UKC) - Initial Access & Foothold Phases

-What I did: Analyzed the Initial Access phase group of the Unified Kill Chain framework on TryHackMe, spanning Reconnaissance, Weaponization, Social Engineering, Exploitation, Persistence, Defense Evasion, Command & Control, and Pivoting. Mapped each operational phase to corresponding MITRE ATT&CK Tactics (TA0043, TA0001, TA0002, TA0003, TA0005, TA0011, TA0008).
-Takeaway: Analyzing initial foothold phases through the UKC model highlights how adversaries layer defense evasion and persistence alongside C2 and pivoting, allowing blue teams to disrupt intrusion paths before lateral movement occurs.

# September 3, 2026
Focus: Unified Kill Chain (UKC) - Framework Overview

-What I did: Analyzed Paul Pols' Unified Kill Chain (UKC) framework and its 18 phases, comparing its modern scope against traditional models like Lockheed Martin's Cyber Kill Chain and MITRE ATT&CK. Evaluated the model's non-linear, iterative approach to post-exploitation, pivoting, and adversary intent.
-Takeaway: The UKC accurately reflects real-world operational threats by modeling iterative attack loops—such as post-exploitation pivoting and secondary reconnaissance—where static, linear frameworks fail.

# September 2, 2026
Focus: Threat Modeling Concepts & Frameworks

-What I did: Studied threat modeling principles within cybersecurity environments, focusing on asset identification, vulnerability assessment, remediation planning, and SDLC policy implementation. Evaluated risk frameworks such as STRIDE, DREAD, and CVSS to map attack surfaces alongside the Unified Kill Chain (UKC).
-Takeaway: Proactive threat modeling translates technical vulnerabilities into operational risk, enabling security teams to implement preventative SDLC controls and prioritize defensive engineering effort before exploitation occurs.

# September 1, 2026
Focus: Cyber Kill Chain - Introduction & Fundamental Concepts

-What I did: Reviewed the core foundational concepts of the Cyber Kill Chain framework on TryHackMe. Analyzed how military intrusion models translate to offensive cybersecurity methodologies and defensive strategy alignment to disrupt adversary operations.
-Takeaway: Understanding the sequential stages of an adversary's intrusion path allows blue teams to map defensive controls at each layer, enabling early detection and active disruption before attackers achieve their primary objectives.

# August 31, 2026
Focus: Cyber Kill Chain - Practical Scenario Analysis (Target Breach)

-What I did: Applied Cyber Kill Chain framework mapping to the historical 2013 Target data breach practical scenario on TryHackMe. Mapped attack vectors across stages including spearphishing attachments, public-facing exploits, dynamic linker hijacking, PowerShell execution, fallback C2 channels, and local system data collection.
-Takeaway: Mapping complex real-world breaches into specific Kill Chain phases enables SOC analysts to identify defensive gaps, understand adversary progression, and implement layered controls across the intrusion lifecycle.

# August 30, 2026
Focus: Cyber Kill Chain - Actions on Objectives

-What I did: Analyzed Phase 7 (Actions on Objectives) of the Cyber Kill Chain room on TryHackMe. Evaluated post-exploitation activities including credential harvesting, privilege escalation, lateral movement, data exfiltration, and adversary tactics like destroying Windows Shadow Copies to prevent system recovery.
-Takeaway: The final phase of the Cyber Kill Chain represents impact; monitoring for volume shadow copy deletion (`vssadmin delete shadows`) is critical to early detection of ransomware or destruction attempts before data loss occurs.

# August 29, 2026
Focus: Cyber Kill Chain - Command & Control (C2)

-What I did: Analyzed Phase 6 (Command and Control / C2) of the Cyber Kill Chain room on TryHackMe. Evaluated modern beaconing mechanisms across common egress channels including HTTP/HTTPS (ports 80/443) and DNS Tunneling, comparing them to legacy detection vectors like IRC.
-Takeaway: Adversaries leverage high-volume legitimate protocols (HTTP/S, DNS) for C2 beaconing to blend with regular network noise; detecting C2 requires identifying subtle periodicity and anomalous payload patterns in outbound traffic.

# August 28, 2026
Focus: Git Detached HEAD & Aborted Rebase Recovery

-What I did: Recovered from a stuck `rebase-merge` state and detached HEAD state in `~/VS Code/Github/Logbook`. Aborted the interrupted rebase session (`git rebase --abort`), checked back into the `main` branch, and successfully rebased and pushed local commits to the remote repository.
-Takeaway: When Git enters a stuck rebase state or detached HEAD, aborting the active rebase (`git rebase --abort`) before pulling allows a safe return to the target tracking branch.
