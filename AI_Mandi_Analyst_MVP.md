# AI Mandi Analyst - MVP
Version: 1.0

Author: Himanshu Sahu

---

# Objective

Build an AI-powered Mandi Analyst that performs complete agricultural market analysis from a single user command.

Example command:

> Analyze today's coriander market

The application should collect market information from multiple sources, analyze it using AI, reason over the data, and produce an actionable report with supporting evidence.

The system should be designed so additional crops and new data sources can be added without major architectural changes.

---

# Target Users

- Grain traders
- Commission agents
- Farmers
- Exporters
- Processing industries

---

# Core Principle

User should never need to manually open multiple websites.

Instead of:

Open website →
Check prices →
Check arrivals →
Check weather →
Read news →
Compare history →
Make decision

The user simply types

Analyze today's coriander market

and receives a complete analysis.

---

# Technology Stack

Frontend

- React
- TypeScript
- Vite
- TailwindCSS
- shadcn/ui
- React Query
- Recharts

Backend

- Spring Boot 3
- Java 21
- Maven
- PostgreSQL
- Redis
- Spring AI OR LangChain4j
- OpenAI API

Infrastructure

- Docker
- AWS ECS
- Nginx
- GitHub Actions

---

# AI Model

Use OpenAI Responses API.

Model:

GPT-5.5

The AI should only perform reasoning.

Never use AI to fetch data directly.

All external information must come through backend services.

---

# Overall Architecture

User

↓

React UI

↓

Spring Boot API

↓

Agent Orchestrator

↓

Tool Executor

↓

Market APIs

Weather APIs

News APIs

Historical DB

↓

LLM

↓

Response Formatter

↓

React UI

---

# Application Flow

User enters

Analyze today's coriander market

↓

Backend receives command

↓

Agent identifies crop

↓

Agent creates execution plan

↓

Execute tools

↓

Collect structured data

↓

LLM performs reasoning

↓

Generate report

↓

Return report

---

# Agent Workflow

The agent should use ReAct style reasoning.

Pseudo Flow

Receive command

↓

Think

↓

Need tool?

↓

Execute tool

↓

Observe result

↓

Need another tool?

↓

Repeat

↓

Generate report

---

# Required Tools

## Tool 1

Market Price Tool

Input

Crop Name

Output

All mandi prices

Average price

Highest price

Lowest price

Modal price

Date

---

## Tool 2

Arrival Tool

Returns

Today's arrivals

Yesterday arrivals

Weekly average

Monthly average

Percentage change

---

## Tool 3

Historical Data Tool

Returns

7 day trend

30 day trend

90 day trend

365 day trend

---

## Tool 4

Weather Tool

Returns

Rainfall

Temperature

Forecast

Humidity

Major crop regions

---

## Tool 5

News Tool

Returns

Latest agriculture news

Export news

Import news

Government notifications

---

## Tool 6

Festival Calendar Tool

Returns

Upcoming festivals

Expected demand

---

## Tool 7

Commodity Exchange Tool

If available

Returns

Futures movement

Open interest

Volume

---

# AI Prompt

System Prompt

You are India's most experienced agricultural market analyst.

Your responsibility is to analyze structured market information.

Never invent data.

Never hallucinate.

Only reason over provided data.

Always explain WHY you reached a conclusion.

Provide:

Summary

Bullish/Bearish

Reasons

Risks

Confidence score

Recommendation

---

# Report Structure

## Market Summary

Overall Trend

Bullish

Confidence

84%

---

Average Price

₹7520

Highest

₹7730

Lowest

₹7100

---

Arrival

5200 bags

↓

18% lower

---

Weather

Dry

Good harvesting

---

News

Export demand increased

---

Historical Trend

7 day

+3%

30 day

+11%

90 day

+17%

---

AI Reasoning

Reason 1

Reason 2

Reason 3

---

Recommendation

Hold

Target

₹7700

Stop Observation

₹7300

---

Risks

Government intervention

Unexpected rainfall

Export restrictions

---

# Database Design

Tables

market_price

arrival

weather_cache

news_cache

historical_prices

analysis_history

user

saved_reports

alerts

---

# API Design

POST

/api/analyze

Request

{
 "command":"Analyze today's coriander market"
}

Response

{
 "summary":{},
 "analysis":{},
 "recommendation":{},
 "confidence":84
}

---

GET

/api/history

GET

/api/report/{id}

POST

/api/alerts

---

# Frontend Pages

Dashboard

Analysis Screen

History

Saved Reports

Settings

Alerts

---

# Dashboard

Search Bar

Example

Analyze today's coriander market

Recent Reports

Latest Alerts

Trending Crops

Quick Actions

---

# Analysis Screen

Command Box

Loading Animation

Execution Timeline

Fetching Prices

Fetching Weather

Reading News

Running AI Analysis

Completed

Then display

Charts

Tables

Recommendation

Download PDF

Share

---

# Visualizations

Price trend

Arrival trend

Historical chart

Confidence meter

Reason cards

---

# Future Voice Support

User says

Analyze coriander market

Speech converted to text

Agent runs

Voice summary returned

---

# Caching

Weather

30 minutes

News

15 minutes

Market Prices

10 minutes

Historical

1 day

---

# Security

JWT Authentication

Rate limiting

Prompt injection protection

Input validation

Audit logging

---

# Logging

Every tool call

Execution time

Tokens used

Errors

Retries

---

# Error Handling

If weather fails

Continue analysis

If news unavailable

Mention unavailable

If one API fails

Continue using remaining tools

Never fail entire analysis.

---

# Performance Goals

Response time

< 15 seconds

Tool execution

Parallel

LLM call

Single call after tools finish

---

# Single Command Philosophy

Every feature should ultimately be executable using one command.

Examples

Analyze today's coriander market

Compare Guna and Ramganj mandi

Predict coriander price next week

Generate today's PDF

Alert me above ₹7800

Explain today's price movement

All commands should use the same agent architecture.

---

# Stretch Goals

WhatsApp Bot

Telegram Bot

Voice Assistant

OCR of mandi receipts

Inventory Management

Profit Calculator

AI Chat with reports

Regional language support

Daily scheduled reports

Multi-crop support

---

# Implementation Order

Phase 1

React UI

Spring Boot

Command API

Agent

Static response

Phase 2

Market tool

Weather tool

News tool

History tool

Phase 3

OpenAI integration

Reasoning

Charts

PDF generation

Phase 4

Alerts

Authentication

Saved reports

Caching

Phase 5

WhatsApp integration

Voice support

Advanced forecasting

---

# Coding Guidelines

- Use clean architecture.
- Separate Agent, Tools, Services, Controllers, Repositories.
- Keep every Tool independently testable.
- Make adding a new Tool require minimal changes.
- Use dependency injection throughout.
- Execute independent tools in parallel using CompletableFuture.
- Validate all external API responses.
- Log every tool invocation with execution time.
- Design prompts and tool interfaces so they can evolve without changing the UI.