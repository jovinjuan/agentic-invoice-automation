# Agentic Invoice Processing & Financial Recap Automation

![Orchestrator](https://img.shields.io/badge/Orchestrator-n8n-FF6D5A?style=flat-square&logo=n8n&logoColor=white)
![AI Models](https://img.shields.io/badge/AI%20Models-Gemini%20%7C%20GPT-4285F4?style=flat-square)
![ERP](https://img.shields.io/badge/ERP-Odoo-714B67?style=flat-square&logo=odoo&logoColor=white)
![Database](https://img.shields.io/badge/Memory-PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Interface](https://img.shields.io/badge/Interface-Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white)
![Docker](https://img.shields.io/badge/Deployment-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

## 1. Overview
An end-to-end agentic workflow system built to automate physical invoice processing and financial recapitulation. The system utilizes a **Telegram** user interface with **Odoo ERP** using **n8n** as the workflow orchestrator. 
The AI Agent (powered by **Gemini** and **GPT** with **PostgreSQL** session memory) handles document extraction and reasoning, while a **Human-in-the-Loop (HITL)** mechanism step ensures financial records integrity.

## 2. Pain Point
Manual invoice recording and financial bookkeeping present several operational bottlenecks:
* **High Transcription Error Rate:** Manual entry from physical paper invoices into accounting systems often leads to item miscalculations, wrong pricing, or missed transactions.
* **Delayed Financial Recapitulation:** Accumulated physical receipts delay daily sales/purchase reconciliation.

**How This System Solves It:**  
Automates data extraction from invoice photos via Telegram and syncs directly with Odoo ERP, while enforcing a mandatory HITL confirmation gate (Approve/Reject) to guarantee 100% post-validation data accuracy and reduce manual recording time.


## 3. Tech Stack

| Component | Technology | Role in System |
| :--- | :--- | :--- |
| **Workflow Engine** | n8n (Self-Hosted) | Event-driven orchestration, webhook routing, and API integration |
| **AI Agent Models** | Google Gemini & OpenAI GPT | Multimodal invoice extraction, entity structuring, and reasoning |
| **Session Memory** | PostgreSQL | Persistent conversational state and staging transaction context |
| **User Interface** | Telegram Bot API | Document upload channel and interactive HITL approval interface |
| **ERP** | Odoo ERP | Automated recording of sales/purchase invoices and financial recaps |
| **Containerization** | Docker & Docker Compose | Local deployment environment |

## 4. Template n8n

<img width="5684" height="4935" alt="n8n Canvas" src="https://github.com/user-attachments/assets/b64d8c04-082b-4302-9dff-9832df93f318"/>

### Workflow Execution Flow
1. **Input Ingestion:** User sends an invoice image or financial recap command via Telegram.
2. **AI Extraction & Memory:** The AI Agent (Gemini) parses invoice headers and line items into a structured JSON payload while maintaining session context in PostgreSQL.
3. **Human-in-the-Loop (HITL) Gate:** The bot sends a formatted transaction summary with inline buttons (**Approve / Reject**). Execution pauses until user confirmation.
4. **Odoo ERP Sync:** Upon approval, n8n pushes validated records into Odoo ERP via API/JSON-RPC and returns a confirmation summary to Telegram.

## 5. Quick Start

### Prerequisites
* Docker & Docker Compose installed on your machine
* Accessible **Odoo ERP** instance
* API credentials for **Telegram Bot**, **Google Gemini**, **OpenAI GPT**, and **PostgreSQL**

### Step-by-Step Setup
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/jovinjuan/agentic-invoice-automation.git]
   cd agentic-invoice-automation
   ```

2. **Configure environment variables:**
   ```bash
   cp .env.example .env
   ```
   Open `.env` and fill in your actual API keys, PostgreSQL credentials, and Odoo connection parameters.

3. **Spin up the Docker containers:**
   ```bash
   docker-compose up -d
   ```

4. **Import and activate the n8n workflow:**
   * Access the n8n web interface at `http://localhost:5678`.
   * Click **Workflows > Import from File** and upload `workflow/Agentic-Invoice-Automation.json`.
   * Open each integration node (**Telegram**, **Gemini / OpenAI**, **PostgreSQL**, **Odoo**) and select/create your credentials.
   * Toggle the workflow status to **Active**.
