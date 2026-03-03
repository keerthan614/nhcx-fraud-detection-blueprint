<![CDATA[# 🔍 NHCX Fraud Detection Blueprint

> **Real-Time Fraud Intelligence Powered by NHCX** — A comprehensive blueprint for leveraging India's National Health Claims Exchange to build a multi-layered fraud detection ecosystem, unlocking **₹8,000+ Cr** in annual savings.

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-View_Presentation-6366f1?style=for-the-badge)](https://keerthan614.github.io/nhcx-fraud-detection-blueprint)
[![NHCX](https://img.shields.io/badge/NHCX-Compliant-06b6d4?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjQiIGhlaWdodD0iMjQiPjwvc3ZnPg==)](https://nhcx.abdm.gov.in)
[![NHA Hackathon](https://img.shields.io/badge/NHA_Hackathon-PS--04-10b981?style=flat-square)](https://nha.gov.in)
[![FHIR R4](https://img.shields.io/badge/FHIR-R4-ef4444?style=flat-square)](https://hl7.org/fhir/R4/)

---

## 📋 Overview

This project presents a **four-layer fraud detection engine** that leverages ABDM's standardized FHIR workflows, ABHA identity verification, HPR practitioner registries, and HFR facility benchmarking to combat healthcare insurance fraud in India.

### 🎯 The Problem
- **₹25,000 Cr** — Estimated annual health insurance fraud in India
- **8-10%** of all claims are estimated to be fraudulent
- **60%** of fraud detected only post-payment (recovery rate <15%)
- **72 hours** average time for manual claim verification

### 💡 The Solution — Four Detection Layers

| Layer | NHCX Capability | Fraud Types Detected | Annual Impact |
|-------|----------------|---------------------|---------------|
| 🆔 **ABHA Identity** | Real-time ABHA lookup | Fake patients, identity theft, phantom beneficiaries | ₹2,500 Cr |
| 👨‍⚕️ **HPR Practitioner** | Credential + speciality verification | Unregistered doctors, specialty mismatch, outlier billing | ₹1,800 Cr |
| 🏥 **HFR Facility** | Facility class, services, capacity check | Phantom hospitals, overbilling, procedure mismatch | ₹1,200 Cr |
| 📊 **FHIR Analytics** | Cross-insurer pattern detection | Duplicate claims, upcoding, unbundling | ₹2,500 Cr |

### 📈 Key Metrics
- **₹8,000 Cr+** potential annual fraud savings
- **72 hrs → 2 min** claim verification time
- **60% → 95%** pre-payment fraud detection rate
- **32x ROI** on platform investment

## 🚀 Live Demo

**[👉 Click here to view the interactive presentation](https://keerthan614.github.io/nhcx-fraud-detection-blueprint)**

Use arrow keys or click the navigation buttons to browse through the 6-slide deck covering:
1. Executive Summary
2. The ₹25,000 Cr Fraud Problem
3. Four-Layer Detection Engine
4. Measurable Business Impact
5. Strengthening Levers (AI/ML, Patient Verification, Real-Time Gates)
6. 5-Year ROI Model & Conclusion

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| Presentation | HTML5, CSS3, JavaScript |
| Design | Inter font, Glassmorphism, CSS Grid |
| Deployment | GitHub Pages |

## 🏗️ Architecture

```
FHIR Claim (via NHCX)
    │
    ├──→ Layer 1: ABHA Identity Verification
    │         └── Fake patient detection, de-duplication
    ├──→ Layer 2: HPR Practitioner Check
    │         └── Credential verification, speciality match
    ├──→ Layer 3: HFR Facility Check
    │         └── Facility validation, capacity benchmarking
    └──→ Layer 4: FHIR Analytics Engine
              └── Cross-insurer pattern detection
    │
    ▼
  Risk Score → Auto-approve / Escalate / Block
```

## 📄 License

MIT License — Built for the NHA NHCX Hackathon (PS-04)

---

**Author:** Keerthan Reddy | **Participant ID:** NHA_304460
]]>
