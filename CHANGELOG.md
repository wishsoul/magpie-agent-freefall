# Changelog

## 0.1.1 — 2026-12-16

- Fix Agents-page detection for app-only installs: `dir` now points at
  `~/Library/Application Support/Freefall` (created by Freefall.app) instead
  of `~/.config/freefall`, which nothing creates before first config write.
- `connect()` also writes the safety `decider` on the same magpie model, so
  no OpenAI key is needed for Freefall's default decider.
- Notice now gives the correct app sequence (auto-brain off, `freefall
  serve`, then open the app) and README documents a CLI wrapper for
  app-only installs. Verified on a real Mac against Freefall 0.2.0.

## 0.1.0 — 2026-12-16

- Initial release: Freefall as a magpie agent. Picking a model on magpie's
  Agents page wires Freefall's planner (`openai-compatible:<provider>/<model>`)
  to magpie's local gateway; the gateway key is injected through the launch
  environment because Freefall's config stores only the key's env var name.
- Verified against magpie `baf6f86` and Freefall `b015caa` (0.2.0).
