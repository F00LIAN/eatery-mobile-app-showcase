# Eatery — AI-Powered Restaurant & Nutrition Intelligence Platform

<p align="center">
  <img width="346" height="679" alt="Eatery App Screenshot" src="https://github.com/user-attachments/assets/0d281433-367c-4004-94be-c7569711b798" />
</p>

<p align="center">
  <a href="https://youtube.com/shorts/KDbxJInOPd0?feature=share">▶ Watch Demo</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://apps.apple.com/us/app/eateryai/id6755275536">⬇ Download on the App Store</a>
</p>

> 🟢 **Live on the Apple App Store**

---

## Overview

Eatery is a full-stack mobile platform that delivers AI-driven meal recommendations and transparent nutrition data at scale. The system aggregates and normalizes menu data across **500,000+ restaurant locations** and **15 million+ menu items**, surfacing personalized, health-informed dining choices through a vector-search recommendation engine.

Built end-to-end — from production scraper pipelines through mobile UI — Eatery demonstrates the full lifecycle of a data-intensive consumer product: data acquisition, backend API design, semantic search, and native mobile delivery.

---

## Core Capabilities

| Capability | Details |
|---|---|
| **AI Recommendation Engine** | Vector database–powered semantic search returning personalized meal suggestions based on user preferences and nutritional goals |
| **Menu Aggregation at Scale** | Production scraper pipelines across 3 major data sources covering 500,000+ restaurant locations |
| **Nutrition Transparency** | Structured nutrition data normalized across 15 million+ menu items |
| **Atlas Search Optimization** | MongoDB Atlas Search tuned for low-latency typeahead and full-text queries |
| **Cross-Platform Mobile** | Native iOS delivery via Flutter with a clean, consumer-grade UI |

---

## Tech Stack

**Mobile**
- Flutter (iOS)

**Backend**
- Python · FastAPI · GCP Cloud Run

**Data & Search**
- MongoDB Atlas · Atlas Vector Search · Atlas Search

---

## Engineering Highlights

- **Production scraper pipelines** — Designed and deployed multi-source data ingestion pipelines aggregating structured menu and nutrition data at scale, with normalization across heterogeneous schemas
- **Vector search recommendation system** — Implemented semantic similarity search using MongoDB Atlas Vector Search to power real-time, context-aware meal recommendations
- **Atlas Search optimization** — Tuned search indexes and query pipelines for typeahead, fuzzy matching, and ranked retrieval across a 15M+ item corpus
- **Full-stack ownership** — End-to-end responsibility across data engineering, REST API design (FastAPI on Cloud Run), and mobile app development (Flutter/iOS)

---

## Architecture

```
[Scraper Pipelines] ──► [MongoDB Atlas] ──► [FastAPI / Cloud Run]
       │                      │                      │
 3 data sources        15M+ menu items         REST API + Vector Search
                                                      │
                                               [Flutter iOS App]
                                                 User-facing UI
```

---

## Demo

📱 [Watch the app walkthrough](https://youtube.com/shorts/KDbxJInOPd0?feature=share)
