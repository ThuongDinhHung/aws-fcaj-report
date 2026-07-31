---
title: "Event 1"
date: "2026-06-27"
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Summary Report: “FCAJ Community Day - June 2026”

### Event Objectives

- Share practical experiences about applying AI in Cloud infrastructure operations.
- Analyze the Single Agent and Multi-Agent architectures in enterprise systems.
- Introduce Voice AI solutions and their deployment model on AWS.

### Speakers

- **Steve Tran** – Founder, Cloud Thinker
- **Hieu Nghia** – Renova Cloud / AWS Community
- **Anh Kiet** – AWS Student Community Group / Rei AI
- **Anh Trung** – AWS Study Builder / CEO, Rei AI

### Key Highlights

1. **Current State of Cloud Infrastructure and Microservices**
   - Increasing complexity and technical debt as systems scale.
   - High operational cost, observability tooling, and staffing requirements.
   - Agentic AI as a solution to support engineers in incident handling, reduce manual work, and keep humans in the loop in production environments.

2. **Cloud Agentic Platform (Cloud Thinker)**
   - **Incident Investigation**: Reading logs and analyzing incidents in minutes instead of hours.
   - **Code and Infrastructure Review**: Automating QC and review before deployment, reducing bottlenecks in the SDLC.
   - **FinOps**: Using AI specialized in AWS and finance to automate cost optimization.

3. **Single Agent vs. Multi-Agent Architecture**
   - Single Agent: Suitable for simple tasks, but prone to context window overflow in complex workflows.
   - Multi-Agent: Better for cost and performance by using smaller models for simple tasks and larger models for reasoning; also supports RBAC on infrastructure.

4. **Voice AI Architecture and Execution on AWS**
   - Two main Voice AI architectures: End-to-End and a three-step pipeline.
   - **Demo deployment**: A product advisory assistant using AWS Bedrock Agent Core combined with Bedrock Knowledge Base (RAG).

### Key Takeaways

- **Design and Operational Mindset**
  - AI used in production must go through strict approval layers to avoid data or schema errors.
  - Agent development must be tied to real business processes rather than theoretical models.

- **Technical Architecture**
  - Multi-Agent should be used to control context window size, reduce latency, and apply RBAC.
  - Combining RAG (Knowledge Base) with Bedrock Agent helps reduce hallucinations in Voice AI.

- **Data and AI Strategy**
  - The increase in coding speed driven by AI can create bottlenecks in Quality Control if review and testing are not automated.

### Applying to Work

- **Applying Multi-Agent**: Clearly divide tasks among specialized agents to optimize tokens and cost.
- **Automating CI/CD Review**: Deploy AI agents to scan for security and infrastructure issues before code merge.
- **Testing Voice RAG**: Implement STT, Bedrock Agent, and TTS pipelines for enterprise data lookup scenarios.

### Event Experience

I felt that the workshop “FCAJ Community Day - June 2026” was a very meaningful experience, not only giving me deeper insight into professional workflows but also providing many useful ideas that can be applied in real work.

#### Learning from highly experienced speakers
- Listening to inspiring stories about Steve Tran’s career path and his entrepreneurial journey with Cloud Thinker.
- Gaining practical direction about IT recruitment trends in the AI era.

#### Practical technical experience
- Understanding the trade-offs between Single Agent and Multi-Agent architectures in real-world problems.
- Gaining a better grasp of the design mindset behind building AI systems that operate safely in production environments.

#### Applying modern tools
- Getting access to specialized Agentic AI platforms for Cloud, including Incident Management, FinOps, and Pen-testing.
- Learning about advanced Voice AI development tools on AWS infrastructure, such as AWS Bedrock and Knowledge Base.

#### Networking and exchanging ideas
- Expanding opportunities to connect with speakers and the community of students and technology professionals, especially through LinkedIn.

#### Lessons learned
- Starting to take action immediately is more important than spending too much time thinking about ideas.
- Learning how to integrate AI tools into daily work to improve efficiency instead of worrying about being replaced.

#### Event Photos

<img src="/images/4-EventParticipated/event_1.png" alt="Event 1" width="600"/>
