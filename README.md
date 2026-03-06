# sample-invoice-service

> Generates invoices and billing statements

## Overview

This microservice is part of the **AI-Powered Deployment Risk Analyzer Demo**.

**Criticality Score:** 6/10

**Dependencies:**
- sample-notification-service

## API Endpoints

### Health Check
```bash
GET /api/health
```

Response:
```json
{
  "service": "sample-invoice-service",
  "status": "running",
  "timestamp": "2026-03-06T10:30:00",
  "version": "1.0.0"
}
```

### Service Info
```bash
GET /api/info
```

## Running Locally

```bash
mvn spring-boot:run
```

## Building

```bash
mvn clean package
```

## Docker Build

```bash
docker build -t sample-invoice-service:latest .
```

## Deployment Risk Analysis

This repository is monitored by the **Deployment Risk Analyzer**.

When you create a Pull Request:
1. GitHub Actions automatically trigger
2. Blast radius is calculated
3. AI analyzes deployment risk
4. Analysis is posted as a PR comment

## Contributing

1. Create a feature branch
2. Make changes
3. Create Pull Request
4. Wait for risk analysis
5. Review recommendations
6. Merge if approved

---

**Part of GitHub-Based Deployment Risk Analyzer Demo**
