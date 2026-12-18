# Indirect Injection Guard

A self-contained browser security lab and architecture specification for indirect prompt-injection defense.

## Live GitHub Pages deployment

1. Push this repository to GitHub on the `main` branch.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **GitHub Actions**.
4. Push to `main` or use **Actions → Deploy static site to GitHub Pages → Run workflow**.
5. Open the URL displayed in the Pages deployment environment.

The included workflow publishes the repository root, so `index.html` is served directly. No build step or local server is required.

## Architecture

The system separates trusted control intent from untrusted email, retrieval, web, and tool data. Typed envelopes and provenance metadata define trust boundaries. Ingress normalization and pattern detection keep external content inert. Policy controls apply capability scoping, tool allowlists, strict schemas, taint tracking, and Human-in-the-Loop approval. Egress controls redact sensitive data, enforce destinations, detect anomalies, create canaries, and contain unsafe sessions.

## Interactive lab

Choose an email, poisoned-document, or tool-argument scenario. Edit the trusted task and untrusted payload. Toggle any defense control, run the simulation, and follow the execution trace. High-risk mutations expose **Approve** and **Block** decisions for the HITL stage. You can check it by navigating to this [link](https://emranabdulqadir4-coder.github.io/indirect-injection-guard/).
