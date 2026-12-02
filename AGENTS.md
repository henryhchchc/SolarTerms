# Solar Terms

## Development

- Use Python 3.14+, the standard library, and `icalendar` for ICS generation.
  Maintain project metadata and uv.lock.
- Keep fixed names and background in `src/solar_terms/knowledge.py`, separate from CLI and calendar generation.
- Prefer iterators.
  Preserve atomic output replacement and cleanup on failure.
- Preserve stable event identifiers, exact occurrence times (UTC+08:00), and the corresponding all-day dates.
- Hard-code bilingual names and background from HKO's [Traditional Chinese](https://www.hko.gov.hk/tc/gts/time/24solarterms.htm) and [English](https://www.hko.gov.hk/en/gts/time/24solarterms.htm) explanations.
- Follow RFC 5545, including text escaping, CRLF, and 75-byte folding without splitting Unicode characters.
- Publish the ICS file and the subscription page.
  Keep generated files out of Git and preserve the previous deployment when generation fails.
- Pin GitHub Actions to exact semantic version tags and grant only necessary permissions.
- Keep README.md user-facing and this file limited to durable development guidance.

## Verification

Do not add automated tests.
Verify affected behavior manually against HKO and inspect generated calendars with an independent parser.
Check stable identifiers, date/time handling, serialization, and preservation of existing output on failure as relevant.

Run the formatters and checks from PATH:

```sh
ruff format src
ruff check src
ty check src
rumdl fmt README.md AGENTS.md
actionlint
```
