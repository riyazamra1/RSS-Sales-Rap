# RSS SALES MANAGER

Sales Representative Order Management & Inventory App for **RSS RAZEEN SECURE SOLUTION** — CCTV, networking, electronics, computer hardware and accessories.

[![CI](https://github.com/riyazamra1/RSS-Sales-Rap/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/riyazamra1/RSS-Sales-Rap/actions/workflows/ci.yml?query=branch%3Amain)
[![Checks](https://img.shields.io/github/checks-status/riyazamra1/RSS-Sales-Rap/main)](https://github.com/riyazamra1/RSS-Sales-Rap/actions/runs?branch=main)

## Product documentation

- [Product requirements](REQUIREMENTS.md) — roles, authentication, order workflow, inventory, Google Sheets, security and acceptance criteria.
- [Implementation roadmap](TODO.md) — prioritized remaining work and verification checklist.
- [Deployment and current functionality boundaries](DEPLOYMENT.md).

## Continuous integration

Every push and pull request runs `.github/workflows/ci.yml`:

1. `bun install --frozen-lockfile`
2. `bun run typecheck`
3. `bun run build`

A passing build confirms compilation only. It does not prove that authentication, email delivery, order processing, inventory updates, Google Sheets synchronization or the production website work end to end. See the roadmap for verification status.

## Development

Copy the configuration template first, then fill in your own backend keys. `.env` is ignored by Git and must never be committed:

```sh
cp .env.example .env
bun install
bun run dev
```

Run CI checks locally:

```sh
bun run typecheck
bun run build
```

## Lovable

Keep the Lovable project connected to this repository. GitHub is the source of truth for reviewed changes; preserve repository history and do not commit credentials, generated output or dependencies.

## Built with

- TanStack Start
- TypeScript
- React
- Tailwind CSS
