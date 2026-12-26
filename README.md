# Autonomous AI Customer Support Agent (CSA) for E-commerce

> **Final Year Project (FYP) | 2026**
> An intelligent, autonomous agent that transforms customer support for clothing brands using Multi-Agent Architecture and Retrieval-Augmented Generation (RAG).

![Project Status](https://img.shields.io/badge/Status-Completed-success)
![Tech Stack](https://img.shields.io/badge/Stack-N8N%20%7C%20Gemini%20%7C%20Supabase%20%7C%20Qdrant-blue)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 Project Overview

This project is a fully autonomous AI agent designed to handle end-to-end customer support for e-commerce platforms (specifically Shopify). Unlike traditional rule-based chatbots, this agent "thinks" and takes actions. It searches products by meaning, looks up orders in Shopify, and answers policy questions from the store's own knowledge base.

### ✨ Key Capabilities

- **🧠 Reasoning agent**: An n8n AI Agent powered by **Google Gemini**, with a second Gemini model as a fallback if the first one fails.
- **🛍️ Semantic product search**: Finds "red summer dress under $50" with **Qdrant** vector search over the store's products, not keyword matching.
- **📦 Order lookups**: Looks up a customer's orders and their status through the **Shopify** API.
- **📚 RAG knowledge base**: Answers questions about shipping, returns and sizing by retrieving the store's own policy documents.
- **💬 Conversation memory**: Remembers the recent turns of each chat, so follow-up questions make sense.
- **🎙️ Chat widget**: A lightweight widget that embeds in a Shopify storefront, with text and voice.

### 📸 Project Results

| **Voice Interaction** | **Text Interaction** |
|:---:|:---:|
| ![Voice Result](docs/screenshots/result-voice.png) | ![Text Result](docs/screenshots/result-text.png) |
| *Seamless voice-enabled support* | *Rich text & product cards* |

---

## 🏗️ System Architecture

The project now uses a **Single Unified Workflow** in N8N that handles the whole agent (product search, order status and FAQs) in one pipeline.

```mermaid
flowchart LR
    C[Customer] --> W[Chat widget<br/>on Shopify store]
    W --> H[n8n webhook]
    H --> A[AI Agent<br/>Gemini + fallback]
    A --> M[Conversation memory]
    A -->|tool| PS[Product search<br/>Qdrant]
    A -->|tool| FAQ[FAQ knowledge base<br/>Qdrant]
    A -->|tool| SH[Shopify orders]
    A --> R[Reply to widget]
```

![N8N Workflow Diagram](n8n-workflows/workflow-diagram.png)

---

## 🛠️ Technology Stack

| Component | Technology | Role |
|-----------|------------|------|
| **LLM** | **Google Gemini** (primary + fallback) | Core reasoning & response generation |
| **Orchestration** | **N8N** | Workflow automation & agent routing |
| **Vector DB** | **Qdrant Cloud** | Storing product & FAQ embeddings for RAG |
| **Database** | **Supabase (PostgreSQL)** | Conversation history & customer data |
| **Embedding** | **Gemini embedding-001** | Generating vector embeddings |
| **E-commerce** | **Shopify** | Product catalog & order management platform |
| **Frontend** | **HTML/JS/CSS** | Embedding chat widget for Shopify storefront |

---

## 📂 Repository Structure

```
AI-Ecommerce-Support-Agent/
├── .agent/                 # Agent skills & context
├── chat-widget/            # Frontend chat widget (Vanilla JS/CSS)
│   ├── index.html          # Local testing file
│   ├── widget.js           # Widget logic
│   └── widget.css          # Widget styling
├── database/               # Database management
│   ├── migrations/         # Supabase SQL schemas
│   └── scripts/            # Node.js scripts for seeding & syncing
├── docs/                   # Detailed documentation
│   ├── architecture.md     # System architecture deep-dive
│   ├── database-schema.md  # SQL schema reference
│   └── setup-guide.md      # Full setup walkthrough
├── n8n-workflows/          # N8N Workflows
│   ├── main-workflow.json  # ✅ MAIN WORKFLOW (Import this)
│   └── workflow-diagram.png
└── README.md               # This file
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- N8N (Self-hosted or Cloud)
- Supabase Account
- Qdrant Cloud Account
- Google AI Studio API Key (Gemini)

### 1. Clone & Setup
```bash
git clone https://github.com/Wajid16/AI-Ecommerce-Support-Agent.git
cd AI-Ecommerce-Support-Agent
npm install
```

### 2. Configure Environment
Rename `.env.example` to `.env` and add your API keys:
```bash
cp .env.example .env
# Edit .env with your credentials for Supabase, Qdrant, Gemini, etc.
```

### 3. Database Setup
Run the SQL migrations in your Supabase SQL editor from `database/migrations/001_initial_schema.sql`.

### 4. Seed Knowledge Base
```bash
# detailed instructions in docs/setup-guide.md
npm run setup:qdrant   # Create vector collections
npm run setup:faqs     # Upload FAQ embeddings
npm run sync:products  # Sync Shopify products to Qdrant
```

### 5. Import N8N Workflows
Import `n8n-workflows/main-workflow.json` into your N8N instance. This single file contains the entire agent logic. Configure credentials as described in `docs/setup-guide.md`.

---

## 🧪 Testing

You can test the system locally using the chat widget:
1. Open `chat-widget/index.html` in your browser.
2. Ensure your N8N webhook URL is updated in `chat-widget/widget.js`.
3. Start chatting!

**Example queries:**
- *"Do you have any red hoodies?"* (Product Search)
- *"Where is my order #1001?"* (Order Status)
- *"What is your return policy?"* (RAG FAQ)

---

## 📄 Documentation

- [**Setup Guide**](docs/setup-guide.md): Step-by-step installation instructions.
- [**Architecture**](docs/architecture.md): Technical deep-dive.
- [**Database Schema**](docs/database-schema.md): ERD and table definitions.

---

## 👨‍💻 Authors

**Wajid Javed** & **Naveed Soomro**  
*University of Sindh, Jamshoro*  
Final Year Project (FYP)  
*Building the future of autonomous e-commerce support.*

---
*License: MIT, see [LICENSE](LICENSE)*
