# 📊 Cybersecurity Analysis Report – Telstra Virtual Experience

## 🔐 Overview
This report documents the analysis of suspicious firewall activity from the **Telstra Security Operations** Virtual Internship on Forage. The objective was to investigate potential malicious behavior, understand attacker patterns, and summarize findings in a professional incident report.

---

## 🕵️ Incident Summary
- **Date of Incident**: 2022-03-20  
- **Time of First Alert**: 03:16:34 UTC  
- **Alert Source**: Firewall Dashboard  
- **Target Host**: `nbn.external.network`  
- **Affected System**: Tomcat server (`/tomcatwar.jsp`)

---

## 🚩 Observed Activity
Multiple HTTP POST requests were detected originating from IPs based in **Australia (AU)**, attempting to deploy a **Java web shell** (`tomcatwar.jsp`) via malicious payloads that exploit Java class loader configurations.

### 🔎 Key Indicators
- Suspicious request to `/tomcatwar.jsp`
- Payload includes:
  ```jsp
  if("j".equals(request.getParameter("pwd"))){
      java.io.InputStream in = Runtime.getRuntime().exec(request.getParameter("cmd")).getInputStream();
      ...
  }
