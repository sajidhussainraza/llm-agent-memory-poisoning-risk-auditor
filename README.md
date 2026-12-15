<p align="center">
  <img src="assets/banner.svg" alt="LLM Agent Memory Poisoning Risk Auditor banner" width="1280">
</p>

<h1 align="center">LLM Agent Memory Poisoning Risk Auditor</h1>

<p align="center"><strong>Audit declared LLM-agent memory stores for poisoning paths: untrusted writes, provenance, expiry, review gates and cross-user isolation. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

What your agent remembers, an attacker can teach it. This tool turns a declared memory store posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: AI security.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 llm_agent_memory_poisoning_risk_auditor.py examples/sample-hardened.json
python3 llm_agent_memory_poisoning_risk_auditor.py examples/sample-exposed.json --format json
python3 llm_agent_memory_poisoning_risk_auditor.py examples/sample-critical.json --format csv --output report.csv
python3 llm_agent_memory_poisoning_risk_auditor.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "memory_stores": [
    {"id": "memory-store-1", "criticality": "critical",
     "untrusted_write_blocked": true, "provenance_recorded": false}
  ]
}
```

Each memory store declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `untrusted_write_blocked` | critical | 22 | Untrusted content can write memory |
| `provenance_recorded` | critical | 16 | Memory provenance not recorded |
| `cross_user_isolation` | high | 16 | No cross-user memory isolation |
| `review_gate_sensitive` | high | 12 | No review gate for sensitive memories |
| `expiry_and_decay` | medium | 10 | Memories never expire |
| `poisoning_detection` | medium | 10 | No poisoning detection |
| `rollback_supported` | medium | 8 | Memory rollback not supported |
| `user_visible_memory` | low | 6 | Users cannot inspect memory |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
