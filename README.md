OmniSwiggy Agent

OmniSwiggy Agent is an autonomous, context-aware AI orchestrator built on the OpenClaw framework. It securely integrates with Swiggy’s Model Context Protocol (MCP) servers to handle food delivery, grocery shopping (Instamart), and dining reservations (Dineout) through natural language reasoning.

Unlike standard applications, OmniSwiggy acts as a hyper-personalized "Swiggy Brain." It deeply understands user constraints—such as strict monthly budgets, dietary restrictions, and specific caloric goals—and dynamically sequences the right Swiggy APIs to fulfill complex, multi-step lifestyle needs.

Key Capabilities

Dynamic API Orchestration: Automatically selects and chains tools across all three Swiggy domains (Food, Instamart, Dineout) based on real-time conversational context.

Contextual Memory (Health & Budget): Maintains persistent user profiles. If a user only has ₹500 left in their weekly budget or has already consumed 2000 calories, the agent filters recommendations and constructs carts accordingly.

Secure Docker Sandboxing: Runs entirely within isolated Docker containers to prevent unauthorized network access, keeping API keys, OAuth tokens, and personal data strictly secure.

Human-in-the-Loop (HITL) Execution: While the agent can freely search menus and check table availability, any financial mutation API (checkout, place_food_order, book_table) requires an explicit approval from the user via the chat interface.

Architecture Overview

The application relies on a decoupled, containerized architecture designed for maximum security and flexible tool execution:

[ User Interface ]  (Telegram / WhatsApp / Local CLI)
       │
       ▼
[ OpenClaw Gateway ] ──(Human-in-the-loop Approvals)──┐
       │                                              │
       ▼                                              ▼
[ Docker Sandbox (OpenClaw Runtime) ]          [ Persistent Memory DB ]
       │  ├── LLM Core (Claude 3.5 / Gemini)       (Budgets, Macros, Prefs)
       │  └── MCP Tool Registry
       │
       ▼
[ Swiggy MCP Endpoints ]
  ├── Food API (search, cart, order)
  ├── Instamart API (products, checkout, track)
  └── Dineout API (search, slots, book)



Example Agent Scenarios

The Post-Workout Replenishment:

User: "I just finished a heavy lift. I have ₹400 left. Get me something high protein."

Agent Action: Queries Food MCP for "high protein meals under ₹400", cross-references user macro goals in memory, proposes a specific Grilled Chicken bowl, and drafts the cart. Awaits user approval to call place_food_order.

The Smart Pantry Auto-Fill:

User: "I'm hosting 4 friends for movie night tomorrow."

Agent Action: Uses Instamart MCP to search for popcorn, cold drinks, and nachos. Calculates quantities for 4 people, creates an Instamart cart, calculates the total, and presents the cart for checkout approval.

The Budget Dining Concierge:

User: "Plan a dinner date for Friday night."

Agent Action: Cross-references the user's remaining monthly spend allowance. If the budget is tight, it uses the Dineout MCP to filter specifically for restaurants offering 20-30% discounts and checks get_available_slots for Friday at 8 PM.

Prerequisites & Setup

Note: This repository is currently being prepared for integration with the Swiggy Builders Club program. Full setup instructions will be finalized upon receiving MCP Sandbox API keys.

Requirements

Docker and Docker Compose

Python 3.11+

OpenClaw CLI installed globally

LLM API Key (Anthropic Claude 3.5 or Google Gemini 1.5 Pro)

Swiggy MCP Developer Credentials (Pending Approval)

Local Deployment (Draft)

Clone the repository:

git clone [https://github.com/yourusername/OmniSwiggy-Agent.git](https://github.com/yourusername/OmniSwiggy-Agent.git)
cd OmniSwiggy-Agent



Configure Environment:
Copy the example environment file and add your credentials:

cp .env.example .env
# Add your Swiggy MCP keys, OAuth Redirect URI (e.g., http://localhost:8000/callback), and LLM keys.



Spin up the Sandbox Environment:

docker-compose up --build



The OpenClaw Gateway will initialize on http://localhost:8000.

Security & Privacy Posture

Running an autonomous agent with access to live commerce APIs requires strict guardrails. This project enforces:

Network Isolation: The OpenClaw runtime container only has outbound network permissions to configured LLM providers and mcp.swiggy.com.

Action Boundaries: Read-only APIs (like search_restaurants or search_products) are fully autonomous. Write/Mutation APIs trigger a mandatory Gateway pause for human validation.

Data Localization: User budgets, dietary restrictions, and historical context are kept locally in the containerized database. They are never transmitted externally except as strict context injected into the LLM prompt.

Swiggy Builders Club Initiative

This project is formulated specifically for the Swiggy Builders Club program. The objective is to demonstrate the transformative power of the Model Context Protocol when applied to complex, multi-domain AI commerce orchestration.

If you are a reviewer from Swiggy: Thank you for reviewing this architecture! I am looking forward to connecting the live MCP endpoints and demonstrating the full reasoning loop.

Created by Balaji V
