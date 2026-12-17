![Vaibhav Dubey — Backend & Applied AI Engineer. I question assumptions, trace how things connect, and simplify the design.](./signal.svg)

I build backend systems in **TypeScript, Node.js, and Python**. My work spans LLM routing, visual search, and distributed job queues. I’m especially interested in how software can catch a model’s mistakes before they reach a user.

**Open to backend and applied AI roles** · [LinkedIn](https://www.linkedin.com/in/vaibhav-space/) · [Email me](mailto:vaibhavdubey0902@gmail.com)

## [SmartRoute](https://github.com/vaibhav-space/SmartRoute) · An open-source LLM gateway

**What should an AI assistant do when a customer gives it two order IDs?**

In [one of my support tests](https://github.com/vaibhav-space/SmartRoute#which-order-did-the-customer-mean), the customer mentioned both `QR-780` and `Zm-410`. Picking either would be a mistake. The first response failed the app’s check. SmartRoute withheld it, checked the remaining budget, and tried a second model. Here’s what reached the app.

```json
{"action":"clarify","value":""}
```

I built SmartRoute so developers can control both **which model answers** and **which answers get through**. Its OpenAI-compatible API supports routing by task complexity, model capabilities, and verified past outcomes. Each request leaves a receipt showing every attempt and its cost.

| What I tested | What I learned |
| --- | --- |
| [Can we send less history?](https://github.com/vaibhav-space/SmartRoute/blob/main/experiments/semantic/README.md#linked-evidence-results) | Linking related facts across turns used **44.9% fewer input tokens** than full history. Exact matches rose from 29 to 31 on 40 synthetic conversations. |
| [When is a retry worth it?](https://github.com/vaibhav-space/SmartRoute/blob/main/SQL_REPLAY.md) | Verified fallback got **16/18 SQL tasks** right at **39% lower estimated cost** than always using the higher-tier model (15/18). It took longer and let one wrong answer through. |

**[Follow a request through the gateway →](https://vaibhav-space.github.io/SmartRoute/)** · [Inspect 40 cases](https://vaibhav-space.github.io/SmartRoute/#results) · [Run locally](https://github.com/vaibhav-space/SmartRoute#quickstart)

## Systems I’ve shipped

### Visual search and automation for online retail

**Finding a ring from a phone photo.** Retailers search with photos taken under uneven lighting. The catalog contains clean CAD renders. I fine-tuned SigLIP 2 to match the two and served retrieval with FastAPI and Qdrant across **400,000+ designs**, improving top‑1 accuracy by **35%**.

**Giving agents access to a live catalog.** I built an MCP server with **48 schema-validated tools** and safeguards against permanent deletion. For the retailer assistant, I used LangGraph and TypeScript to coordinate 17 tools across invoicing, orders, and catalog creation.

**Publishing inventory at scale.** I built a Node.js pipeline that published **250,000+ eBay listings**, using BullMQ and Redis to queue retries and respect API rate limits.

### A shared backend for five learning apps

I led the migration of five mobile apps serving **50,000+ active users** from PHP to a shared TypeScript and PostgreSQL backend. We cached learner progress in Redis and brought API latency down from **2.5 seconds to 200 milliseconds**.

## More open source

**[My AI coding workflow](https://github.com/vaibhav-space/my-ai-coding-workflow)** · I shared the skills and workflow I use every day with AI coding agents. The routine is simple — plan the change, poke holes in the plan, then audit the diff. It’s picked up [350+ stars](https://github.com/vaibhav-space/my-ai-coding-workflow/stargazers) so far.

**[GhostCUA](https://github.com/vaibhav-space/ghost-cua)** · I wanted my AI agent to use my Mac while I was still using it. So I built a Python MCP server that lets it work in background apps while I keep my cursor and keyboard focus.

**[vindex](https://github.com/vaibhav-space/vindex) · Search inside a video.** A spoken explanation and a diagram on screen can tell different parts of the story. I built a local pipeline that combines transcripts, on-screen text, and scene summaries into a searchable index. [Explore the docs →](https://vaibhav-space.github.io/vindex/)

**[try-on](https://github.com/vaibhav-space/try-on) · Try on glasses in the browser.** I used MediaPipe face tracking and WebGL to fit eyewear to a moving face using product photos from several angles. Each new frame can skip the 3D modeling step. [Try it with your camera →](https://vaibhav-space.github.io/try-on/)
