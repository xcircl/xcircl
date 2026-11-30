# Xcircl LLC

**Clean US healthcare organization lists from federal CMS NPPES V2, OIG LEIE, and NUCC v26.1 data — screened for virtual offices, residential maildrops, deactivated NPIs, and corporate subparts.**

- **Website**: [https://xcircl.com](https://xcircl.com)
- **National Baseline (November 8, 2026)**: `1,992,236` active Type-2 organizations (`160,159` explicit subparts; `10,696` trailing 30-day new registrations screened down by `42.5%` to `6,144` net clean independent organizations).
- **Methodological Notice**: A new NPI registration is not the same as a newly opened organization.

## Open-Source Reference Pipeline

- **[cms-nppes-org-screening](https://github.com/xcircl/cms-nppes-org-screening)** — Zero-dependency Python 3.10+ CLI (`dependencies = []`) implementing ISO 7812 `80840` Luhn NPI validation, NUCC v26.1 classification (`883` codes across `14` verticals), OIG LEIE exact-NPI matching, PO Box/residential/placeholder-phone hygiene, subpart separation, CWE-1236 formula neutralization, and SHA-256 audit reports in constant O(1) streaming memory.

## Free Browser Tools & Resources

- **Free NPI Luhn & Prefix Validator**: [xcircl.com/tools/npi-validator](https://xcircl.com/tools/npi-validator/)
- **Interactive NUCC v26.1 Code Lookup (883 codes)**: [xcircl.com/tools/nucc-taxonomy](https://xcircl.com/tools/nucc-taxonomy/)
- **Methodology & National CMS Research**: [xcircl.com/research](https://xcircl.com/research/)
- **Transparent Territory Pricing & Estimator**: [xcircl.com/pricing](https://xcircl.com/pricing/)

Questions or scope inquiries: **info@xcircl.com**
