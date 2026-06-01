## Hi, I'm Anikesh

I build with LLMs and I come from a quant/markets background, so my work splits
across two tracks: **AI engineering** (agents, retrieval, evals) and **quant
development** (signal research and backtesting infrastructure). The throughline
is that I try to *measure* what I build — evals, robustness checks, honest
numbers, and I'm upfront about what a project does and doesn't prove.

📫 b.anikesh@gmail.com

### AI engineering

- **[sec_research_agent](https://github.com/Anikesh-99/sec_research_agent)** — a
  research agent that answers questions about SEC 10-K/10-Q filings with
  citations. Section-aware chunking and a retrieval eval I tuned over three
  rounds (recall@5 33% → 92%), including MMR reranking to fix section imbalance.
- **[llm_eval_harness](https://github.com/Anikesh-99/llm_eval_harness)** — a
  small framework for evaluating LLM outputs: rule-based graders plus an
  LLM-as-judge, behind pluggable interfaces. Runs and unit-tests fully offline
  with deterministic mocks (no API key needed).

### Quant development

- **[event_backtester](https://github.com/Anikesh-99/event_backtester)** — an
  event-driven backtesting engine with no look-ahead bias (signals fill at the
  next bar's open), realistic commission + slippage, and walk-forward train/test.
  Pure standard library.
- **[wq_alpha_research](https://github.com/Anikesh-99/wq_alpha_research)** — a
  disciplined post-mortem of ~400 WorldQuant alpha simulations: a
  robustness-gated selection funnel (259 tested → 30 survivors), not
  cherry-picked Sharpe.

### Systems

- **[bridge_card_game](https://github.com/Anikesh-99/bridge_card_game)** — a
  four-player, bridge-style card game played over TCP sockets. Standard library
  only; the interesting part is the turn-based protocol.

### Earlier projects

From my undergrad. I lost access to my original GitHub account, so I've rebuilt
and re-uploaded these — same projects, fresh commits.

- **[mern_portfolio](https://github.com/Anikesh-99/mern_portfolio)** — a
  full-stack portfolio site (React + Express + MongoDB) where the frontend pulls
  projects from an API.
- **[gpt2_quote_generator](https://github.com/Anikesh-99/gpt2_quote_generator)**
  — a Flask app that generates quotes from a theme using GPT-2. My first time
  putting a language model behind a web page.
- **[law_update_docs_addon](https://github.com/Anikesh-99/law_update_docs_addon)**
  — a Google Docs add-on that scrapes recent law changes into the document.

### Tools I reach for

Python · JavaScript/Node · React · Flask/Express · LangChain · MongoDB ·
pandas/numpy · Git
