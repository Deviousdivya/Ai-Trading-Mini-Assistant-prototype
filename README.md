# Signal Lab — AI Trading Research Assistant

Signal Lab is a small, front-end prototype for turning a natural-language market question into a backtest-ready experiment. It intentionally stops before running a backtest: the goal is to make the research hypothesis precise enough to test.

## Run locally

```bash
npm install
npm run dev
```

Then open the local Vite URL shown in the terminal.

## What it does

1. Accepts a plain-English research question.
2. Extracts a typed experiment specification: instrument, timeframe, direction, entry, filter, exit, holding period, and objective.
3. Calculates a transparent confidence score from the completeness of that extraction.
4. Detects decision-critical missing fields (rather than silently guessing) and asks a targeted follow-up with quick choices.
5. Shows a clean experiment blueprint that is shaped for a future backtesting service.

Try: `Does buying NIFTY after a 1% fall work better during high-volatility periods?`

## Architecture

The app is deliberately a small, single-page React + TypeScript application:

```
Question → parseQuestion() → ParseResult / Experiment → UI + clarification state
```

`parseQuestion()` is a deterministic prototype NLP adapter. It recognizes a handful of instruments, percentage moves, consecutive down days, moving-average triggers, volatility qualifiers, holding periods, and research intent. It returns the same stable object an LLM extraction service would return, including gaps and confidence. This keeps rendering and future backtest code independent from the extraction provider.

For production, I would replace the implementation behind this adapter with an LLM using structured JSON output validated by a schema (for example Zod), retain deterministic validation for values such as tickers and timeframes, and persist both the original question and the resolved experiment.

## Technology

- React + TypeScript + Vite
- CSS only for the visual system; no component-library dependency
- Lucide React for small interface icons

## Key product decisions

- **Clarify, don’t assume:** A holding period or exit rule changes a strategy result materially, so the prototype calls it out explicitly.
- **Experiment first:** The screen produces a research specification, not a chatbot transcript. It helps users see exactly what will be tested.
- **Backtest seam:** `Experiment` is a typed, serializable object that can be posted to a future `/experiments` or backtesting API.
- **Appropriate scope:** No market data or brokerage integration is included; those would distract from the assignment’s core ambiguity and experiment-design problem.

## AI-use note

I used OpenAI Codex as an AI coding assistant to scaffold the React implementation, refine the interaction and visual design, and review the TypeScript/CSS for consistency. I personally designed the product flow, the experiment schema, ambiguity policy, parsing rules, and the architecture boundary for a future LLM/backtest integration; I reviewed and adjusted the generated code.

## With more time

- Add an LLM structured-output provider with evaluations against a question set.
- Let users edit every extracted field and use multi-turn clarification to update the experiment.
- Add historical market-data integration, transaction-cost assumptions, and a simple backtest result view.
- Save experiments and show prior related research to support the platform’s long-term memory goal.
