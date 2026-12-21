![Awesome Conversational AI & Chatbots Banner](assets/banner.svg)

<p align="left">
<a href="https://github.com/ishandutta2007/Awesome-Awesom--Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-squrre&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Conversational-AI-Chatbots/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Conversational-AI-Chatbots?style=social" alt="GitHub_Stars" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Conversational-AI-Chatbots/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Conversational-AI-Chatbots?color=blue" alt="License" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🤖 Awesome Conversational AI & Chatbots

**Curated Directory of Top Conversational AI Platforms, NLU Frameworks, Dialogue Management Engines & Open-Source Chatbot Builders**  
*Last updated: March 2026*

This repository tracks the best **SaaS conversational AI platforms** and **open-source chatbot frameworks** for building text- and voice-based AI assistants. Whether you are evaluating enterprise NLU services with visual flow builders or self-hosted, privacy-first dialogue management frameworks, this guide helps engineering and product teams compare pricing, free tier limits, company scale, and community adoption.

> **Open-Source Emphasis:** Self-hosted conversational AI frameworks (anchored by **Rasa**, **Leon**, **Botpress**, **ChatterBot**, **Botkit**, and **Opsdroid**) are ideal for teams in regulated industries seeking data sovereignty, zero per-interaction SaaS fees, and full control over model behavior and conversation data.

---

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **Conversational AI & Chatbots** market is valued at approximately **$14.3B–$15.8B in 2025** and is projected to reach **$17.7B–$19.7B in 2026** (growing at ~22%–25% CAGR), fueled by enterprise adoption of LLM-powered agents, voice automation, and omnichannel customer support.  
The sector exhibits a **hybrid market structure**: **concentrated** at the foundational infrastructure and hyperscaler layer (dominated by Google, Microsoft, Amazon, and Oracle), while **highly fragmented** at the application, vertical-specific, and open-source orchestration layers where specialized platforms and frameworks compete on customization, compliance, and developer experience.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by Company Size (Revenue / Valuation, descending).*

