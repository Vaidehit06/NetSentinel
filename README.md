# NetSentinel — Web Security Assessment Tool

![Python](https://img.shields.io/badge/Python-3.x-blue) ![Flask](https://img.shields.io/badge/Flask-Web%20Framework-lightgrey) ![AWS](https://img.shields.io/badge/Deployed-AWS%20EC2-orange) ![Research](https://img.shields.io/badge/Published-Peer%20Reviewed-green)

> A comprehensive web security and footprinting platform designed to scan, detect, and protect websites from potential vulnerabilities and cyber threats.

📄 **Published Research Paper:** [NetSentinel: Applications for Website Security — SMDJ Vol. 2, Issue 4](https://doi.org/10.70295/SMDJ.2411013)

---

## Overview

NetSentinel is an extensive web security assessment platform built to perform automated reconnaissance and vulnerability scanning against web targets. It provides security professionals and researchers with actionable intelligence about a target's security posture through a clean, intuitive interface.

The tool was designed as a footprinting and security assessment solution covering multiple attack surface areas — from SSL/TLS configurations to web application vulnerabilities — and was deployed on AWS EC2 for real-world testing and validation.

---

## Features

- **TLS/SSL Analysis** — Evaluates certificate validity, cipher suites, and protocol weaknesses
- **WHOIS Intelligence** — Domain registration lookup and ownership reconnaissance
- **Security Headers Evaluation** — Checks for missing or misconfigured HTTP security headers (CSP, HSTS, X-Frame-Options, etc.)
- **Web Application Vulnerability Detection** — Identifies common vulnerabilities aligned with OWASP Top 10
- **Footprinting & Reconnaissance** — Automated information gathering about target web assets
- **Cloud Deployment** — Hosted and tested on AWS EC2 for scalable, real-world security assessments

---

## Tech Stack

| Component | Technology |
|---|---|
| Backend | Python, Flask |
| Cloud Deployment | AWS EC2 |
| Security Analysis | Custom Python modules |
| Interface | Web-based dashboard |

---

## Research Publication

This tool was the subject of a peer-reviewed research paper published in the **Science Management Design Journal (SMDJ)**, Volume 2, Issue 4, 2024.

**Title:** NetSentinel: Applications for Website Security  
**DOI:** [10.70295/SMDJ.2411013](https://doi.org/10.70295/SMDJ.2411013)  
**Authors:** Atharv Talathi, Darshit Mehta, Vaidehi Thombare, Janhavi Dhariya et al.  
**ISSN:** 2583-925X

The paper documents the design, architecture, and security assessment methodology implemented in NetSentinel, covering threat analysis, vulnerability detection techniques, and real-world testing outcomes.

---

## Security Concepts Covered

- Reconnaissance & Footprinting
- TLS/SSL vulnerability analysis
- HTTP security header misconfiguration detection
- OWASP Top 10 web vulnerabilities
- Cloud security deployment (AWS EC2)
- Automated security assessment workflows

---

## Authors

- **Atharv Talathi** — Principal Architect & Project Lead
- **Darshit Mehta** — Core Developer
- **Vaidehi Thombare** — Research, Investigation & Documentation
- **Janhavi Dhariya** — Documentation & Research

---

## Related Work

- 🔗 [Wazuh SIEM Home Lab](https://github.com/Vaidehit06/wazuh-siem-lab) — Enterprise SIEM deployment with real malware detection
- 🔗 [LinkedIn](https://linkedin.com/in/vaidehithombare)
