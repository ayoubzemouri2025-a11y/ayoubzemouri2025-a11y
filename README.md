# Ayoub Zemouri — Electromechanical Engineer

**Critical Infrastructure | Data Center Engineering | Cybersecurity**

## About Me

I hold an MSc in Electromechanical Engineering from Vrije Universiteit Brussel. I’ve worked on MRI and CT equipment and now help test critical infrastructure in data centers. I’m building practical skills in cybersecurity, network engineering and infrastructure monitoring through hands-on labs.

## Technical Skills

| Area | Practical experience |
| --- | --- |
| Critical infrastructure | Supporting commissioning and backup tests for power and cooling systems |
| Medical equipment | Troubleshooting MRI and CT systems in the field |
| Monitoring | Configuring Zabbix triggers, reviewing event history and verifying recovery |
| Linux and virtualization | Diagnosing Ubuntu Server services and investigating VirtualBox performance issues |

## Certifications & Learning Progress

| Certification | Status |
| --- | --- |
| CompTIA Security+ | Exam preparation in progress |
| Zabbix Certified Specialist | Training scheduled for 11–13 January 2027 |
| Cisco CCNA | Coursework in progress |

## Featured Projects

### [SecureAuth — Python MFA and security monitoring](https://github.com/ayoubzemouri2025-a11y/SecureAuth-MFA)

I built a desktop lab to see how authentication failures appear in event logs. It combines bcrypt password checks, mobile TOTP codes and SQLite replay protection. The dashboard tracks failed logins, lockouts and rejected code reuse.

[View the dashboard](https://github.com/ayoubzemouri2025-a11y/SecureAuth-MFA/blob/main/docs/screenshots/dashboard.webp) · [Explore the tests](https://github.com/ayoubzemouri2025-a11y/SecureAuth-MFA/blob/main/test_security.py)

### [CPU monitoring and alert recovery](https://github.com/ayoubzemouri2025-a11y/datacenter-engineering-lab/blob/main/02-zabbix/case-study-002-cpu-trigger-recovery.md)

I configured a 15% CPU threshold in Zabbix and tested it under controlled load. The event history showed a warning at 15:00:35 and automatic recovery at 15:01:24. The alert remained active for **49 seconds**.

### [Service recovery and VM diagnostics](https://github.com/ayoubzemouri2025-a11y/datacenter-engineering-lab/blob/main/02-zabbix/case-study-001-service-recovery.md)

I restored the Zabbix server service and enabled it at startup. I verified the service recovery and documented a separate VM timing issue that remains unresolved.

## Engineering Labs

My [Data Center Engineering Lab](https://github.com/ayoubzemouri2025-a11y/datacenter-engineering-lab) runs Ubuntu Server 24.04 and Zabbix 7.0 in VirtualBox on Windows 11. I use personal or simulated systems to document reproducible tests.

[Lab architecture](https://github.com/ayoubzemouri2025-a11y/datacenter-engineering-lab#lab-architecture) · [Infrastructure roadmap](https://github.com/ayoubzemouri2025-a11y/datacenter-engineering-lab/blob/main/docs/ROADMAP.md) · [Planned security labs](https://github.com/ayoubzemouri2025-a11y/datacenter-engineering-lab/blob/main/docs/ROADMAP.md#security-operations-track)

## Currently Studying

I’m focusing on how network traffic, system logs and monitoring alerts fit together during an investigation. My next exercise is to compare service logs with monitoring timestamps and ask **did the service stop, or did the monitoring system stop receiving data?**

I plan to use sample logs in Microsoft Sentinel to practise KQL queries and write an incident report.
