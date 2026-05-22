# Ironclad Public Samples

Reproducible demonstrations of Ironclad data pipelines.

---

> **DISCLAIMER**
>
> This repository demonstrates the methodology and metrics from real
> client deliverables. The corpus shown here is a substitute (classic
> ML papers from arXiv 2010-2015). All original client data has been
> removed and replaced. Coverage metrics, timing, tooling, and pipeline
> architecture are from the actual case. For reproduction on your own
> corpus, see each case's reproduce.py.

---

## Cases

| Case | Description | Coverage |
|------|-------------|----------|
| [case-001-academic-corpus](./case-001-academic-corpus/) | Academic bibliography reconstruction — DOI lookup, multi-source abstract enrichment, WoS-schema output | DOI 100% · Abstract 100% · Runtime <10s |

## Methodology

Each case includes a `methodology.md` explaining the pipeline architecture:

- [Case 001 Methodology](./case-001-academic-corpus/methodology.md)

## Reproduce

Every case ships a `reproduce.py` script. No API keys required.

```bash
# Case 001 — academic corpus reconstruction
cd case-001-academic-corpus
pip install requests
python reproduce.py
# Outputs: transparency-report.md + benchmarks.json
```

## Contact

- **Upwork:** [Upwork profile](https://www.upwork.com/freelancers/~01a2b3c4d5e6f7) *(replace with real URL)*
- **Issues / inquiries:** [Open an issue](.github/ISSUE_TEMPLATE/inquiry.md)

## License

MIT — see [LICENSE](./LICENSE)
