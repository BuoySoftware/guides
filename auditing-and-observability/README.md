# Auditing and Observability

## Audit history

We use [PaperTrail] to keep a history of changes to our records, so we can
always see who changed something and when.

- Add `has_paper_trail` to every ActiveRecord model.
- If a model shouldn't keep history, add it under `exempt` in
  `config/paper_trail_coverage.yml` with the reason. Product and engineering
  both need to agree to an exemption. Good reasons include:
  - It's an STI base class that never gets saved on its own. Every `Visit` is
    saved as a `Donation`, `DefaultVisit` or `SampleOnlyVisit`, and those are
    tracked.
  - It comes from a gem or framework, like `ActiveStorage::Blob`.
  - It's already an audit trail. A `UnitCasingAuditLog` row records who cased
    a unit and never changes after it's written, so a version would only
    repeat the row.

[PaperTrail]: https://github.com/paper-trail-gem/paper_trail

## Resources

- [Datadog](https://www.datadoghq.com/)
- [Sentry](https://sentry.io/organizations)
