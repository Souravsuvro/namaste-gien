# Requirements completion register — namaste-gien

| Field | Value |
|---|---|
| Repository | [Souravsuvro/namaste-gien](https://github.com/Souravsuvro/namaste-gien) |
| Default branch | `main` |
| Visibility | public |
| Primary language | TypeScript |
| Last push seen | 2026-09-17 |
| Audit date | 2026-12-27 |
| Auditor | Requirements pass under the github-ops rules. Tree, README, and open PRs. Not a runtime test. |
| Source of truth | This file for scope. Existing non-boilerplate `AGENTS.md` / `CLAUDE.md` / `PLANNING.md` still win on contributor mechanics. |

## Purpose

Website and phone-frame ordering UI for Namasté Gien, 2 place Foch, 45500 Gien. Phone 07 51 51 71 09.

- **Live:** https://namaste-gien.vercel.app
- **Host:** Vercel. Vite + React + TypeScript.
- **Stack evidence:** Vite, React, TypeScript. Demo auth and demo payments in localStorage.
- **GitHub description:** Namasté Gien — Indian restaurant website & mobile app (order, delivery 45500, reservations, owner dashboard). Vite + React + TypeScript.

## How a human or an agent must use this file

1. Do not start work that has no requirement ID below.
2. If the task is missing, add a requirement with status `NOT_STARTED` in the same PR, before the code.
3. Do not move a requirement to `DONE` without evidence (path, test command, or URL).
4. Status values: `DONE`, `PARTIAL`, `NOT_STARTED`, `FROZEN`, `OUT_OF_SCOPE`, `OPEN`, `UNVERIFIED`.
5. `OPEN` means an existing branch or pull request already tracks it. Do not start a second solution.
6. Do not merge to the default branch unless the owner explicitly says to merge.
7. Bot branches are not product branches: `dependabot/*`, `imgbot`, `gh-pages`. Never commit product work onto them.

## Branches at audit time

Human or long-lived branches (this register is committed here):

- `main` **(default)**

Bot or publish branches (left untouched on purpose):

- None.

## Register

### REQ-NG-001 — One restaurant, one postcode

- **Status:** `DONE`
- **Priority:** P0
- **Statement:** Delivery shall stay limited to postcode 45500, minimum €18, fee €3.50, until the owner changes those numbers in a PR. Address and phone above are the facts of record.
- **Rationale:** README production notes and feature list.
- **Acceptance:**
  - [x] README states postcode, minimum, and fee
  - [x] FR/EN toggle is a documented feature
- **Evidence:** README.md.
- **Stop rule:** Do not add a second city, a pub brand split, or invented opening hours.

### REQ-NG-002 — Demo auth and payments are not production

- **Status:** `PARTIAL`
- **Priority:** P0
- **Statement:** Google sign-in, email sign-in, and card payment in this repo are demos. Production wiring (Wix Members or Better Auth or Clerk, Postgres, Stripe or Wix Payments, server-side owner role checks) is future work and shall not be faked as live.
- **Rationale:** README section 'Production notes (Wix / 2026)' lists the replacements.
- **Acceptance:**
  - [x] README labels auth and payment as demo
  - [x] `FEATURES.md` exists and must be read before feature work
  - [ ] No live Stripe key verified absent beyond README claim
- **Evidence:** README.md Production notes.
- **Stop rule:** Do not mark orders paid for real. Do not ship owner routes protected only by the client.

### REQ-NG-003 — Demo owner account is not a secret

- **Status:** `DONE`
- **Priority:** P1
- **Statement:** The documented owner demo (`owner@namaste-gien.fr`, any password of 4+ characters) shall be removed or locked before any real payment provider is connected.
- **Rationale:** It is safe only while payments are fake.
- **Acceptance:**
  - [x] README publishes the demo credential on purpose
- **Evidence:** README demo accounts table.
- **Stop rule:** Do not reuse that password pattern once Stripe is added.

## Toolchain — what is allowed to touch this repository

These tools are connected to the owner. They are not all in scope here.

| Tool | Rule for this repo |
|---|---|
| GitHub (`github-ops`) | Source of truth. Read this register before editing. Do not merge to the default branch, force-push, delete branches, or close issues without an explicit instruction. |
| Python PEP 8 reviewer | Does not apply. Do not reformat this repo with PEP 8 or Black. |
| Vercel | In use (`vercel.json` or a known production URL). Do not add a second host. |
| Netlify | Not evidenced. Do not add Netlify beside an existing host. |
| Figma | Design reference only if a file URL is already in the repo. Do not redesign the UI from a blank file. |
| HyperFrames by HeyGen | Video only if a requirement ID in this register asks for video. |
| Metricool, Canva, Gamma | Marketing side-tools. Do not import their exports as application source, and do not put client tokens in git. |
| Whop | Not a payment rail unless a requirement names Whop. |
| ClickUp, Excalidraw, Google Drive | Notes, diagrams, and assets. They do not override this register. Do not dump Drive folders into the repo. |
| Wix | Only if this register or `wix.config.json` / `wix-blocks/` says this is a Wix app. |

If a tool is not named by a requirement, leave it alone.

## Verification note

This audit did not install dependencies, run test suites, or click through production. `DONE` means the repository already documents or contains the artifact. `PARTIAL` means the contract is written and the behavior was not re-executed. Re-check before telling a client the feature is finished.
