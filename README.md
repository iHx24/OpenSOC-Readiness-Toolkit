# OpenSOC Readiness Toolkit | أداة تقييم جاهزية مراكز العمليات الأمنية

**v0.1.0 — Initial release**

A lightweight, bilingual, browser-based checklist for preliminary Security Operations Center (SOC) readiness reviews. Designed for project managers, security teams and learners who need a transparent starting point without installing software.

## Features

- 20 evidence-oriented checks across governance, monitoring and detection, incident response, people and operations, and continuity and improvement.
- Arabic (RTL) and English interfaces; selection is preserved when switching languages.
- Equal-weight scoring and JSON report export.
- No account, dependencies, telemetry, or external runtime services required. Selections are held in memory and cleared when the page is closed or reloaded.

## Getting started

Download `index.html` and open it in a modern browser. Alternatively, a maintainer can enable GitHub Pages for the repository to host the tool. Mark only checks supported by evidence. Export a report before closing the page.

The score is confirmed checks divided by 20, multiplied by 100. It is not a risk-weighted assessment. Unchecked items are unconfirmed, not necessarily failed. The tool does not test systems or verify evidence. Use it as a discussion aid, not a compliance audit, certification or substitute for professional judgment.

## العربية

أداة أولية مفتوحة المصدر لتقييم جاهزية مراكز العمليات الأمنية. تشمل 20 بنداً موزعة على خمسة مجالات، وتتيح التبديل بين العربية والإنجليزية وتصدير النتائج بصيغة JSON. افتح ملف `index.html` في المتصفح وحدد البنود التي تتوفر أدلة على تحققها. لا تدخل أي بيانات سرية. المؤشر مبسط وليس شهادة امتثال.

## Contributing

Feedback is welcome through issues and pull requests. Please describe the problem, expected improvement, and evidence or reference where appropriate. Do not include customer information, internal documents, logs, credentials or other confidential data. For changes, manually check both languages, scoring at 0/20 and 20/20, reset, and JSON export.

## Background references

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [NIST SP 800-61 Rev. 3 — Incident Response Recommendations and Considerations for Cybersecurity Risk Management](https://csrc.nist.gov/pubs/sp/800/61/r3/final)

These references provide general background; the checklist is original and is not an official NIST control mapping or endorsed product.

## Project status

Initial release. Adoption and impact have not yet been measured. Planned improvements: optional evidence notes without sensitive data, configurable scoring, and community-reviewed translations.

## License

MIT. See the LICENSE file when published.
