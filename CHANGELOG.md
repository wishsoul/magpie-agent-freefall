# Changelog

## 0.1.0 — 2026-12-16

- Initial release: Freefall as a magpie agent. Picking a model on magpie's
  Agents page wires Freefall's planner (`openai-compatible:<provider>/<model>`)
  to magpie's local gateway; the gateway key is injected through the launch
  environment because Freefall's config stores only the key's env var name.
- Verified against magpie `baf6f86` and Freefall `b015caa` (0.2.0).
