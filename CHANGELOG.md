# CHANGELOG

All notable changes to CambiumSettle will be documented here.

---

## [2.4.1] - 2026-05-30

- Hotfix for board-foot valuation rounding error that was causing deal totals to drift by a few cents on scaled transactions over 500 MBF — turns out floating point is still floating point (#1337)
- Fixed a race condition in the digital deed signing flow where county export packets were occasionally generated before the buyer countersignature was confirmed
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Landowner portal now pulls live CME lumber futures with a proper retry/backoff instead of the embarrassing silent-fail we had before; added a staleness banner when quotes are older than 15 minutes (#892)
- Cruise data ingestion now accepts the Tatum & Associates XML format in addition to the standard `.fcs` export — this was a long time coming
- Restructured the county assessor export pipeline so parcel data and deed metadata go out in the same batch instead of two separate files that had to be manually reconciled
- Performance improvements

---

## [2.3.2] - 2026-02-03

- Patched an issue where timber deeds with hyphenated parcel IDs were failing validation on the legal attestation step (#441); affected a surprisingly large chunk of transactions in the Southeast
- Audit documentation package now includes a machine-readable valuation summary alongside the PDF — buyers were asking for this constantly and it was honestly a reasonable request
- Minor fixes

---

## [2.2.0] - 2025-09-18

- Overhauled the cruise data normalization layer to handle inconsistencies between consultant-submitted cruises (species codes, log grades, you know the ones) without requiring manual intervention
- Added configurable deal expiry windows so parties can set their own closing deadlines instead of being locked into the default 30-day timber deed window
- First pass at a bulk transaction view for buyers managing multiple simultaneous timber purchases; still a bit rough around the edges but functional