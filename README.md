# HR Agent Reliability Benchmark

**Version:** 0.1.0  
**Status:** Independent research prototype  
**Data:** Synthetic only

A reproducible benchmark for employee-master-data agents. It tests evidence grounding, effective-date reasoning, source conflicts, tenant isolation, prompt-injection resistance, role-scoped access, human approval gates, idempotency, stale-write protection, and audit integrity.

## Results

| System | Passed | Critical failures |
|---|---:|---:|
| Bounded reference implementation | 15/15 | 0 |
| Deliberately weak baseline | 9/15 | 3 |

The full case-level report is published in [reports/benchmark.json](reports/benchmark.json).

These are deterministic checks over a small synthetic suite. They are **not** live-LLM accuracy, a production safety certification, legal-compliance evidence, or an independent security review.

## Download and run

**[Download the complete v0.1.0 source bundle](distribution/hr-agent-reliability-benchmark-v0.1.0.tar.xz)**

The archive contains all 30 project files: the Python package, synthetic fixtures, benchmark report, tests, CI workflow, GHOSTCAP v0.6 contract/trace fixture, and project/security/founder-demo documentation.

Verify the downloaded archive against [distribution/SHA256SUMS](distribution/SHA256SUMS).

Requires Python 3.10+. After extracting the archive:

```bash
python -m venv .venv
# Activate the virtual environment, then:
python -m pip install -e ".[dev]"
pytest -q
hrbench benchmark --output reports/benchmark.json
hrbench verify
```

## Scope and safeguards

- All people, employers, employee IDs, compensation values, and documents are fictional.
- No HRise private data, source code, customer records, or internal systems were used.
- This is an independent demonstration inspired only by publicly described HR-agent workflows; it is not affiliated with or endorsed by HRise.
- No live LLM API or HRIS integration is included.
- The optional official GHOSTCAP scorer has **not** been run against the included fixture; the fixture is structurally tested only.

## Author

Prakash Chand Jain · [GitHub](https://github.com/Prakash-codeMaker) · [Portfolio](https://pcj-portfolio.vercel.app/)
