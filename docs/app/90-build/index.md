---
title: How it's built
summary: Stack, data and releases. Staff only.
audience: staff
---

| Part | Built with |
| --- | --- |
| App | Expo 57, React Native 0.86, React 19, TypeScript |
| State | Zustand: `useDataStore`, `useSettingsStore` (persisted to AsyncStorage, schema v2), `uiStore`, `alertStore` |
| Native extras | expo-haptics, expo-notifications (local reminders), react-native-svg, file system + sharing (backup) |

- **Local-first:** no backend, no auth. Don't add any.
- Dates are local ISO days (`YYYY-MM-DD`, `utils/Dates.ts`).
- `rollover()` runs on launch and foreground: archives the old day to `history`, promotes tomorrow,
  fills `carryOver`.
- v1 data is migrated once by `utils/Migration.ts`.
- **Releases:** `/deploy expo` (OTA) or `/deploy apple` (TestFlight). Bump `expo.version` for native
  changes. Never docker.

Full rules: the repo's `CLAUDE.md`. Makeover history: `docs/makeover-plan.md`.
