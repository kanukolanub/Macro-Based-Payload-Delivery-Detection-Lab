# Macro-Based-Payload-Delivery-Detection-Lab# 🧪 Macro-Based Payload Delivery & Detection Lab

## 📌 Overview
This lab simulates a phishing attack scenario where a malicious macro embedded in a Word document downloads and executes a payload from a remote server. The goal is to understand attacker TTPs and validate host and network-level telemetry using industry-standard tools.

---

## 🎯 Lab Objective
- Simulate macro-based payload delivery triggered by a phishing document
- Observe execution and network behavior using Sysmon and Wireshark
- Strengthen SOC analysis and threat detection skills through hands-on validation

---

## 🛠️ Lab Setup

### 🔹 Environment
- **Windows VM** (victim machine)
- **Ubuntu VM** (payload server)
- **Python HTTP server** hosting `payload.txt`

### 🔹 Tools Used
- **Microsoft Word** with VBA macro
- **Sysmon** for endpoint telemetry
- **Wireshark** for packet capture


## ⚙️ Attack Flow

1. User opens a phishing document (`.docm`) on the Windows VM
2. Embedded macro triggers an HTTP GET request to the Ubuntu server
3. Payload (`payload.txt`) is downloaded and executed locally
4. Execution and network activity are captured and analyzed

---

## 🔍 Evidence Collected

### ✅ Execution Evidence
- **Sysmon Event ID 1** confirms process creation by `WINWORD.EXE`
- Command-line arguments and child process (e.g., `notepad.exe`) validated

### ✅ Network Evidence
- **Wireshark** captures:
  - HTTP GET request to `payload.txt`
  - Server response: `HTTP/1.0 200 OK`
  - TCP stream confirming payload delivery

---

## 💡 Why It Matters
This lab bridges the gap between attacker behavior and defender visibility. By simulating a realistic attack chain, it helps build confidence in detecting and responding to threats using endpoint and network telemetry. 

---

## 📚 Skills Demonstrated
- Threat simulation and macro scripting
- Host-based analysis with Sysmon
- Network traffic inspection with Wireshark
- Hands-on SOC readiness

