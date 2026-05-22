# Methodology — Academic Corpus Reconstruction Pipeline

> Extracted from UW-001 delivery. Client-specific text redacted.

## Problem Statement

Reconstruct a bibliographic dataset equivalent to a Web of Science (WoS) export,
using only open-access APIs. Deliverable: Excel workbook with 5 sheets matching
WoS export schema (ResearchOutput, Addresses, Names, Grants, Cited References).

## Data Sources (all free, no API keys)

| Source | Role | Rate Limit |
|--------|------|-----------|
| OpenAlex API | Primary: papers, abstracts, affiliations, citations | ~10 req/s (polite pool) |
| Crossref API | Secondary: missing abstracts, funder data | 45 req/s |
| Semantic Scholar | Tertiary: fallback abstracts | 1 req/s (unauthenticated) |

## Pipeline Steps

### Step 1 — Primary Fetch (OpenAlex)
- Filter by institution ROR ID and date range
- Retrieve: DOI, title, year, abstract (inverted index), authors + affiliations,
  funders, cited works, journal/venue, open-access status
- Abstract reconstruction: invert the `abstract_inverted_index` to plain text

### Step 2 — Abstract Enrichment (Crossref)
- For papers missing abstracts in OpenAlex, query Crossref by DOI
- Parse JATS XML abstract, strip tags
- Typical uplift: +0 to +15% coverage

### Step 3 — Abstract Enrichment (Semantic Scholar)
- For papers still missing abstracts, query S2 by DOI
- Use `abstract` field from S2 response
- Typical uplift: +5 to +20% coverage

### Step 4 — Field Mapping (WoS schema)
- Map OpenAlex fields to WoS column names
- WoS proprietary fields (Accession Number, edition, ResearcherID) marked NOT_AVAILABLE
- JCR Quartile: matched via ISSN against client-provided JCR mapping file (case-specific)

### Step 5 — Output Generation
- Excel workbook: 5 sheets, exact WoS column order
- Transparency report: coverage statistics, honest disclosures, field mapping table

## Coverage Targets

| Metric | Target | Typical Result |
|--------|--------|----------------|
| DOI coverage | ≥ 95% | 100% |
| Abstract coverage | ≥ 85% | 91% |
| Affiliation coverage | ≥ 80% | 100% |
| JCR Quartile | ≥ 90% | 100% (with client ISSN mapping) |

## Runtime Characteristics

- 100 papers: ~62 seconds
- 1,000 papers: ~8-12 minutes
- 13,000 papers (full institution): ~2.5 hours

## Reproducibility

See `reproduce.py` for a self-contained script that runs the full pipeline
on the substitute corpus without any proprietary data.

---
*Ironclad v2.8 · Redacted for public distribution · 2026-05-22*