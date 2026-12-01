# trade-compass wiki

A personal US-equity research assistant. It syncs brokerage positions, runs them through a LangGraph multi-agent pipeline, and sends **BUY / HOLD / SELL** verdicts with reasoning to Telegram. It is read-only against the real brokerage accounts and never places a real order. A [paper-trading experiment](Paper-trading) trades the high-confidence verdicts in Moomoo's simulated account, to measure whether they are worth following. Nothing here is investment advice.

The [README](https://github.com/PCBZ/trade-compass#readme) is the quick start. This wiki explains how the pieces work and why they are the way they are.

## Map

**Overview**
- [Architecture](Architecture): components and data flow
- [Analysis pipeline](Analysis-pipeline): the LangGraph nodes, and which of them call an LLM
- [Data sources](Data-sources): what each upstream feeds, with links to their docs
- [Paper trading](Paper-trading): the simulated-account experiment and its daily report

**The LLM layer**
- [LLM provider](LLM-provider): Gemini through the OpenAI-compatible endpoint
- [Fallback and failure modes](Fallback-and-failure-modes): what happens when a call fails or is slow

**Operations**
- [Deployment and releases](Deployment-and-releases): tag-triggered CD
- [Infrastructure as code](Infrastructure-as-code): Terraform layout and the deployer's roles
- [Secrets](Secrets): where keys live and how they reach Cloud Run
- [Observability](Observability): the decision log and what is not logged

**Reference**
- [Configuration](Configuration)
- [Telegram commands and REST API](Telegram-commands-and-REST-API)
- [Known limits](Known-limits)
- [Data models](Data-models)
- [Repository structure](Repository-structure)

**History**
- [Proposal](Proposal): the original system design, written before the current data sources, LLM and pipeline. Kept for reference; where it disagrees with the pages above, they are right.
