# Awesome-Conversational-AI-Chatbots

## Top Conversational AI & Chatbots Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on NLU Frameworks, Dialogue Management & Self-Hosted Bot Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Conversational AI & Chatbots**. These tools help teams build text- and voice-based assistants that understand intent, manage context, and connect to messaging channels—covering everything from managed NLU services with visual builders to self-hosted frameworks that give you full control over training data, dialogue logic, and deployment.

**Examples** include Rasa, Botpress, Oracle Digital Assistant, Kore.ai, Google Dialogflow, and OpenDialog (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted conversational AI, open-source dialogue management, and community-driven bot frameworks—ideal for teams in regulated industries seeking data sovereignty, avoiding per-interaction SaaS fees, and maintaining full control over model behavior and conversation data. The open-source landscape is anchored by **Rasa** as the leading production framework with 21,400+ GitHub stars and full on-premises deployment , while **Botpress** offers a developer-friendly visual alternative and **OpenDialog** provides an open-source framework for complex multi-turn dialogue .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limits |
| --- | --- | --- | --- |
| **[Oracle Digital Assistant](https://www.oracle.com/chatbots/)** | Enterprise conversational AI platform with prebuilt skills for Oracle applications and custom skill development. Positioned for organizations already invested in Oracle's cloud ecosystem. | Pay-as-you-go via OCI Universal Credits; metered per block of 250 requests/hour minimum per active instance | No Always Free tier; 30-day free trial with $300 OCI credit (usage actively metered at 250 req/hr minimum) |
| **[Kore.ai](https://kore.ai/)** | Enterprise conversational AI platform positioned for businesses wanting multi-channel deployment without a large upfront commitment. | Essential tier starts at ~$50–$60/mo (billed annually); Pay-as-you-go at ~$0.20 per 15-min session | No permanent free plan; 90-day developer evaluation with $500 in free trial credits |
| **[Google Dialogflow](https://cloud.google.com/dialogflow)** | Managed NLU service with easy onboarding and Google ecosystem integration. Best for rapid prototyping or teams prioritizing speed of delivery over deep customization. | Dialogflow ES: ~$0.002/text request; Dialogflow CX: $0.007/chat turn (Flows), $0.012/request (Playbooks) | ES: Free-forever Trial Edition (restricted quotas); CX: 12-month trial with $600 (Flows) / $1,000 (Playbooks) credits + 10 GiB/mo free data store |
| **[Ada](https://www.ada.cx/)** | AI-powered customer service automation across chat, voice, and email. Positioned for support teams wanting no-code AI agent building with automated resolution workflows. | Starts at ~$30,000–$36,000/year (custom enterprise quote based on conversation volume) | No self-serve free tier or public free trial; custom demo/PoC available via sales |
| **[Cognigy](https://www.cognigy.com/)** | Enterprise conversational AI platform focused on voice and chat automation. Positioned for large organizations needing robust telephony integration and enterprise governance. | Starts at ~$2,500/month (billed by billable conversations up to 50 inputs/24h + voice/add-ons) | No self-serve free tier or public free trial; custom PoC/trial environment available via sales |

## Open-Source GitHub Projects

- **[Rasa](https://github.com/RasaHQ/rasa)**  
  **The leading open-source framework for production conversational AI with full data control.** **Apache-2.0 licensed**, Python-based, **21,400 GitHub stars and 4,910 forks** [citation:1][citation:7]. **Runs fully on-premises, in private cloud, or hybrid architectures**—critical for banking, government, and healthcare where sensitive data must stay within approved systems [citation:6]. **LLM-agnostic architecture** lets you integrate multiple language models and switch providers without redesigning orchestration logic [citation:6]. **Key capabilities**: **NLU** for intent classification and entity extraction, **dialogue management** for multi-step flows with conversation repair patterns, **custom actions** for backend integration, and **auditability** for enterprise governance [citation:6]. **Trade-off**: steeper learning curve—you write training data, configure pipelines, and handle deployment yourself [citation:12]. **Rasa X is no longer maintained**—the community edition tool for conversation-driven development has been discontinued [citation:15]. **Best for teams in regulated industries** that need complete ownership over bot behavior and data, and are willing to invest engineering effort for precision and long-term scalability [citation:6][citation:12].

- **[Botpress](https://github.com/botpress/botpress)**  
  **The most developer-friendly open-source alternative with a visual flow editor.** **MIT licensed** for the open-source repository (integrations, devtools, and SDKs) [citation:14]. **Visual flow editor** for mapping conversation paths while retaining the ability to drop into code for custom logic—handles both simple FAQ bots and complex multi-turn flows [citation:12]. **Built-in Content Management System** for managing bot responses, with support for rich content types (cards, carousels, action buttons, images, audio) and translation based on user language [citation:4]. **Webchat frontend** for embedding bots on websites, with React library and integrations for WordPress, Wix, and Webflow [citation:10]. **Botpress Cloud** handles hosting and deployment; the open-source repo provides integrations and devtools [citation:14]. **Trade-off**: the cloud platform is the primary product—self-hosting the full platform requires more effort than the cloud experience [citation:8]. **Best for developers wanting a quick-start framework** with visual tooling and flexibility, though with fewer enterprise integrations than Rasa [citation:6][citation:12].

- **[OpenDialog](https://github.com/opendialog-ai/opendialog)**  
  **Open-source framework for complex multi-turn, contextual conversations.** Designed for teams that need **visibility into how conversations are handled** and want tight control over dialogue logic [citation:6]. **Developer-friendly tools** for testing, debugging, and fine-tuning complex dialogues [citation:6]. **Customizable workflows**—extend or adjust conversation logic without being locked into rigid patterns [citation:6]. **Precision in conversation design** with nuanced rules and context handling for enterprise use cases [citation:6]. **Trade-off**: smaller ecosystem and lower commercial adoption—may require extra effort to integrate additional tools [citation:6]. **Best for teams that need deep control over dialogue flow** and are comfortable building supporting features themselves.

### Additional Strong Open-Source Options

- **Hermes Agent** — **MIT-licensed personal AI agent with learning memory and multiple execution backends** (262.8k GitHub stars) [citation:11]. **Defaults to smart command approval** and can create skills from experience [citation:11]. **Not a traditional chatbot framework**—focused on personal agent workflows rather than customer-facing conversational AI. Best as a reference for agent architectures with cautious approval defaults.
- **OpenClaw** — **MIT-licensed shared Gateway for multi-channel agent deployment** (394.4k GitHub stars) [citation:11]. Answers in 20+ channels including Discord, Slack, Teams, and WhatsApp, with native apps for macOS, iOS, Android, Windows, and Linux [citation:11]. **Not a NLU/dialogue framework**—it provides the channel and session layer for agents. Best as a reference for multi-channel agent gateways.

**Frameworks for building custom systems**: Choose **Rasa** for regulated industries needing full data control and production-grade NLU/dialogue management , **Botpress** for visual flow building with developer escape hatches , or **OpenDialog** for complex contextual dialogue with tight control . For multi-channel agent deployment, **OpenClaw** provides the gateway layer [citation:11].

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Conversational AI platforms process user conversations and potentially sensitive PII; enforce data retention policies, PII redaction, and compliance with applicable privacy regulations. **Self-hosted frameworks keep conversation data on your infrastructure**, while SaaS platforms transmit data to third parties.
- **Tool choice depends on whether you need data sovereignty, visual development, or dialogue precision.** **Rasa is the only open-source option designed for regulated industries**—it runs fully on-premises, is LLM-agnostic, and provides auditability for enterprise governance [citation:6]. **Botpress offers a visual flow editor** that sits between full-code and no-code, making it accessible to non-developers while retaining developer escape hatches [citation:12]. **OpenDialog is for teams needing complex multi-turn dialogue control**, though its smaller ecosystem means more integration work [citation:6]. **Rasa X is discontinued**—do not plan new deployments around it [citation:15]. **Dialogflow is managed and fast to start** but offers less control over the model itself [citation:12]. Validate whether you need on-premises deployment (Rasa), visual development (Botpress), or complex dialogue precision (OpenDialog) before committing.

---

**Made for conversational AI developers, product teams, and organizations building customer-facing assistants.**  
Let's make conversational AI and chatbots more open, controllable, and privacy-preserving.
