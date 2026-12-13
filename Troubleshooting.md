# Troubleshooting

- Missing filter: check the exact build profile and optional dependencies; unvalidated registrations are intentionally omitted.
- Model unavailable: use the documented model contract and path; do not interpret passthrough as successful inference.
- Stale tracking: check producer/receiver identity, order and freshness.
- VRAM error: inspect free/required memory, reduce competing GPU use, and explicitly retry. CPU diagnostic is not automatic GPU fallback. Local CUDA evidence is model/device-specific, not sustained live performance or packaging clearance.

When reporting a problem, include version, platform, OBS/browser version if relevant, the feature used, and reproducible steps. Redact account identifiers, tokens, private file paths and signed URLs from logs.

[Report an issue](https://github.com/myrqyry/live-latent-lab.sight/issues)

---

Documented against [public source 42bc328](https://github.com/myrqyry/live-latent-lab.sight/tree/42bc3280436017f3c248d2e6701808031db7fef5) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/live-latent-lab.sight/blob/main/README.md).
