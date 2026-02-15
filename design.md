# Design - TamilLearnGuard

**Project**: TamilLearnGuard – Vernacular AI Learning & Developer Productivity Agent  
**Hackathon**: AI for Bharat – Hack2skill (Student Track)  
**Version**: 1.0  
**Date**: February 15, 2026  
**Author**: ABISHEK ARUMUGAM

## 1. High-Level Architecture
User Device (Mobile / Browser)
↓ (HTTPS / Offline via Service Workers)
Progressive Web App (PWA) – React.js
↓
Input Layer
├── Speech-to-Text (Browser Web Speech API + Bedrock multimodal)
└── Image/Code Parser (screenshots, snippets)
↓
AWS Lambda (API Gateway) – Orchestration
↓
Core AI Layer
└── Amazon Bedrock
├── Agents (multi-agent orchestration & reasoning)
├── Multimodal Foundation Models (Claude / Llama / Titan)
└── Knowledge Bases (RAG on curated Tamil/English datasets)
↓ (if needed)
Amazon SageMaker (optional custom fine-tuning)
↓
Storage Layer
├── Amazon S3 – anonymized user data, cached content
└── Amazon DynamoDB – user profiles, progress tracking
↕
Edge/Offline Layer
└── On-device caching (IndexedDB) + sync on reconnect
text## 2. Key Design Decisions

- **Offline-first**: PWA + Service Workers + IndexedDB caching → works in low-connectivity rural areas
- **Vernacular priority**: Tamil voice input/output using Bedrock multimodal + browser speech API
- **Agentic architecture**: Multi-agent system (Bedrock Agents) for collaborative tasks  
  (e.g. Tutor Agent → Debugger Agent → Summarizer Agent)
- **RAG for accuracy**: Knowledge Bases prevent hallucinations & provide sourced answers
- **Serverless backend**: AWS Lambda + API Gateway → low cost, auto-scaling
- **Development boost**: Amazon Q used during coding & debugging

## 3. Data Flow Example (Voice Query: "Python-ல loop எப்படி வேலை செய்யுது?")

1. User speaks in Tamil → Browser Speech API / Bedrock converts to text
2. PWA sends query to Lambda via API Gateway
3. Lambda routes to Bedrock Agent
4. Agent uses RAG → retrieves relevant Tamil/English explanations from Knowledge Base
5. Multi-agent flow: Explainer Agent → generates step-by-step breakdown
6. Response formatted (text + simple visual) → returned as JSON
7. PWA plays Tamil voice response + shows text/cards
8. Offline: cached similar explanations returned instantly

## 4. Component Responsibilities

| Component                  | Technology                          | Responsibility                                      |
|----------------------------|-------------------------------------|-----------------------------------------------------|
| Frontend                   | React.js + PWA                      | UI, voice input, offline caching                    |
| Speech Processing          | Browser Web Speech + Bedrock        | Tamil speech-to-text & text-to-speech               |
| Orchestration              | AWS Lambda + API Gateway            | Route requests, manage sessions                     |
| Core Reasoning             | Amazon Bedrock Agents               | Multi-agent collaboration & step-by-step reasoning  |
| Multimodal Understanding   | Bedrock Foundation Models           | Handle images, code, text                           |
| Knowledge Retrieval        | Bedrock Knowledge Bases (RAG)       | Accurate, sourced answers in Tamil/English          |
| Storage                    | S3 + DynamoDB                       | Anonymized data & user progress                     |
| Development Tools          | Amazon Q, Kiro, GitHub              | Code generation, debugging, repo management         |

## 5. Future Scalability Notes

- Add more Indian languages via Bedrock multilingual models
- Integrate DIKSHA / NCERT content into Knowledge Bases
- Add collaborative features (study groups) in v2
