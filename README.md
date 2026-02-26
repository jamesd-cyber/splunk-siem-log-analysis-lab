# Splunk SIEM Log Analysis Lab

## Overview
Hands-on Splunk lab using Windows Event Logs to simulate basic SOC monitoring and investigation tasks. Logs were ingested, searched, filtered, and visualised through dashboards.

---

## Lab Activities

- Installed Splunk Enterprise
- Ingested Windows Event Logs (Application, Security, System)
- Verified ingestion using `index=main`
- Investigated failed login attempts using `EventCode=4625`
- Performed host-based analysis (`top host`)
- Built dashboard panels using:
  - `| stats count`
  - `| timechart count`

---

## Key Focus Areas

- Log ingestion and indexing
- Basic SPL searching
- Failed login detection
- Trend analysis
- Dashboard creation

---

## Outcome

Successfully demonstrated the ability to ingest live system logs, filter security events, detect authentication failures, and present findings through visual dashboards.
