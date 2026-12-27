<div align="center">

# 🛡️ SafeCampus AI

### Cybersecurity Awareness & Scam-Education Prototype

![TypeScript](https://img.shields.io/badge/TypeScript-161b22?style=for-the-badge&logo=typescript&logoColor=3178C6)
![Express](https://img.shields.io/badge/Express-161b22?style=for-the-badge&logo=express&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-0ea5e9?style=for-the-badge)

[**Security Policy**](./SECURITY.md) · [**MIT License**](./LICENSE)

</div>

---

> **Status:** Early prototype (server + entry shell). For the actively developed, full-stack cybercrime defense and scam-intelligence platform, see [**S.P.E.A.R.**](https://github.com/Tejas0113/S.P.E.A.R.).

## Overview

**SafeCampus AI** is an early prototype for a cybersecurity awareness and education platform aimed at students, families, and senior citizens — combining server-side Gemini scam analysis with structured safety lessons and emergency resources.

## Project Structure

- `server.ts` — Express server shell and API entrypoint
- `index.html` — Frontend HTML shell
- `metadata.json` — App metadata and declared capabilities
- `vite.config.ts` / `tsconfig.json` — Build and TypeScript configuration

## Local Setup

```bash
git clone https://github.com/Tejas0113/SafeCampus.git
cd SafeCampus
cp .env.example .env
npm install
npm run dev
```

## Roadmap

- Expand client UI modules or consolidate educational flows into [`S.P.E.A.R.`](https://github.com/Tejas0113/S.P.E.A.R.)
- Add automated unit tests and rate limiting for analysis endpoints

## License

Licensed under the **MIT License** — see [LICENSE](./LICENSE).
