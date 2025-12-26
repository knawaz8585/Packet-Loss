# n8n Packet Loss

This repository contains an **n8n workflow** that monitors a website or endpoint
and sends an alert when the service goes **DOWN**, with a smart recovery alert
when it comes back **UP**.

---

## 🚀 What this Workflow Does

- Runs on a **schedule (every 1 minute)**
- Sends an HTTP request to a target URL
- Classifies the service state as:
  - **UP** (200 OK)
  - **DOWN** (error or non-200 response)
- Uses **smart alert logic**:
  - Sends alert only after **3 continuous failures**
  - Sends **recovery alert** when service comes back UP
- Sends notification via **Gmail** (can be replaced with any channel)

---




