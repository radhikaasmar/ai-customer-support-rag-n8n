# 🤖 AI Customer Support Agent (RAG System)

An end-to-end AI-powered Retrieval-Augmented Generation (RAG) system built using:

- n8n (Workflow Automation)
- Google Gemini (Chat + Embeddings)
- Pinecone (Vector Database)
- Gmail API (Auto response)
- Google Drive (Knowledge ingestion)

---

## 🧠 System Architecture

### 1️⃣ Vectorizer Workflow
Uploads business documents from Google Drive, splits them, generates embeddings (Gemini 3072-d), and stores them in Pinecone.

Flow:
Google Drive → Download → Split → Embed → Pinecone

### 2️⃣ Customer Support Agent
Processes incoming emails using Retrieval-Augmented Generation.

Flow:
Gmail Trigger → AI Agent → Pinecone Retrieval → Sentiment Analysis → Auto Reply / Escalation

---

## 📂 Project Structure

```
workflows/
  ├── customer-support-agent.json
  └── vectorizer-workflow.json
```

---

## 🌲 Pinecone Configuration

Index settings:

- Index name: `flower-data`
- Dimension: 3072
- Metric: cosine
- Namespace: `new_flower_data`

⚠️ Must match Gemini embedding model `models/gemini-embedding-001`

---

## 🔁 Setup Instructions

### Step 1: Import Workflows
Import both JSON files into n8n.

### Step 2: Configure Credentials
- Google Gemini API
- Pinecone API
- Gmail OAuth2
- Google Drive OAuth2

### Step 3: Run Vectorizer
Execute `vectorizer-workflow` to upload business data.

### Step 4: Activate Support Agent
Activate `customer-support-agent` to enable automated email handling.

---

## 🧠 AI Features

- Mandatory Pinecone retrieval
- Sentiment detection
- Urgency classification
- Intent categorization
- Confidence scoring
- Conditional auto-response
- Escalation routing for critical issues

---

## 🔐 Environment Variables

See `.env.example` for required configuration variables.

---

## 🚀 Use Case

Designed for scalable e-commerce customer support automation (e.g., flower delivery platforms like FNP).

---

## 📌 Author

Built as an AI-powered automation system for production-grade customer service workflows.
