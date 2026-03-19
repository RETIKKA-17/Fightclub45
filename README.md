# 🛡️ ShiftShield
### *AI-Powered Weekly Income Protection for Food Delivery Workers*

> **Guidewire DEVTrails 2026 Hackathon Submission**
> Parametric micro-insurance that auto-pays Swiggy/Zomato delivery partners when external disruptions kill their earnings — no claim forms, no waiting, no hassle.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Built for: Guidewire DEVTrails 2026](https://img.shields.io/badge/Hackathon-Guidewire%20DEVTrails%202026-blue)]()
[![Platform: India](https://img.shields.io/badge/Market-India%20Tier%201%20%26%202-orange)]()

---

## 📋 Table of Contents

- [Problem Statement](#-problem-statement)
- [Our Solution](#-our-solution)
- [Target Persona](#-target-persona)
- [User Scenario](#-realistic-user-scenario)
- [Product Workflow](#-product-workflow)
- [Parametric Triggers](#-parametric-triggers)
- [Premium Model](#-weekly-premium-model)
- [AI Components](#-ai-components)
- [System Architecture](#-system-architecture)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Development Roadmap](#-development-roadmap)
- [Expected Impact](#-expected-impact)

---

## ❗ Problem Statement

India's 5+ million gig delivery workers (Swiggy, Zomato) face severe income volatility with zero safety nets.

- 🌧️ Heavy rain, heatwaves, and dense fog can cut order volume by **30–60% in a single shift**
- 🔌 Platform outages lasting 45+ minutes wipe out peak-hour earnings entirely
- 🏪 Restaurant cluster shutdowns, LPG shortages, and local curfews cause sudden demand crashes
- 📉 Riders have **no traditional insurance, no sick pay, and no recourse** — a bad week means skipped meals and unpaid rent

Existing micro-insurance products either rely on single weather triggers (too simplistic), require manual claim filing (too slow), or are not designed around the actual shift-based earning patterns of gig workers.

---

## 💡 Our Solution

**ShiftShield** is a shift-aware, behavior-aware **parametric micro-insurance platform** that:

- Monitors multiple real-time disruption signals simultaneously (weather + platform outages + demand crashes)
- Calculates income loss automatically against the rider's historical earnings baseline
- Pays out directly to an **Income Smoothing Wallet** — zero claim forms, zero manual decisions
- Covers a rider's actual active shift hours, not just calendar days

> *Unlike basic "weather-trigger" covers, ShiftShield combines multiple disruption signals, focuses on actual active shifts, and includes an Income Smoothing Wallet to stabilize riders' volatile earnings.*

---

## 👤 Target Persona

| Attribute | Details |
|-----------|---------|
| **Who** | Swiggy / Zomato food delivery partners |
| **Where** | Tier-1 and Tier-2 Indian cities (e.g., Coimbatore, Pune, Jaipur, Indore) |
| **Working Hours** | 6–7 days/week; lunch shift (12–3 PM) and dinner shift (7–11 PM) |
| **Weekly Earnings** | ₹3,500 – ₹6,000 (highly volatile) |
| **Key Risks** | Extreme rain, heatwaves, winter fog, platform outages, curfews, restaurant closures |
| **Existing Safety Net** | None |

---

## 🎬 Realistic User Scenario

**Meet Ravi** — a 24-year-old Swiggy delivery partner in Coimbatore.

> Ravi typically earns **₹4,000–₹5,000/week**, mostly during his dinner peak (7–11 PM). One evening, heavy rain and waterlogging hit his zone. Several restaurants shut early. Swiggy marks his zone "red / high risk" and stops accepting orders for 4–5 hours.
>
> Ravi's orders drop from **18–20 to just 5–6** that evening — a loss of ₹600–₹800 with no safety net.

**With ShiftShield:**

1. Ravi has purchased a **Weekly plan** with 25 protected hours aligned to his dinner peak
2. Rainfall crosses the threshold → restaurants in his zone show a steep order drop → Swiggy marks the zone red
3. ShiftShield's Disruption Brain calculates his estimated lost income and generates a **DisruptionEvent**
4. Within minutes, Ravi receives: *"Heavy rain + order crash in your dinner slot – Disruption Score 0.84 – payout ₹720 approved ✅"*
5. ₹720 is pushed directly to his **Income Smoothing Wallet** — no forms, no waiting

---

## ⚙️ Product Workflow

### Step 1 — Onboarding
- Rider downloads the ShiftShield app (or mobile web)
- Signs up via Phone + OTP
- Consents to share: city/zone profile, Swiggy/Zomato rider ID (via mock API), GPS during active shifts
- ShiftShield fetches **8–12 weeks of historical earnings**, shift timings, and zone data

### Step 2 — Risk Profiling & Weekly Offer
The **Shift & Zone Risk Brain** analyzes:
- Historical earnings per hour (lunch vs dinner, weekday vs weekend)
- Preferred delivery zones (city centre, suburbs, highway corridors)
- Historical disruption patterns (rain days, fog days, strikes, restaurant shutdowns)
- 7-day weather forecast (rain, heat, fog) for those zones

Before each new week, the rider sees:
- **Expected Weekly Earnings (E)**
- **Suggested Coverage Limit (C)**
- **Weekly Premium (P)** based on Risk Score (R)
- **Protected Hours** included in the plan
- Plain-language trigger explanation: *"Heavy rain + restaurant shutdown in your zone during protected hours will pay up to ₹X/hour"*

### Step 3 — Policy Creation
- Rider pays Weekly Premium **P** via UPI/PG sandbox
- System issues a **7-day food-delivery micro-policy** containing:
  - Policy dates + shift windows (e.g., 12–3 PM, 7–11 PM)
  - Covered zones and parametric trigger list
  - Weekly coverage cap **C**
- **Income Smoothing Wallet** is funded: 90–95% → risk pool; 5–10% → savings wallet (withdrawable monthly if unused)

### Step 4 — Real-Time Disruption Detection
The **Event/Trigger Service** continuously monitors:
- 🌧️ **Weather**: rainfall, temperature, fog visibility (by pin-code)
- 📱 **Platform**: mock Swiggy/Zomato APIs for zone-level outages, "no orders / low orders" flags
- 📊 **Demand**: drastic order-per-rider drop vs 4-week rolling baseline
- 📢 **Social/Admin**: curfews, strikes, restaurant cluster closures

A **DisruptionEvent** is generated when metrics cross thresholds in the rider's active zone during protected hours (e.g., *"Heavy rain + 60% order drop, Zone X, 8–10 PM"*).

### Step 5 — Disruption Scoring & Auto-Claim
The **Disruption Brain** computes a **Disruption Score D** combining:
- Weather severity (rain intensity, fog density)
- Operational impact (platform outage duration, "orders paused" signals)
- Demand collapse (orders per rider down > 40–60% vs baseline)

The **Claim Engine** checks:
- Is the rider's Weekly policy active?
- Is the event within protected hours?
- Is the rider's GPS trail inside the affected zone?

Lost income is estimated from historical hourly earnings for that slot, scaled by D. Higher payouts apply inside protected hours.

### Step 6 — Fraud Detection
The **Trust Brain** runs automated checks:
- GPS location vs zone (prevents fake location claims)
- Platform logs: was the rider logged in and available? Were orders genuinely absent?
- Claim frequency vs zone peers
- Device clustering detection (multiple IDs on one device)

Low-risk claims are **auto-approved**. Suspicious claims are flagged for manual review — but remain zero-touch for the rider.

### Step 7 — Payout & Dashboards
- Approved payouts → **Income Smoothing Wallet** → rider withdraws via mock UPI to bank

**Worker Dashboard:**
> *"This week: ₹900 protected (3 events). Protected hours used: 10/25. Wallet balance: ₹350."*

**Admin Dashboard (Insurer/Platform):**
> Loss ratios by city/zone/shift · Income Stability Index by zone · Next-week disruption risk forecast

---

## ⚡ Parametric Triggers

| # | Trigger | Data Sources | Condition | Payout |
|---|---------|-------------|-----------|--------|
| 1 | **Heavy Rain + Restaurant Shutdown** | Weather API + mock restaurant availability | Rainfall > 30 mm / 3-hr window AND > 50% of usual restaurants closed / not accepting orders | 70–80% of avg hourly earnings for affected protected hours |
| 2 | **Heatwave / Extreme Heat** | IMD / Weather API | Max temp ≥ 40–42°C for ≥ 3 hours AND platform throttles orders | Fixed per-day compensation for riders in those slots |
| 3 | **Dense Fog / Low Visibility** | Fog/visibility index + platform safety policy | Visibility below threshold AND Swiggy/Zomato pause late-night deliveries | Hourly benefit for protected late-night slots |
| 4 | **Platform Outage / Technical Glitch** | Mock uptime API + error logs | Platform downtime ≥ 45 min in zone while rider is logged in | Up to 80% of expected hourly earnings for that window |
| 5 | **Demand Crash** (LPG shortage, festival closures) | Orders per rider vs baseline | Orders per active rider down > 40–60% below 4-week average (normal weather) | Partial hourly compensation for protected hours |
| 6 | **Curfew / Strike** | Admin feeds, public sources | Zone marked "curfew/strike" for > X hours AND platform restricts operations | Flat per-day amount per affected day |

---

## 📐 Weekly Premium Model

### Variables

| Symbol | Meaning |
|--------|---------|
| **E** | Average weekly earnings over last N weeks |
| **R** | Composite risk score (0–1) |
| **C** | Weekly coverage limit = γ × E |
| **P** | Weekly premium |

### Formulas

```
R = 0.4 × R_rain + 0.3 × R_heat/fog + 0.3 × R_outage/demand

C = γ × E    where γ = 0.5 – 0.7

P = α × E + β × R × C    subject to P ≤ 5% of E
```

### Example — Ravi's Policy

| Parameter | Value |
|-----------|-------|
| Expected Weekly Earnings (E) | ₹4,500 |
| Risk Score (R) | 0.6 |
| Coverage Limit (C) | ₹2,700 |
| **Weekly Premium (P)** | **~₹130/week** |

> For just **₹130/week (~2.9% of earnings)**, Ravi gets up to ₹2,700 of income protection.

---

## 🤖 AI Components

| Component | Role |
|-----------|------|
| **Shift & Zone Risk Brain** | Analyses historical earnings, shift patterns, and zone-level disruption history to generate personalised weekly risk scores and premium offers |
| **Disruption Brain** | Fuses real-time signals (weather severity + platform signals + demand data) into a composite Disruption Score (D) for each active zone |
| **Claim Engine** | Cross-checks policy eligibility, protected hours, and GPS location to estimate lost income and trigger auto-payouts |
| **Trust Brain** | Multi-signal fraud detection: GPS validation, platform log cross-referencing, peer-comparison anomaly detection, and device clustering analysis |
| **Income Smoothing Wallet** | AI-managed micro-savings layer that smooths volatile weekly earnings using parametric payouts and premium reserves |

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        RIDER APP / WEB                          │
│         Onboarding · Policy Purchase · Dashboard · Wallet       │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────┐
│                      API GATEWAY                                │
└───┬────────────┬────────────────┬──────────────────┬────────────┘
    │            │                │                  │
┌───▼───┐  ┌────▼────┐  ┌────────▼──────┐  ┌───────▼──────┐
│ Risk  │  │ Event / │  │   Disruption  │  │    Trust     │
│ Brain │  │Trigger  │  │     Brain     │  │    Brain     │
│       │  │ Service │  │ (Claim Engine)│  │ (Fraud Det.) │
└───┬───┘  └────┬────┘  └────────┬──────┘  └───────┬──────┘
    │            │                │                  │
┌───▼────────────▼────────────────▼──────────────────▼──────────┐
│                     DATA INTEGRATION LAYER                      │
│   Weather API │ Mock Swiggy/Zomato API │ GPS Service │ Admin   │
└───────────────────────────┬────────────────────────────────────┘
                            │
┌───────────────────────────▼────────────────────────────────────┐
│                     CORE DATA STORE                            │
│     Policy DB │ Rider Profiles │ Disruption Events │ Wallet    │
└───────────────────────────┬────────────────────────────────────┘
                            │
┌───────────────────────────▼────────────────────────────────────┐
│               PAYMENT LAYER (UPI / PG Sandbox)                 │
│              Income Smoothing Wallet  ·  Bank Payout           │
└────────────────────────────────────────────────────────────────┘
```

---

## ✨ Key Features

### 🎯 Smart Shift Shield
Coverage is linked to the rider's actual Swiggy/Zomato online hours. Each plan includes a fixed number of **Protected Hours** per week where payouts are higher — so coverage is concentrated around the rider's peak earning windows, not arbitrary calendar slots.

### 🧠 Adaptive Parametric Matrix
Instead of a single "rain index", ShiftShield uses a **composite Disruption Score** that fuses weather severity, platform outage data, and demand collapse signals. This means riders are protected from complex, real-world multi-factor disruptions, not just isolated weather events.

### 💰 Income Smoothing Wallet
A small portion of each Weekly premium feeds a personal savings wallet. Combined with parametric payouts, this wallet smooths the volatile week-to-week earnings that make financial planning nearly impossible for gig workers. Unused savings can be withdrawn monthly.

### ⚡ Zero-Touch Claims
No forms. No phone calls. No waiting. ShiftShield detects disruptions, scores them, validates eligibility, and pushes payouts — all automatically, within minutes of an event.

### 📊 Zone-Level Intelligence
The platform tracks disruption patterns at the zone level (not just city level), so risk scores and triggers are hyper-local and accurately reflect the conditions a specific rider actually faces.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Mobile / Web App** | React Native (mobile), React.js (web) |
| **Backend API** | Node.js / Python FastAPI |
| **AI / ML Models** | Python (scikit-learn, XGBoost for risk scoring; rule engine for triggers) |
| **Real-Time Processing** | Apache Kafka / AWS EventBridge |
| **Database** | PostgreSQL (policy/rider data), Redis (real-time event cache) |
| **Weather Data** | OpenWeatherMap API / IMD feeds |
| **Platform Integration** | Mock Swiggy/Zomato Rider API (sandbox) |
| **Payments** | Razorpay UPI Sandbox / mock PG |
| **Maps / GPS** | Google Maps Platform |
| **Cloud Infrastructure** | AWS (Lambda, RDS, S3, CloudWatch) |
| **Admin Dashboard** | React.js + Recharts |

---

## 🗺️ Development Roadmap

### Phase 1 — Core MVP *(Hackathon Submission)*
- [ ] Rider onboarding with mock Swiggy/Zomato API integration
- [ ] Historical earnings ingestion and risk profiling
- [ ] Weekly premium calculation engine
- [ ] Policy creation and UPI sandbox payment flow
- [ ] Real-time weather trigger detection (rain + temperature)
- [ ] Auto-claim engine with basic Disruption Score
- [ ] Income Smoothing Wallet (mock payouts)
- [ ] Rider dashboard (weekly summary)

### Phase 2 — Full Parametric Engine
- [ ] Multi-signal Disruption Brain (weather + platform + demand fusion)
- [ ] Trust Brain with GPS validation and peer-comparison fraud detection
- [ ] All 6 parametric trigger types live
- [ ] Admin dashboard with loss ratios and Income Stability Index
- [ ] Push notifications and in-app alerts
- [ ] Smart Shift Shield (protected hours configuration)

### Phase 3 — Scale & Partnerships
- [ ] Live Swiggy/Zomato rider API integration (production)
- [ ] Expansion to Tier-2 city risk models (Coimbatore, Indore, Jaipur, Nagpur)
- [ ] Insurer partner onboarding (reinsurance layer)
- [ ] IRDAI regulatory compliance framework
- [ ] Rider community features (zone alerts, income benchmarking)
- [ ] Bike-taxi and hyperlocal delivery worker coverage expansion

---

## 📈 Expected Impact

| Metric | Projection |
|--------|-----------|
| **Riders Protected** | 500,000+ in Tier-1 cities within 18 months |
| **Average Weekly Premium** | ₹100–₹150 per rider |
| **Average Weekly Payout** | ₹400–₹900 per disruption event |
| **Income Volatility Reduction** | 25–35% smoother week-to-week earnings |
| **Claim Processing Time** | < 10 minutes (fully automated) |
| **Target Loss Ratio** | 55–65% (sustainable micro-insurance economics) |

### Social Impact
- Provides a **first-ever financial safety net** for India's gig delivery workforce
- Reduces the cycle of debt that riders fall into after bad weather weeks
- Improves **financial predictability** and enables better household planning
- Demonstrates a scalable parametric model replicable for auto-rickshaw drivers, daily wage workers, and other gig segments

---

## 👥 Team

> *Built for Guidewire DEVTrails 2026 — a hackathon exploring AI-powered parametric insurance innovation for underserved gig workers.*

---

## 📄 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

<div align="center">
  <strong>ShiftShield</strong> · Protecting India's Gig Economy, One Shift at a Time 🛵
</div>
