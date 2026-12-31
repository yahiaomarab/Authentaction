# Authentication — Angular Workspace

![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

An Angular workspace exploring authentication flows, with user and admin apps and SSR support.

## Features

- Multi-project Angular workspace under `projects/`
- Server-side rendering setup (`serve:ssr:user`, `serve:ssr:admin`)
- Express server for SSR

## Tech Stack

- Angular 17 · TypeScript · RxJS
- Angular SSR · Express

## Getting Started

```bash
npm install
npm start        # ng serve → http://localhost:4200
npm run build
```

## Status

Learning project (2024).

> **Verification note (2026-12-31):** Verified: `npm install` and `ng build user` succeed and the built app renders — but both `user` and `admin` apps are still the default Angular starter scaffold ("Hello, user"/"Hello, admin"); no authentication UI/logic is implemented yet. The value here is the multi-project + SSR workspace setup.

---

**Author:** [Yahia Omar](https://github.com/yahiaomarab) — Flutter & Applied AI Engineer · [LinkedIn](https://www.linkedin.com/in/yahia-omar-019b70238/)
