# 1. Cognitive Document & Support Ticket Triage Automation Pipeline

An end-to-end cognitive process automation workflow built in Python that converts unstructured document and support ticket images into structured JSON payloads, routes requests by priority, triggers REST API webhooks, and logs audit records in a SQL database.

### Workflow Architecture
1. **Unstructured Document Ingestion (OCR):** Extracts raw text from invoice and IT support ticket images using **Tesseract OCR** (`pytesseract`).
2. **Cognitive Entity Extraction & Intent Classification:** Parses key fields (`Reference ID`, `Amount`, `Document Type`, and `Urgency`) into structured JSON payloads.
3. **Priority-Based Workflow Routing:** Automatically routes requests to `Priority_Escalation_Queue`, `Accounts_Payable_Bot`, or `IT_Helpdesk_Automation`.
4. **REST API Integration & SQL Audit Logging:** Dispatches structured JSON payloads via REST API (`HTTP 200`) and stores records in **SQLite** with SQL aggregation reporting.

### Tech Stack
* **Languages & Database:** Python, SQL (SQLite)
* **Libraries & Tools:** Tesseract OCR (`pytesseract`), Pillow, Pandas, Requests (REST APIs), Google Colab

### Notebook
* Open [`Cognitive_Document_Ticket_Automation.ipynb`](./Cognitive_Document_Ticket_Automation.ipynb) to view the full executable code and SQL audit output table.


---

## 2. Linux Server Health Monitor & Automated Incident Alerting System

An automated Linux infrastructure monitoring and incident-ticketing tool built in Python to track system health and service availability in real time.

### Workflow Architecture
1. **Kernel & Resource Telemetry:** Reads `/proc/meminfo`, 1-minute CPU load averages (`os.getloadavg`), and root disk utilization (`/`), flagging threshold breaches automatically.
2. **Network & Service Port Probes:** Performs TCP socket health checks against DNS (`8.8.8.8:53`), HTTPS (`1.1.1.1:443`), and internal application ports (`127.0.0.1:9999`).
3. **Auto-Ticketing & SQLite Audit Logging:** Generates severity-tagged incident tickets (`INC-YYYYMMDD-001`, `P1/P2`), queues recovery alerts, and persists audit logs in SQLite (`incident_logs.db`).

### Tech Stack
- **Language & Libraries:** Python (`os`, `shutil`, `socket`, `sqlite3`, `subprocess`)
- **Environment:** Ubuntu Linux (`6.6.159+`), SQLite

**Notebook:** [`Linux_Server_Health_Monitor_Incident_Alerting.ipynb`](./Linux_Server_Health_Monitor_Incident_Alerting.ipynb)
