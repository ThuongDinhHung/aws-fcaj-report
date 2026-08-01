---
title: "Event 5"
date: "2026-08-01"
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Report on “AWS FCAJ Agent Forge - Deepdive - Day 1”

### Event Objectives

- Understanding Agentic AI: grasping architecture, autonomy levels, multi-protocol models (MCP, A2A), and selecting specialized AI models for each task.
- Exploring Amazon Bedrock AgentCore: in-depth analysis of AgentCore Runtime, AgentCore Gateway, AgentCore Identity, versioning mechanisms, session isolation, and authentication security.
- Building a Refund Agent connected to external tools, validating Cognito, and automating development and deployment through Kiro AI with steering files in a hands-on lab.

### Speakers

- **Nghia Tran** – Agentic SA.
- **Anh Pham** – Cloud Consultant, G-AsiaPacific Vietnam.

### Highlights

1. **Concepts & Levels of Autonomy in Agentic AI**
   - Agentic AI is a software system with partial or full autonomy, leveraging AI for reasoning, planning, and executing complex task chains to achieve predefined goals without constant human intervention.
   - Autonomy levels range from Simple Assistant and Chatbot to **Autonomous Virtual Workers**.
   - Connection protocols: MCP and A2A (Agent-to-Agent Protocol).

2. **Selecting AI Models by Task**
   - **Claude 3.5 Sonnet**: optimized for code engineering and complex programming.
   - **ChatGPT / OpenAI**: optimized for advanced reasoning and diverse natural language processing.
   - **Gemini**: suitable for vision tasks and multimodal analysis.

3. **Amazon Bedrock AgentCore Architecture**
   - **Multi-protocol support**: flexible support for common connection standards, including HTTP, MCP, and A2A.
   - **AgentCore Runtime**: the main execution environment for the agent, tightly interacting with Gateway and Identity.
   - **Endpoints & Versioning**: enable agent version management, create independent staging/production endpoints for safe testing and rollback.
   - **Session Isolation**: ensures strict separation of session context and data between users, strengthening privacy and security.

4. **AgentCore Identity & Gateway**
   - **Inbound Authentication**: authenticates incoming requests via IAM or JWT tokens; supports AWS Cognito.
   - **Outbound Authentication**: manages and provides secure credentials for the agent to access external resources and systems.
   - **AgentCore Gateway**: allows tool initialization and discovery, enforces tool access permissions, and integrates human-in-the-loop checkpoints for sensitive actions such as refund approval.

5. **Hands-on Lab**
   - Built a Refund Agent to handle refund business processes using AgentCore and connect it to real-time tools.
   - Used Kiro to develop the Web UI and configure Amazon Cognito for user authentication and permission management.
   - Used Kiro AI together with steering files to automatically generate code, package, deploy the system, and maintain secure session connections with AWS.

### Key Lessons Learned

- **Design & Operational Thinking**
  - Shift from writing fixed scripts to designing environments where agents can reason and choose the appropriate tools.
  - Do not rely on a single model for all tasks; combine multiple models (AWS AgentCore, Gemini, OpenAI, etc.) to optimize cost and performance.

- **Technical Architecture**
  - Applying MCP and A2A simplifies the extensibility of tools and communication between multiple agents.
  - Session Isolation combined with Inbound/Outbound Authentication helps prevent data leakage between users.

### Applying to Work
- Standardize the integration of internal tools into the MCP (Model Context Protocol) standard to make sharing across AI agents in the enterprise easier.
- Apply a Hybrid Model Selection approach—using Claude Sonnet for CI/CD code generation systems and Gemini for OCR and document image processing systems.
- Build a governance framework for agents using Bedrock AgentCore Gateway, including human approval flows for high-value transactions.

### Event Experience
- This event provided a comprehensive and practical view, from modern Agentic AI architecture theory to concrete deployment on the AWS Bedrock AgentCore platform.

#### AgentCore Architecture & Security
- Understand how clearly separating Runtime, Gateway, and Identity makes the agent system both flexible and scalable while meeting enterprise security standards.
- Experience session isolation that effectively resolves the problem of leaking user context in real-world applications.

#### Hands-on Practice & Kiro AI Experience
- Directly master the process of building a Refund Agent connected to real-time tools and secured with Amazon Cognito.
- See the strong value of Kiro AI when combined with steering files for automatically generating project structure, producing accurate code, and automating deployment to AWS.

#### Event Photos

<img src="/images/4-EventParticipated/event_5.png" alt="Event 5" width="450"/>
