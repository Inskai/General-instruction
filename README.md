# General-instruction
About what private repositories contain


# Project Overviews

This document provides a high-level overview of selected projects delivered by our AI engineering team.  
The summaries focus on business context, system architecture, integration patterns, and operational outcomes.

---

## 1. KAF — Operational AI Platform for Manufacturing

Description:  
An integrated operational analytics platform built for a large-scale fiber manufacturing environment. The system consolidates heterogeneous data sources—including sensor data, ERP, laboratory test results, and production manuals—into a unified structure that supports real-time analysis and decision-making.

Key Features:
- Real-Time Dashboard: Displays live production metrics, quality drift trends, anomaly patterns, and workflow KPIs. Designed for immediate use by operators, engineers, and managers.
- Graph-Based Knowledge Mapping: Uses a lightweight graph database to model relationships among process parameters, equipment groups, historical defects, and troubleshooting documentation.
- Multi-Agent Playground: Includes analysis agents, visualization agents, and code-support agents that allow users to run statistical checks, generate plots, and explore data through natural language prompts.
- ML Model Integration: Machine learning models—such as quality forecasting, anomaly detection, and inverse process optimization—are packaged as callable services within the platform.

Tech Stack:
- FastAPI (Python)
- PostgreSQL + Graph DB
- Docker / Kubernetes
- Prometheus & Grafana
- Internal ML Model Services

Deployment Highlights:
- Fully deployed on an on-premise GPU server due to network constraints.
- Unified multiple legacy systems into a single operational layer.
- Adopted daily within production and quality teams for monitoring and issue analysis.

---

## 2. SEJONG — Public Sector Information & Workflow System

Description:  
A system designed to improve information retrieval and routine workflow efficiency for a municipal government. Supports structured search, department-level document handling, and basic task automation.

Key Features:
- AI-assisted document and regulation search
- Internal workflow tools for quick-reference actions
- Organization-wide dashboard for usage statistics and trend monitoring

Tech Stack:
- FastAPI (Python)
- PostgreSQL
- Docker & Naver Cloud Platform

Deployment Highlights:
- Secure cloud deployment with strict access controls.
- Supports multiple departments with different operational requirements.
- Low-friction onboarding for non-technical public officials.

---

## 3. Innopolis — Knowledge & Policy Intelligence System

Description:  
A knowledge retrieval and collaboration platform for an R&D governance institution. Enables structured search of scientific documents, administrative materials, and regulatory content.

Key Features:
- Multi-source document ingestion and indexing
- Policy and regulation search with semantic querying
- Team collaboration features for cross-department review

Tech Stack:
- Python + FastAPI
- React frontend
- MongoDB
- Cloud object storage

Deployment Highlights:
- Federated login for multi-agency usage.
- Modular API structure allowing easy integration with research data lakes.
- Cloud-based infrastructure managed via IaC tools.

---

## 4. Fire Department — Incident Support & Automation Platform

Description:  
A workflow-enhancement system for regional fire departments, focused on improving documentation, SOP access, and incident review.

Key Features:
- Draft generation for incident reports
- Retrieval of SOPs based on incident type
- Basic analytics for identifying recurring operational patterns

Tech Stack:
- FastAPI (Python)
- PostgreSQL
- On-prem server deployment
- Minimal GPU usage for model inference

Deployment Highlights:
- Operates within isolated networks requiring high security.
- Optimized UI for field teams operating under time pressure.
- Designed for reliability and minimal downtime.

---

---General Note---

All repositories associated with these projects are private due to client confidentiality and data security requirements. Architecture discussions, integration patterns, and non-sensitive technical details can be shared upon request.