| Platform | Description | Company Size (Revenue / Valuation) | Pricing | Free Tier Limits |
| --- | --- | --- | --- | --- |
| **[Google Dialogflow](https://cloud.google.com/dialogflow)** | Managed NLU service with easy onboarding and Google ecosystem integration. Best for rapid prototyping or teams prioritizing speed of delivery over deep customization. | ~$350B+ annual revenue (Alphabet / Google, ~$2T+ market cap) | Dialogflow ES: ~$0.002/text request; Dialogflow CX: $0.007/chat turn (Flows), $0.012/request (Playbooks) | ES: Free-forever Trial Edition (restricted quotas); CX: 12-month trial with $600 (Flows) / $1,000 (Playbooks) credits + 10 GiB/mo free data store |
| **[Oracle Digital Assistant](https://www.oracle.com/chatbots/)** | Enterprise conversational AI platform with prebuilt skills for Oracle applications and custom skill development. Positioned for organizations invested in Oracle's cloud ecosystem. | ~$53B+ annual revenue (Oracle, ~$400B+ market cap) | Pay-as-you-go via OCI Universal Credits; metered per block of 250 requests/hour minimum per active instance | No Always Free tier; 30-day free trial with $300 OCI credit (usage actively metered at 250 req/hr minimum) |
| **[Kore.ai](https://kore.ai/)** | Enterprise conversational AI platform positioned for businesses wanting multi-channel deployment without a large upfront commitment. | $500M–$1.2B valuation (~$100M–$500M est. revenue) | Essential tier starts at ~$50–$60/mo (billed annually); Pay-as-you-go at ~$0.20 per 15-min session | No permanent free plan; 90-day developer evaluation with $500 in free trial credits |
| **[Cognigy](https://www.cognigy.com/)** | Enterprise conversational AI platform focused on voice and chat automation. Positioned for large organizations needing robust telephony integration and enterprise governance. | Acquired by NICE for $955M (~$37M+ ARR) | Starts at ~$2,500/month (billed by billable conversations up to 50 inputs/24h + voice/add-ons) | No self-serve free tier or public free trial; custom PoC/trial environment available via sales |
| **[Ada](https://www.ada.cx/)** | AI-powered customer service automation across chat, voice, and email. Positioned for support teams wanting no-code AI agent building with automated resolution workflows. | Acquired by Dialpad for ~$430M (prev. $1.2B Series C valuation; ~$50M ARR) | Starts at ~$30,000–$36,000/year (custom enterprise quote based on conversation volume) | No self-serve free tier or public free trial; custom demo/PoC available via sales |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending).*

- **[Rasa](https://github.com/RasaHQ/rasa)** [![GitHub_Stars](https://img.shields.io/github/stars/RasaHQ/rasa?style=social&color=white)](https://github.com/RasaHQ/rasa/stargazers)  
  **The leading open-source framework for production conversational AI with full data control.** **Apache-2.0 licensed**, Python-based, runs fully on-premises, in private cloud, or hybrid architectures—critical for banking, government, and healthcare. **LLM-agnostic architecture** with NLU (intent classification, entity extraction), dialogue management for multi-step flows, custom actions, and enterprise auditability. *(Note: Rasa X community edition is discontinued.)*

- **[Leon](https://github.com/leon-ai/leon)** [![GitHub_Stars](https://img.shields.io/github/stars/leon-ai/leon?style=social&color=white)](https://github.com/leon-ai/leon/stargazers)  
  **Open-source personal assistant** that can live on your server. Built with Node.js and Python, Leon supports voice and text interactions, modular skills, and offline/privacy-preserving execution for developers building customizable personal AI assistants.

- **[Botpress](https://github.com/botpress/botpress)** [![GitHub_Stars](https://img.shields.io/github/stars/botpress/botpress?style=social&color=white)](https://github.com/botpress/botpress/stargazers)  
  **Developer-friendly open-source alternative with a visual flow editor.** **MIT licensed** for integrations, devtools, and SDKs. Combines a visual conversation builder with code escape hatches, a built-in CMS for rich content (cards, carousels, buttons), and an embeddable webchat frontend.

- **[ChatterBot](https://github.com/gunthercox/ChatterBot)** [![GitHub_Stars](https://img.shields.io/github/stars/gunthercox/ChatterBot?style=social&color=white)](https://github.com/gunthercox/ChatterBot/stargazers)  
  **Python-based machine learning conversational dialog engine** that generates automated responses to user inputs using a selection of language-independent training corpora and pluggable storage/logic adapters.

- **[Botkit](https://github.com/howdyai/botkit)** [![GitHub_Stars](https://img.shields.io/github/stars/howdyai/botkit?style=social&color=white)](https://github.com/howdyai/botkit/stargazers)  
  **Open-source developer tool** for building chat bots, apps, and custom integrations across major messaging platforms (Slack, Microsoft Teams, Webex, Facebook Messenger, and Twilio) with middleware and conversation state management.

- **[Opsdroid](https://github.com/opsdroid/opsdroid)** [![GitHub_Stars](https://img.shields.io/github/stars/opsdroid/opsdroid?style=social&color=white)](https://github.com/opsdroid/opsdroid/stargazers)  
  **Open-source ChatOps and bot framework** written in Python, designed to connect chat platforms (Slack, Matrix, Mattermost, Discord) with automation skills, NLU parsers (Rasa, Dialogflow, Recast), and event-driven workflows.

- **[yoio](https://github.com/bitchballout/yoio-bot)**  
  **Open-source Brazilian chatbot with no AI and no language model.** **MIT licensed**, rule-based Android app that learns from conversation and builds its own replies with bidirectional Markov chains, PCFG, POS tagging, BM25 and reranking.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing table/list format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

⭐ Star the repo if you find it useful!

---

## 💖 Support

Thank you for exploring **Awesome Conversational AI & Chatbots**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** it to customize or contribute
- 📢 **Sharing** it with your team and community
- ☕ **[Buying me a coffee / Sponsoring on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Conversational-AI-Chatbots&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Conversational-AI-Chatbots&type=date&legend=top-left)

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Conversational AI platforms process user conversations and potentially sensitive PII; enforce data retention policies, PII redaction, and compliance with applicable privacy regulations. **Self-hosted frameworks keep conversation data on your infrastructure**, while SaaS platforms transmit data to third parties.
- Validate pricing, quotas, and licensing directly with each vendor or repository before production deployment.

---

**Made for conversational AI developers, product teams, and organizations building customer-facing assistants.**  
Let's make conversational AI and chatbots more open, controllable, and privacy-preserving.
