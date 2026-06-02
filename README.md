# 📞 Salla Call Center Performance Analytics

## 1. Project Overview & Scope

**Core Objective:** To transform raw call center operational logs into a structured, agent-level Business Intelligence system that enables managers to monitor service quality, detect performance gaps, and act on abandonment trends in real time.

This project analyzes **call center data for Salla** — one of the leading Arabic e-commerce platforms — across a 3-month operational window (February · March · April). The dashboard moves beyond aggregate reporting by delivering **agent-level accountability**, **monthly trend comparison**, and **forecasted vs. actual call volume tracking** through an interactive Power BI report.

---

## 2. Core Strategic Objectives

### 📋 Service Quality Monitoring

- **ASA Tracking (Average Speed of Answer):** Measured response time per agent and project to identify where customers are being kept waiting the longest.
- **Abandonment Rate Analysis:** Tracked the percentage of callers who disconnect before being served — a direct proxy for customer frustration and staffing gaps.
- **Handling Rate Benchmarking:** Evaluated agent-level efficiency in resolving inbound calls to surface both top performers and underperformers.

### 📈 Volume & Forecasting

- **Forecasted vs. Actual Calls:** Plotted planned vs. real inbound call volume to quantify forecast accuracy and expose operational surprises.
- **Day-of-Week Pattern Analysis:** Identified which days drive call volume spikes, enabling proactive scheduling decisions.
- **Monthly Progression:** Compared performance across February, March, and April to detect improving or deteriorating trends.

### 👤 Agent-Level Accountability

- **Per-Agent Handled & Forecasted Calls:** Ranked agents by workload and delivery to separate capacity issues from performance issues.
- **Per-Agent Abandonment Rate:** Surfaced which agents or shifts correlate with the highest abandonment, enabling targeted coaching.
- **Project-Based Segmentation:** All KPIs are sliceable by project type, allowing managers to isolate performance by business unit or product line.

---

## 3. Targeted Business Outcomes

| Pillar | Strategic Goal | Operational Impact |
|---|---|---|
| **Service Quality** | Reduce ASA & Abandonment Rate | Faster response times and lower customer drop-off |
| **Efficiency** | Increase Handling Rate | Higher agent utilization and cost-per-call reduction |
| **Planning** | Improve Forecast Accuracy | Align staffing levels with real demand patterns |
| **Accountability** | Agent-Level Visibility | Enable data-driven coaching and performance reviews |

---

## 4. Dashboard Structure

### 🏠 Home — Navigation Hub
A dedicated landing page with action buttons routing to each section of the report. Designed for non-technical managers who need frictionless navigation.

### 🔭 Overview — Executive Summary
High-level KPI cards (Total Calls · ASA · Handling Rate · Abandonment Rate) paired with:
- **Column Chart:** Total Calls vs. Calls Handled by Project
- **Line Chart:** Forecasted vs. Actual Calls (trend)
- **Line Chart:** Total Calls by Day of Week
- **Slicers:** Month and Project filters

### 📅 February / March / April — Monthly Deep Dives
Each monthly page is structurally identical, enabling instant cross-month comparison:
- **Bar Chart:** Handled & Forecasted Calls by Agent
- **Bar Chart:** Abandoned Calls Rate by Agent
- **KPI Cards:** Month-specific ASA · Abandonment Rate · Total Calls · Handling Rate
- **Slicer:** Project filter

### 🔍 Why — Root Cause Analysis
Focused drill-down page for diagnosing underperformance: a clustered bar chart showing Abandonment Rate by Agent, anchored by global KPI cards. Designed to answer *"which agents are driving the numbers, and why?"*

---

## 5. Key Measures (DAX)

| Measure | Description |
|---|---|
| `Total Calls` | Sum of all inbound calls |
| `ASA` | Average Speed of Answer in seconds |
| `Abandon Rate` | % of calls abandoned before being handled |
| `Handling Rate` | % of calls successfully handled |
| `Calls Handling` | Absolute count of handled calls |
| `All Forecasted Calls` | Planned call volume for trend comparison |
| `Feb / Mar / Apr Abandon Rate` | Month-scoped abandonment rates |
| `Feb / Mar / Apr Handling Rate` | Month-scoped handling rates |

---

## 6. Data Model

- **Source:** Operational call center records from Salla's customer support system
- **Scope:** February · March · April (3 months)
- **Tables:** Monthly call logs (`Feb`, `Mar`, `Apr`) + `Calendar` dimension
- **Dimensions:** Agent Name · Project · Day of Week
- **Tool:** Power BI Desktop (version 2026.03)

> ⚠️ **Data Note:** All agent identifiers and project names are anonymized/sanitized to remove personally identifiable information before publication.

---

## 7. Skills & Tools

- **Data Modeling:** Star-schema design, DAX measure development, date table integration
- **Visualization:** Power BI Desktop — KPI cards, bar charts, line charts, slicers, action buttons, bookmarks
- **UX Design:** Multi-page navigation with bookmark-driven show/hide panels, consistent layout alignment across pages
- **Analytics:** Trend analysis, abandonment rate modeling, forecast vs. actual comparison, agent-level performance benchmarking

---

## 8. How to Use This Project

1. **View the Report:**
   Download `Salla_Call_Center.pbix` and open in **Power BI Desktop** (free download at [powerbi.microsoft.com](https://powerbi.microsoft.com)).

2. **Navigate Pages:**
   Use the **Home** page buttons to jump between Overview, monthly pages, and the Why page.

3. **Filter by Project or Month:**
   Each page contains slicers to isolate a specific project or time window.

4. **Interpret Agent Performance:**
   February, March, and April pages rank agents by handled calls and abandonment rate — use these to identify who needs coaching and who should be benchmarked.

5. **Documentation:**
   KPI definitions and DAX logic are described in Section 5 above.

---
