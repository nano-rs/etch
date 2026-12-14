# `nano/etch` (`ocsf-forge`)

**Autonomous OCSF 1.10.0 (and 1.9.0 / 2.0+ via `--schema`) to VRL 0.38 Parser Compiler** — the parser synthesis and drift auto-healing engine powering [nano](https://github.com/nano-rs/nano) and [nano/spool](https://github.com/nano-rs/spool).

`nano/etch` ships an embedded official OCSF contract oracle, conditional key mutual-information sub-splitting, pure-Rust Drain template mining, adversarial SIEM semantic linting, and a 5-gate Counterexample-Guided Inductive Synthesis (CEGIS) verification loop.

## Architecture

1. **Stage 1 — Deterministic Profiler (`src/profiler.rs`):**
   - Recursively unwraps outer transport envelopes (AWS EventBridge, Azure Event Hub, Splunk HEC, RFC 3164/5424 Syslog prefix, `{"message": "..."}`).
   - Probes native VRL 0.38 parsers (`parse_apache_log`, `parse_nginx_log`, `parse_syslog`, `parse_cef`, `parse_leef`, `parse_key_value`, `parse_csv`) before falling back to pure-Rust Drain template mining for unstructured text.
   - Discovers multiplexed event discriminators (`event_id`, `eventType`, etc.) via Conditional Key Mutual Information to automatically split multi-class streams (e.g., Windows Sysmon) into routed branches.
2. **Stage 2 — Embedded OCSF Contract Oracle & SIEM Semantic Linter (`src/contract.rs`, `src/linter.rs`):**
   - Embeds official compiled OCSF `1.10.0` (88 classes, 201 objects, 16 profiles) and `1.9.0` contracts gzipped (~35 KB) with zero sidecar or network dependencies, plus runtime `--schema <path>` support for custom/future OCSF versions.
   - Runs 6 adversarial SIEM semantic lints (`SEM001..SEM006`) catching issues schema validation alone misses (external FQDNs on `device.hostname`, auth principal swaps, process lineage direction, static `activity_id` across varying verbs, garbage fallback to Base Event `0`, and silent case-mismatch nulls).
3. **Stage 3 — Typed `OcsfParserIr` → Injection-Safe VRL 0.38 Compiler (`src/ir.rs`, `src/vrl_compiler.rs`):**
   - Lowers a strict JSON-Schema-constrained declarative IR deterministically into compiling VRL 0.38 (`vrl_quote_str`-escaped, auto `metadata.profiles`, auto `type_uid`, `class_uid = 0` parse-error fallback, lossless `unmapped` + `raw_data`).
4. **Stage 4 — 5-Gate CEGIS Loop & Golden-Sample Drift Auto-Repair (`src/verifier.rs`, `src/cegis.rs`, `src/backend.rs`):**
   - Pluggable compile-time backends: `$0` offline deterministic synthesizer, local **Ollama / `llama.cpp` / vLLM**, **OpenAI**, **Anthropic**, and **Gemini** — zero runtime LLM calls on the ingest hot path.
   - `repair` verifies 100% pass on every historical golden sample before allowing promotion.

## Build & CLI Quickstart

```bash
cargo build --release
cargo test --lib

# Profile raw logs (format, discriminator MI, candidate OCSF classes)
./target/release/ocsf-forge profile samples.ndjson --json

# Synthesize + 5-gate verify an OCSF 1.10.0 VRL 0.38 parser (offline or Ollama/BYOK)
./target/release/ocsf-forge synth samples.ndjson -o parser.yaml --provider offline
./target/release/ocsf-forge synth samples.ndjson -o parser.yaml --provider ollama --model qwen2.5-coder:14b

# Validate an existing parser.yaml against OCSF 1.10.0 (or --schema custom.json.gz)
./target/release/ocsf-forge validate parser.yaml --json

# Auto-repair on vendor schema drift with hard 100% golden-sample regression gating
./target/release/ocsf-forge repair parser.yaml drifted_samples.ndjson -o parser_v2.yaml

# Print a compact OCSF class grounding card
./target/release/ocsf-forge card 4002
```

## Related Repositories

- [`nano-rs/nano`](https://github.com/nano-rs/nano) — Full open-core nano SIEM platform
- [`nano-rs/spool`](https://github.com/nano-rs/spool) — Native OCSF 1.10.0 columnar ingest, storage, and Two-Gear Native-nPL engine
- [`nano-rs/parsers`](https://github.com/nano-rs/parsers) — Official community OCSF parser catalog

## Mirror Notice

This repository is automatically mirrored from the `ocsf-forge/` crate inside `nano` on each release.

## License

Licensed under `AGPL-3.0-or-later`. See [`LICENSE`](LICENSE) for details.
