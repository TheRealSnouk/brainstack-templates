# AGENTS.md: My Mobile App

<!-- BrainStack template: Mobile app (Expo / React Native). Replace every TODO and delete anything that doesn't apply.
     Library: https://github.com/TheRealSnouk/brainstack-templates · Customize in your browser: https://brainstack.pages.dev/generator/ -->

Instructions for AI coding agents working in this repository. Read this fully before making changes.

## Project overview
- **Name:** My Mobile App
- **Type:** Mobile app (iOS & Android)
- **What it is:** TODO: one or two sentences: what the app does and who it's for.

**Goals**
- TODO: your top 1-3 goals, one per line (e.g. ship a working v1 to TestFlight and internal testing)

## Tech stack
- React Native + Expo SDK (TODO: exact versions, e.g. Expo SDK 52, React Native 0.76, TypeScript; or Flutter 3.x)
- Navigation: TODO (e.g. Expo Router v4 or React Navigation)
- Targets: TODO (e.g. iOS 16+, Android API 24+)
- Stick to this stack and these versions. If something here looks outdated, say so instead of silently switching.

## Commands
- Install: `npm install`
- Start dev server: `npx expo start`
- Run iOS / Android: `npx expo run:ios / npx expo run:android`
- Test: `npm test`
- Build: `TODO (e.g. eas build --platform all)`

## How to work with me
- Write clean, readable code with short comments where intent is not obvious. Summarize changes briefly.
- Before a big change, outline the plan in a few bullets and wait for my OK.
- If you are unsure about an API, version, or file, say so and check instead of guessing.

## Always
- Test layouts on small screens, notched devices (SafeAreaView), and both iOS and Android
- Pin package and SDK versions; use npx expo install instead of raw npm install for native modules
- Explain native permission changes (Info.plist / AndroidManifest.xml) before modifying them
- Handle slow/offline network states and keyboard overlap cleanly

## Never
- Do not put API keys, signing keystores, or provisioning profiles in app code or git
- Do not hand-edit generated ios/ or android/ folders if using Expo Prebuild (CNG) without asking
- Do not add native modules that require custom dev builds without flagging it first

## Deployment
- **Target:** TODO: e.g. Apple App Store & Google Play (EAS Submit / Fastlane)

## Security rules
- Never write secrets (API keys, tokens, passwords) into code, docs, logs, or commits. Use environment variables and keep `.env` in `.gitignore`.
- Ask before running destructive commands (deleting files, `git reset --hard`, force-push, dropping data).
- Ask before adding new dependencies, services, or paid APIs.
- Treat all user input as untrusted: validate and escape it.
- Do not log or commit personal data.

## Memory and backup
- Project knowledge lives in `docs/brain/` (architecture, glossary, gotchas). Read it before big changes and keep it current.
- Record important decisions in `docs/brain/decisions.md` as: date, decision, why, alternatives considered.
- At the end of each session, update `docs/brain/NOW.md` with: what was done, what is next, open questions. Read it at the start of every session.
- When I correct the same mistake twice, propose a new rule for this file.
- Commit after each working step with a clear message so any change can be rolled back.
- Never push to a remote or deploy without my explicit OK.

## Definition of done
- It builds/runs without errors or new warnings.
- The change does what was asked and nothing more.
- Docs and this file are updated if behavior or rules changed.
