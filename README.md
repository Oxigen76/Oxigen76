<picture>
  <source media="(max-width: 600px)" srcset="assets/banner-mobile.png">
  <img src="assets/banner.png" alt="Dragoș Victor — Cybersecurity Graduate. Security monitoring, SIEM and log analysis." width="100%">
</picture>

I’m a Computing Technologies graduate in Berkshire, UK, looking for a **graduate or junior SOC analyst role**. My practical projects cover security monitoring, Windows event analysis, network segmentation and access control. I document what went wrong, how I investigated it and how I verified each fix.

[Security&nbsp;Labs](#user-content--featured-security-labs)&nbsp;· [Research](#user-content--research--technical-writing)&nbsp;· [Technical&nbsp;Skills](#user-content--technical-skills)&nbsp;· [Certifications](#user-content--education--certifications)&nbsp;· [University&nbsp;Projects](#user-content--university-projects)&nbsp;· [Contact](#user-content--contact)

## <img src="assets/sections/labs.svg" width="20" alt=""> Featured Security Labs

### Active Directory & Splunk on AWS

![AWS](assets/badges/aws.svg) ![Splunk](assets/badges/splunk.svg) ![Active Directory](assets/badges/active-directory.svg) ![Windows Server](assets/badges/windows-server.svg) ![SPL](assets/badges/spl.svg)

I collected Windows event logs from a small Active Directory domain in Splunk, separated them by log type and built a dashboard to check whether each host was sending data.

🟡 **In progress** · Log collection and the dashboard are working. Sysmon and detection rules are planned.

<p><a href="https://github.com/Oxigen76/active-directory-splunk-lab"><picture>
  <source media="(max-width: 600px), (min-width: 768px) and (max-width: 970px)" srcset="assets/windows-ingestion-health-mobile.png">
  <img width="100%" src="assets/windows-ingestion-health.png" alt="Splunk logon chart. Event 4624 counts over 24 hours were 809 on Win-DC01 and 9 on Win-Test.">
</picture></a></p>

[View project](https://github.com/Oxigen76/active-directory-splunk-lab) · [Build walkthrough](https://github.com/Oxigen76/active-directory-splunk-lab/blob/main/docs/build-walkthrough.md)

---

### Microsoft Sentinel · Azure Honeypot

![Azure](assets/badges/azure.svg) ![Microsoft Sentinel](assets/badges/sentinel.svg) ![Log Analytics](assets/badges/log-analytics.svg) ![KQL](assets/badges/kql.svg)

In this guided lab, I used Log Analytics and Microsoft Sentinel to map failed sign-ins to a Windows VM. I looked at the timing of repeated attempts and documented what the logs could and couldn’t tell me.

🟢 **Completed** · The PowerShell exporter and base KQL query come from [Josh Madakor’s Sentinel lab](https://github.com/joshmadakor1/Sentinel-Lab).

<p><a href="https://github.com/Oxigen76/azure-sentinel-honeypot-lab"><picture>
  <source media="(max-width: 600px), (min-width: 768px) and (max-width: 970px)" srcset="assets/sentinel-map-mobile.png">
  <img width="100%" src="assets/sentinel-map.png" alt="Microsoft Sentinel map of 339 failed sign-ins grouped by estimated source IP location.">
</picture></a></p>

[View project](https://github.com/Oxigen76/azure-sentinel-honeypot-lab) · [Findings and limitations](https://github.com/Oxigen76/azure-sentinel-honeypot-lab/blob/main/docs/findings.md)

---

### Quiet Dashboard Lab · Log Analysis

![Linux](assets/badges/linux.svg) ![auditd](assets/badges/auditd.svg) ![rsyslog](assets/badges/rsyslog.svg) ![Sigma](assets/badges/sigma.svg)

I paused log forwarding between two Linux VMs and compared their logs with Python. The collector received 11 of 47 audit events and missed the one that matched the Sigma rule.

🟢 **Completed** · All 36 missing events arrived after forwarding resumed. The matching event (552) arrived 63 seconds late.

<p><a href="https://github.com/Oxigen76/quiet-dashboard-lab"><picture>
  <source media="(max-width: 600px), (min-width: 768px) and (max-width: 970px)" srcset="assets/quiet-dashboard-mobile.svg">
  <img width="100%" src="assets/quiet-dashboard.svg" alt="Event 552 was recorded at 02:20:36 UTC and reached the collector at 02:21:39, 63 seconds later.">
</picture></a></p>

[View project](https://github.com/Oxigen76/quiet-dashboard-lab) · [Outage report](https://github.com/Oxigen76/quiet-dashboard-lab/blob/main/sample-evidence/test-3-during-outage/report.md) · [Recovery report](https://github.com/Oxigen76/quiet-dashboard-lab/blob/main/sample-evidence/test-3-after-recovery/report.md)

---

### Price-Cut · Network Security Lab

![Cisco Packet Tracer](assets/badges/cisco-packet-tracer.svg) ![VLANs](assets/badges/vlans.svg) ![IPv4 ACLs](assets/badges/ipv4-acls.svg) ![STP](assets/badges/stp.svg) ![IoT Security](assets/badges/iot-security.svg)

I revisited a university project to separate five user networks for a fictional retailer. When the camera disappeared from the IoT portal, I traced its traffic and added the missing rule for TCP port 31000.

🟢 **Tested in Packet Tracer** · The router blocked pings in all 20 directions tested. All five uplink recovery tests passed.

<p><a href="https://github.com/Oxigen76/price-cut-network-security-lab/blob/main/docs/iot-segmentation.md"><picture>
  <source media="(max-width: 600px), (min-width: 768px) and (max-width: 970px)" srcset="assets/price-cut-mobile.svg">
  <img width="100%" src="assets/price-cut.svg" alt="The camera could register after the rule change. The FTP test timed out before login.">
</picture></a></p>

[View project](https://github.com/Oxigen76/price-cut-network-security-lab) · [IoT case study](https://github.com/Oxigen76/price-cut-network-security-lab/blob/main/docs/iot-segmentation.md) · [Test results](https://github.com/Oxigen76/price-cut-network-security-lab/blob/main/docs/verification.md)

## <img src="assets/sections/research.svg" width="20" alt=""> Research & Technical Writing

### Telecom Security · What&nbsp;Would&nbsp;I&nbsp;Fix&nbsp;First?

![Telecom](assets/badges/telecom.svg) ![CTI](assets/badges/cti.svg) ![Risk assessment](assets/badges/risk-assessment.svg)

I reviewed the SK Telecom and Salt Typhoon cases and proposed five security priorities for a fictional UK mobile operator. I’d start by identifying who owns each service account and certificate.

**Independent study** · 16&nbsp;pages · I started this research after *Path to Telecom Security*, a Women4Cyber Foundation course powered by Nokia.

<p><a href="https://dragosvictor.co.uk/telecom-security/first-90-days"><picture>
  <source media="(max-width: 600px), (min-width: 768px) and (max-width: 970px)" srcset="assets/telecom-90-days-mobile.svg">
  <img width="100%" src="assets/telecom-90-days.svg" alt="Proposed plan for a fictional UK operator. Days 1–30: inventory. Days 31–60: ownership and risk review. Days 61–90: access fixes and one threat hunt.">
</picture></a></p>

[Read&nbsp;online](https://dragosvictor.co.uk/telecom-security)&nbsp;· [Download&nbsp;PDF](https://raw.githubusercontent.com/Oxigen76/Oxigen76/main/reports/telecom-security-report.pdf)&nbsp;· [Practical&nbsp;lab](https://github.com/Oxigen76/quiet-dashboard-lab)

### Satellite Communications and Privacy

<p>Each article examines published research on satellite traffic and includes a fictional incident handover.</p>
<p align="center"><a href="https://dragosvictor.co.uk/blog/satellite-email-privacy"><picture><source media="(max-width: 460px)" srcset="assets/satellite-email-privacy-phone.svg"><source media="(min-width: 1064px) and (max-width: 1279px)" srcset="assets/satellite-email-privacy-compact.svg"><img src="assets/satellite-email-privacy.svg" alt="Part 1 · Email privacy · 4 min read. Can a sign-in log tell you whether an email was encrypted in transit?"></picture></a> &#8194; <a href="https://dragosvictor.co.uk/blog/in-flight-wifi-privacy"><picture><source media="(max-width: 460px)" srcset="assets/in-flight-wifi-privacy-phone.svg"><source media="(min-width: 1064px) and (max-width: 1279px)" srcset="assets/in-flight-wifi-privacy-compact.svg"><img src="assets/in-flight-wifi-privacy.svg" alt="Part 2 · In-flight Wi-Fi · 5 min read. Does a DNS lookup prove that a passenger visited a bank’s website?"></picture></a></p>

## <img src="assets/sections/skills.svg" width="20" alt=""> Technical Skills

- **Monitoring** — Splunk Enterprise, Splunk Universal Forwarder, Microsoft Sentinel, Log Analytics
- **Linux logging and detection** — auditd, rsyslog, Sigma
- **Networking and security** — VLAN segmentation, inter-VLAN routing, IPv4 ACLs and STP troubleshooting in Cisco Packet Tracer
- **Cloud** — AWS (VPC, EC2, IAM, Systems Manager), Microsoft Azure
- **Systems and identity** — Windows Server 2022, Active Directory, Ubuntu
- **Queries and scripting** — SPL, KQL, PowerShell, Python (log analysis)

## <img src="assets/sections/education.svg" width="20" alt=""> Education & Certifications

- **BSc Computing Technologies, First Class Honours** — University of Roehampton, 2023<br>
  Dissertation · [Industrial IoT Security](https://github.com/Oxigen76/industrial-iot-security-research)
- [Google Cybersecurity Professional Certificate](https://coursera.org/verify/professional-cert/3NTK7HV84UGM) — Google via Coursera
- **Qualys Certified Specialist** — Vulnerability Management, Detection and Response (VMDR)
- **Path to Telecom Security** — Women4Cyber Foundation
- **UNODA Cyberdiplomacy** — Online training from the United Nations Office for Disarmament Affairs

## <img src="assets/sections/about.svg" width="20" alt=""> About Me

Before computing, I spent about seven years as a Health & Safety Officer on construction sites in Romania. My cybersecurity experience comes from my degree, certifications and home labs. I document my labs in English and Romanian.

## <img src="assets/sections/projects.svg" width="20" alt=""> University Projects

### [Industrial IoT Security](https://github.com/Oxigen76/industrial-iot-security-research)

![BSc Dissertation](assets/badges/bsc-dissertation.svg) ![Industrial IoT](assets/badges/industrial-iot.svg) ![Edge Computing](assets/badges/edge-computing.svg) ![Cloud Security](assets/badges/cloud-security.svg)

This dissertation explores how factory sensors could share readings to flag unusual activity. The study includes survey responses from 27 cybersecurity professionals.

### [Smart Locker](https://github.com/Oxigen76/Smart-Locker)

![Arduino](assets/badges/arduino.svg) ![C++](assets/badges/cpp.svg) ![Access Control](assets/badges/access-control.svg) ![Tinkercad](assets/badges/tinkercad.svg)

An Arduino Uno checks a four-digit PIN and controls a servo latch in Tinkercad. Tests cover incorrect PINs, timeouts and servo timing.

### [I2C & UART](https://github.com/Oxigen76/I2C-UART-protocols)

![Arduino](assets/badges/arduino.svg) ![C++](assets/badges/cpp.svg) ![I2C](assets/badges/i2c.svg) ![UART](assets/badges/uart.svg) ![Tinkercad](assets/badges/tinkercad.svg)

Four reconstructed sketches show how a button on one Arduino Uno controls an LED on another. The I2C demo sends every reading, while the UART demo sends only changes.

### [Foodie App](https://github.com/Oxigen76/Foodie-App)

![Android](assets/badges/android.svg) ![Java](assets/badges/java.svg) ![JUnit](assets/badges/junit.svg) ![Offline](assets/badges/offline.svg)

An offline version of a group project for reviewing restaurants and street food. It uses fictional data, keeps edits in memory and requests no Android permissions.

## <img src="assets/sections/contact.svg" width="20" alt=""> Contact

[Connect on LinkedIn](https://www.linkedin.com/in/dragos-n-9430b1274)
