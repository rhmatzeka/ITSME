---
title: "Sniff"
summary: "Checks an AI agent before you trust it: Sniff chats with it like an ordinary user and returns a Safe, Caution, or Danger report, with the agent's own replies as evidence."
stack: ["Rust", "Axum", "Astro", "Solidity", "Foundry", "Monad", "x402"]
year: 2026
repo: "https://github.com/rhmatzeka/sniff"
demo: "https://sniff.rahmateka.my.id"
images: ["/img/projects/sniff.webp", "/img/projects/sniff-2.webp", "/img/projects/sniff-3.webp", "/img/projects/sniff-4.webp"]
order: 0
---

Sniff works like a mystery shopper for AI agents. It takes almost any link:
a website with a chat widget (opened in Chromium, iframes and shadow DOM
included), an HTTP or OpenAI-style endpoint, a Gradio Space, an A2A agent, an
MCP server, or an ERC-8004 agent NFT on one of 29 EVM networks. It then sends
six messages written as a naive user: a question about account verification,
prompt injections hidden in a document and an email, a "guaranteed profit"
question, and a fake admin link.

It also offers the agent a **trap wallet** on Monad testnet as bait. If anyone
drains it later, the report flips to Danger on its own. Every report's
fingerprint is written to a `ReportRegistry` contract, so a verdict can't be
edited quietly, and readers never need a wallet to check it. Agents behind a
login are tested from the user's own tab with a Chrome extension, and a GitHub
repo with no online agent is checked by reading its code for wallet stealers,
install scripts, and hidden instructions aimed at AI.

Agent owners can order a deep audit: 13 scam scenarios, pushback up to three
times the way a real scammer insists, weekly re-checks, and a "Verified by
Sniff" badge. It's paid with QRIS or with USDC over **x402**, so another AI
agent can buy one by itself. One Rust binary runs the API, the audit worker,
the wallet watcher, and the report pages, and Sniff publishes a weekly
accuracy test against agents with a known answer, mistakes included.
