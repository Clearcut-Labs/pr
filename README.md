# Prism AI Web Workspace

**A React and Vite browser workspace for exploring the Prism research and writing interface.** Run it locally to work on the web UI or open the hosted demo without installing the Windows apps.

[**Open the web demo**](https://prismai-labs.github.io/pr/) · [Run locally](#quick-start) · [Contribute](CONTRIBUTING.md) · [Prism AI for Windows](https://github.com/prismai-labs/Prism-Ai)

## What belongs here

| This repository | Related project |
| --- | --- |
| Browser interface and static deployment built with React, TypeScript and Vite | [Prism AI](https://github.com/prismai-labs/Prism-Ai) owns the Windows release and product handbook. |
| Local web development and build commands | [Prism Docs](https://github.com/prismai-labs/prism-docs) links maintained guides. |

The web workspace is a separate project. Changes here do not update the packaged Windows applications.

Related projects include [Prism Zero](https://github.com/prismai-labs/prism-zero) and [Prism Git Panic](https://github.com/prismai-labs/prism-git-panic).

## Quick Start

```bash
git clone https://github.com/prismai-labs/pr.git
cd pr
npm install
npm run dev
```

Open `http://localhost:3000` in your browser.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server on port `3000` |
| `npm run build` | Build production assets with Vite |
| `npm run lint` | Run TypeScript type checking (`tsc --noEmit`) |
| `npm run clean` | Remove build artifacts (`dist`, `server.js`) |

## Project Status

Active web workspace and demo build under **Prism AI Labs**. For full Windows desktop workflows, Markdown/LaTeX tooling, and local Ollama guides, see [prismai-labs/Prism-Ai](https://github.com/prismai-labs/Prism-Ai).
