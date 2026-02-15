# SatyaLens — India's Multilingual Misinformation Intelligence Platform
### Amazon "AI for Bharat" Hackathon 2026 - Student Track

**Team:** Kottyans
**Theme:** AI for Media, Content & Digital Experiences

## Overview
SatyaLens is a serverless, event-driven system that maps how misinformation mutates across India's languages. Unlike standard fact-checking, it uses a **temporal-semantic graph** to track how a lie evolves from English to Hindi to Tamil.

## Repository Contents
* `requirements.md`: Full user stories, functional/non-functional requirements (Generated via Kiro).
* `design.md`: System architecture, AWS service map, and data flow diagrams (Generated via Kiro).

## Tech Stack
* **AI:** Amazon Bedrock (Claude, Titan Embeddings), Amazon Comprehend
* **Data:** Amazon Neptune (Graph), OpenSearch Serverless (Vector), DynamoDB
* **Compute:** AWS Lambda, API Gateway