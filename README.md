# 🔴 IT SLA Breach Prediction System

![Python](https://img.shields.io/badge/Python-3.12-blue?style=flat&logo=python)
![SQL](https://img.shields.io/badge/SQL-SQLite-lightblue?style=flat&logo=sqlite)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard%20%7C%20RLS-yellow?style=flat&logo=powerbi)
![ML](https://img.shields.io/badge/ML-Logistic%20Regression-orange?style=flat&logo=scikitlearn)
![Status](https://img.shields.io/badge/Status-Complete-green?style=flat)

---

## 📌 Business Problem

An IT operations manager needs to understand why **1 in 3 support tickets**
is breaching SLA, which agent groups and ticket types are driving failures,
and get an **early warning system** that flags at-risk tickets before they
breach — not after.

**My Role:** Data Analyst brought in to analyse 2,330 support tickets,
identify SLA breach patterns using SQL, build an ML risk scoring model,
and deliver a 3-page Power BI dashboard with automated daily email alerts.

---

## 🏗️ System Architecture

```
Raw CSV Data (2,330 tickets)
        ↓
Python — Data Cleaning & Feature Engineering
        ↓
SQLite Database — 5 SQL Analysis Queries
        ↓
ML Model — Logistic Regression Breach Predictor
        ↓
  ┌─────────────────────────┐
  │  Power BI Dashboard     │  ← Row-Level Security (RLS)
  │  · SLA Overview         │
  │  · At-Risk Tickets      │
  │  · Agent Workload       │
  └─────────────────────────┘
        ↓
Automated Daily Email Alerts (smtplib)
```

---

## 🔍 Key Findings from SQL Analysis

| Finding | Detail | Business Impact |
|---|---|---|
| Medium priority tickets breach MORE than High | 36.5% vs 30.3% | Team deprioritises medium tickets causing silent failures |
| Monday is the highest breach day | 37.6% breach rate, 410 tickets | Weekend backlog overwhelms Monday capacity |
| Pricing & Licensing is riskiest combo | 51.4% breach rate | 1 in 2 tickets in this category fails SLA |
| Connor Danielovitch highest breach rate | 38.3% on 347 tickets | Possible overload or training gap |

---

## 🤖 ML Model Performance

**Model:** Logistic Regression (scikit-learn) with class balancing

| Metric | Score |
|---|---|
| Accuracy | 52.1% |
| Precision (breach) | 35% |
| Recall (breach) | 50% |
| True Positives | 78 / 157 breaches caught |

**Top Features Driving Breach:**
1. `agent_breach_rate` — historical breach rate per agent (strongest signal)
2. `topic_breach_rate` — historical breach rate per ticket topic
3. `agent_group_enc` — 1st vs 2nd line support
4. `priority_enc` — ticket priority level

**Note on accuracy:** 52% reflects the inherent difficulty of predicting
SLA breaches from ticket metadata alone. Real-world improvement would
require additional features like current agent workload and ticket
complexity scores.

---

## 📊 Power BI Dashboard

3-page dashboard built in Power BI Desktop:

**Page 1 — SLA Overview**
- KPI cards: Total tickets (2,330) · Breached (783) · Breach rate (33.6%)
- Breach rate by priority and day of week
- Agent group donut chart

**Page 2 — At-Risk Tickets**
- Colour-coded table: 🔴 High / 🟡 Medium / 🟢 Low risk
- Slicer to filter by risk label instantly
- 707 tickets flagged High Risk

**Page 3 — Agent Workload**
- Breach rate per agent
- Ticket volume per agent
- Customer satisfaction scores

**Row-Level Security (RLS):**
- 1st Line Support role → sees only 1,770 tickets
- 2nd Line Support role → sees only 560 tickets

---

## 📧 Automated Email Alert System

Python script (smtplib) that:
- Loads ML-scored tickets from SQLite
- Filters 🔴 High Risk tickets (1,213 flagged)
- Sends formatted HTML email to operations manager
- Email includes: summary KPI cards + top 15 at-risk tickets table
- Colour-coded rows: dark red ≥70% breach probability, yellow 50–70%

---

## 🗂️ Project Structure

```
it-sla-breach-predictor/
├── SLA_Project.ipynb          # Full Colab notebook (all cells)
├── tickets_scored.csv         # Risk-scored dataset
├── SLA_Breach_Predictor.pbix  # Power BI dashboard file
└── README.md
```

---

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| Data Storage | SQLite · CSV |
| Analysis | SQL (SQLite) · pandas · numpy |
| ML Model | scikit-learn (LogisticRegression) |
| Visualisation | Power BI Desktop (DAX · Power Query · RLS) |
| Automation | Python smtplib · Gmail SMTP |
| Environment | Google Colab |

---

## 📁 Dataset

**Source:** [Technical Support Dataset — Kaggle](https://www.kaggle.com/datasets/suvroo/technical-support-dataset)
**Size:** 2,330 tickets · 22 columns
**Key columns:** priority · agent_group · topic · sla_for_resolution ·
agent_interactions · survey_results

---

## 👤 Author

**Dhilipan Shelly M**
MBA in AI & Data Science · Data & Business Analyst
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://linkedin.com/in/dhilipan-shelly-94799b231)
[![Email](https://img.shields.io/badge/Email-Contact-red?style=flat&logo=gmail)](mailto:dhilipanshelly@gmail.com)
