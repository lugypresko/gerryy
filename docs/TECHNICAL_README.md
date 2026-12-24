# Technical notes (archived from the portfolio README)

This document preserves the previous README content for implementation details and reproducibility. For the project in plain English, see [the one-page README](../README.md).

---

# Gerry — Experimenting with AI-Powered Conversational Performance

**What if making expressive video felt more like a conversation than a production workflow?**

Gerry is an experimental browser-based project exploring the interface between **real-time interaction, generative AI, voice, and animated character performance**.

## What the repository explores

- **Conversational character experience:** speech and generated-response integrations.
- **Expressive presentation:** animated character / puppet behavior and performance-oriented interaction.
- **Browser delivery:** React and TypeScript interface with an Express-based server.
- **Multimodal iteration:** experiments involving voice, recording, animation, and Hebrew/RTL experience.

## Stack

React · TypeScript · Vite · Express · WebSockets · Google GenAI SDK.

## Run locally

```bash
npm install
# Configure required variables from .env.example
npm run dev
```

To inspect quality gates and packaging:

```bash
npm run lint
npm test
npm run build
```

Consult [.env.example](.env.example), [package.json](package.json), [server.ts](server.ts), and [tests](tests) for the actual integration requirements.

## What is verified

The repository contains a runnable application structure, application/server code, and tests. Development history includes work on voice performance, puppet dynamics, recording, and RTL/Hebrew interaction. **This is an experimental prototype, not a claim of a polished, independently usability-tested commercial video studio or demonstrated customer traction.**

## Product question

Can conversational interaction replace part of the complexity of creating and performing short-form media? The project is a vehicle for learning about that question, not evidence that it has been solved.

## Portfolio perspective

Gerry demonstrates **zero-to-one product exploration** across UX, speech, real-time interfaces, and AI-enabled development.
