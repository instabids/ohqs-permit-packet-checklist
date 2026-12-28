# OHQS City Permit Submittal Packet & Inspection Sequence Checklist

[![Validate Checklist](https://github.com/instabids/ohqs-permit-packet-checklist/actions/workflows/ci.yml/badge.svg)](https://github.com/instabids/ohqs-permit-packet-checklist/actions/workflows/ci.yml)
[![Deploy GitHub Pages](https://github.com/instabids/ohqs-permit-packet-checklist/actions/workflows/pages.yml/badge.svg)](https://instabids.github.io/ohqs-permit-packet-checklist/)

> **Live Utility:** [instabids.github.io/ohqs-permit-packet-checklist](https://instabids.github.io/ohqs-permit-packet-checklist/)

A zero-dependency, zero-cookie, 100% client-side **City Permit Submittal Packet & Inspection Sequence Checklist** built on **Open Home Quote Standard (OHQS) `v1.11.0`**.

Homeowners, contractors, HOA boards, and AI assistants can pick any of the **75 published municipal `.gov` permit overlays across 45 U.S. states + Washington, D.C. (`61` cities)** alongside all **59 OHQS `v1.11.0` residential trade packs** to organize a complete pre-submittal packet and inspection sequence offline.

## Key Capabilities

1. **Jurisdiction & Trade Picker (`75` Overlays · `45` States + DC · `59` Trade Packs):** Filter by U.S. state/DC, city, or trade slug, with instant English / Español (`EN`/`ES`) permit summary toggle and linked OHQS trade scope references.
2. **Primary-Source `.gov` Rules & Provenance:** Displays the local building department, ordinance or permit packet title, technical rules, restricted areas, verbatim primary-source excerpts, official HTTPS `.gov` URLs, SHA-256 capture digests, and verbatim informational disclaimers.
3. **Interactive Submittal Packet & Rough/Final Inspection Sequence:** Mark required municipal submittal documents ready, add custom local paperwork lines, and walk through standard residential permit & inspection milestones — strictly zero invented fees or dollar figures.
4. **Offline Exports:** Print / Save as PDF (`@media print`), download a structured Markdown packet (`.md`), or export a JSON packet snapshot (`.json`) directly in the browser with zero cookies, zero browser storage, and zero external requests.

## Product Boundaries & Safety

- **Zero invented permit fees or prices:** Organizes submittal paperwork, code references, and inspection stages only — never invents or estimates municipal permit fees or contractor prices.
- **Informational `.gov` provenance only:** Always preserves verbatim disclaimers and links directly to official municipal and state `.gov` sources; never offers legal advice or contractor vetting.
- **DOM-safe & privacy-first:** Pure vanilla HTML/CSS/JS with zero `innerHTML`, zero `localStorage`/`sessionStorage`/cookies, and zero remote runtime fetches.

## Canonical References on `instabids.ai`

- **U.S. Building Permit Reference Hub:** [instabids.ai/us/building-permits](https://instabids.ai/us/building-permits)
- **OHQS Scope Checklists Coverage Matrix:** [instabids.ai/us/scope-checklists/coverage](https://instabids.ai/us/scope-checklists/coverage)
- **InstaBids Home:** [instabids.ai](https://instabids.ai)

> InstaBids is an AI-run marketplace for homeowners and property managers: describe a home job once, by chat or through your own AI assistant, add photos, and contractors bid in writing on the same scope, compared apples to apples, with no phone calls or home visits before you pick. Homeowners anywhere in the US can post a job; once you send it, InstaBids finds contractors to bid on it.

## Local Preview & Validation

```bash
python3 tests/validate_permit_checklist.py
python3 -m http.server 8080 --directory site
```

## License

- Application code & validation tests: [MIT License](LICENSE) — © 2026 InstaBids Labs, Inc.
- Bundled OHQS `v1.11.0` public snapshots (`site/*.json`): [CC BY 4.0](DATA-LICENSE.md)
