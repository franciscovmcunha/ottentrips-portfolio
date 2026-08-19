# Pipeline observability, on a lean budget

## The failure mode that matters most: nothing happening

The most dangerous failure in a scheduled pipeline isn't a job that errors loudly — it's
a job that simply never runs, or stops running, with nothing downstream to notice.
Everything else (a wrong value, a slow query) tends to surface itself eventually; a
silently-dead scheduler doesn't, until someone notices the data has gone stale.

## Dead-man's-switch monitoring

Each scheduled job pings a monitoring endpoint on successful completion, on a known
expected schedule; if that ping doesn't arrive within an expected window, an alert
fires. This is a small, deliberately simple pattern, and it directly targets the failure
mode above — it doesn't care *why* a job didn't run, only that it didn't.

## Data-quality signals as alerts, not just dashboard numbers

The same ambiguous/failed/eligible counts from [`data-quality.md`](data-quality.md) are
wired to thresholds: a sudden jump in unmapped columns or ambiguous matches usually
means something upstream changed (a hotel switched PMS versions, a new source format
appeared) — treating that as an alert catches it in one run instead of a slow, unnoticed
decline in data usability.

## Tooling choice

At this project's scale, the free tiers of a small number of well-chosen hosted tools
(error tracking, uptime pings, a scheduled-job monitor, a metrics/log platform) cover
every category above with no infrastructure to run and no cost. Reaching for a
self-hosted observability stack before that free-tier ceiling is actually hit would be
solving a scaling problem that doesn't exist yet.
