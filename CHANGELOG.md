# Changelog — naispqosd

## [1.0.1] — 2026-12-17

### Changed
- Brand footer switched to the Matokipedo footer v1 used on every Ed site: dark bar, rounded logo, grey "Live infrastructure monitoring by" with **Matokipedo** in bold gold. Lite pages carry the same footer.

## [1.0.0] — 2026-10-20

### Added
- First release of the Namibia ISP Tracker (site code `na`), built from the current
  Malawi site (v1.4.0) so it starts with every fix and feature the other six sites have:
  shared Supabase backend with offline outbox, phone/email contact with E.164 conversion,
  automatic speed test, area pickers, community translations, Lite pages, IODA national
  connectivity signal, independent-tracker header and footer.
- 5 providers (MTC, tn mobile, Telecom Namibia, Paratus Namibia, Africa Online Namibia),
  sourced from MTC's 2025 Integrated Annual Report, CRAN's dominance study and Q2 2026
  bulletin, company results and press reporting. Starlink not listed (licence refused by CRAN).
- 17 towns with sourced suburb/area lists.
- 13 language chips following the Language Policy for Schools in Namibia; Setswana draft
  shared with the Botswana/Zimbabwe sites, all others blank until translated.
- `+264` phone box; mobile-range provider suggestion (81 MTC, 83 Paratus, 85 Telecom Namibia).
