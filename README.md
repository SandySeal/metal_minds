# Metal Minds — Pacemaker.ai

> **FLS Hackathon 2026 — Team Metal Minds**

## The Challenge

Commodity traders and buyers operate in environments with **high volatility, fragmented information, and constant uncertainty**. Critical decisions — *buy now vs. later, hedge vs. stay exposed, stock up vs. run lean* — must be made under time pressure with incomplete information.

**Pacemaker.ai** challenges us to design and prototype a system that transforms raw market signals into **actionable decision intelligence**.

### What We're Building

A system that fuses two data sources:

| Source | Details |
|---|---|
| **Historical Price Data** | Daily prices, 1 year, single commodity |
| **News Data** | Title, full article body, source link |

And produces four layers of intelligence:

1. **What** is happening in the market
2. **Why** it is happening — reasoning and root causes
3. **What** could happen next — forward-looking anticipation
4. **So What** — clear, actionable decisions

## Our Approach

We're building an **AI-powered decision copilot** for commodity traders that combines quantitative analysis with qualitative news intelligence.

### Architecture

```
┌─────────────┐    ┌──────────────┐
│  Price Data  │    │  News Feed   │
│  (1yr daily) │    │  (articles)  │
└──────┬───────┘    └──────┬───────┘
       │                    │
       ▼                    ▼
┌──────────────┐  ┌────────────────┐
│  Quant       │  │  NLP / News    │
│  Analysis    │  │  Analysis      │
│  Engine      │  │  Engine        │
└──────┬───────┘  └──────┬─────────┘
       │                  │
       ▼                  ▼
┌─────────────────────────────────┐
│      Decision Intelligence      │
│        Layer (LLM-powered)      │
│                                 │
│  • Market state detection       │
│  • Causal reasoning             │
│  • Scenario forecasting         │
│  • Action generation            │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│          User Interface         │
│                                 │
│  What → Why → Next → Act       │
└─────────────────────────────────┘
```

### Key Components

- **Quantitative Analysis Engine** — trend detection, volatility analysis, momentum signals, support/resistance levels from historical price data
- **News Intelligence Engine** — sentiment extraction, event classification, entity recognition, and impact scoring from news articles
- **Decision Intelligence Layer** — an LLM-powered orchestrator that synthesizes quantitative signals with qualitative context to produce the What / Why / What's Next / So What output chain
- **Actionable Interface** — a dashboard or copilot that presents insights in trader-friendly language with clear recommended actions

## Why This Matters

Traders today manually piece together price charts, news feeds, and intuition. By the time they've formed a thesis, the market has moved. **Pacemaker.ai** aims to:

- **Reduce decision latency** — from hours of manual research to seconds of AI-assisted analysis
- **Increase decision confidence** — by providing transparent reasoning chains, not black-box predictions
- **Surface hidden signals** — correlations between news events and price movements that humans might miss

## Team

**Metal Minds** — FLS Hackathon 2026

## Getting Started

> *Instructions and setup details will be added as the prototype develops.*

## Tech Stack

> *To be defined as we build — potential candidates: Python, FastAPI, LLM APIs, React/Next.js, time-series libraries*

---

*"Better, faster, and more confident decisions."*
