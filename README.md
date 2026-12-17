![Vaibhav Dubey — Backend & Applied AI Engineer. I question assumptions, trace how things connect, and simplify the design.](./signal.svg)

I build backend systems and AI tools in **TypeScript, Node.js, and Python**. I’ve shipped visual search across **400,000+ designs** and led a backend migration for **50,000+ active users**.

I also shared the [skills and review workflow](https://github.com/vaibhav-space/my-ai-coding-workflow) I use with coding agents. It’s picked up **350+ stars** and **48 forks**.

**Open to backend and applied AI roles** · [LinkedIn](https://www.linkedin.com/in/vaibhav-space/) · [Email me](mailto:vaibhavdubey0902@gmail.com)

## Systems I’ve shipped

**Visual search for jewelry.** A retailer has a phone photo. The catalog has CAD renders. I fine-tuned SigLIP 2 to match the two, improving top‑1 accuracy by **35%**, and served the search API with FastAPI and Qdrant.

**A shared backend for five mobile apps.** I led the move from PHP to TypeScript and PostgreSQL. We cached learner progress in Redis and cut API latency from **2.5 seconds to 200 milliseconds**.

**AI agents for retail operations.** I built an MCP server with **70 schema-validated tools** and safeguards against permanent deletion. I also used LangGraph to coordinate 17 tools for invoicing, orders, and catalog creation.

**Marketplace publishing.** My Node.js pipeline published **350,000+ eBay listings**. BullMQ and Redis handled retries and kept requests within API rate limits.

## [SmartRoute](https://github.com/vaibhav-space/SmartRoute) · Open-source LLM gateway

I built an OpenAI-compatible gateway that selects models by task complexity, capabilities, and verified outcomes. When a customer supplied [two order IDs](https://github.com/vaibhav-space/SmartRoute#which-order-did-the-customer-mean), the app’s check blocked the first answer. A budgeted retry returned a request for clarification.

- [Context selection](https://github.com/vaibhav-space/SmartRoute/blob/main/experiments/semantic/README.md#linked-evidence-results) used **44.9% fewer input tokens** than full history, with 31 vs. 29 exact matches across 40 synthetic conversations.
- [Verified fallback](https://github.com/vaibhav-space/SmartRoute/blob/main/SQL_REPLAY.md) solved **16/18 SQL tasks** vs. 15/18 for the higher-tier model alone, at **39% lower estimated cost**. It took longer and accepted one wrong answer.

[Follow a request →](https://vaibhav-space.github.io/SmartRoute/) · [Inspect 40 cases](https://vaibhav-space.github.io/SmartRoute/#results) · [Run locally](https://github.com/vaibhav-space/SmartRoute#quickstart)

## More open source

**[GhostCUA](https://github.com/vaibhav-space/ghost-cua)** · I wanted my AI agent to use my Mac while I was still using it. I built a Python MCP server that works in background apps without taking over my mouse or keyboard.

**[vindex](https://github.com/vaibhav-space/vindex)** · A diagram and a spoken explanation can tell different parts of the story. I built a local video index that combines transcripts, on-screen text, and scene summaries. [Read the docs →](https://vaibhav-space.github.io/vindex/)

**[try-on](https://github.com/vaibhav-space/try-on)** · I used MediaPipe and WebGL to fit glasses to a moving face using photos of the frames from several angles. [Try it with your camera →](https://vaibhav-space.github.io/try-on/)
