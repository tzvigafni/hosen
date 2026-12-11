# Notes for Claude

- **Always reply to the owner in Hebrew**, including every final summary and
  status update. Code, identifiers and commit messages stay in English.
- This repository is public: never commit secrets (API keys, passwords,
  keystores, service-account files).
- The product's name is **טוֹק־טוֹב** (TalkTov). Always write it with niqqud
  and a maqaf, in every reply, file and summary (never "טוק טוב" or the old
  name "דבר").
- **Tap feedback is required in every project.** Every link or button that
  leads to another page or waits for the server must show it was tapped at
  once: a thin progress bar at the top while the next page loads, and a
  spinner on the tapped control itself (in place of the words on buttons and
  small links, a corner badge on large cards). The owner considers this a
  must-have; in TalkTov it lives in src/components/nav-progress.tsx.
