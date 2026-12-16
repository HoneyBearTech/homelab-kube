# Pass map

A short record of each piece of work on homelab-kube: what shipped, or what a
review found, and where to look. Newest first. The reasons behind the choices
are in the [decisions log](decisions-log.md).

## 2026-12-16: `renovate-all-monday`

Renovate's schedule is all of Monday instead of before 06:00 America/Chicago,
because its hosted runs come only every few hours and missed the window. New
major versions of the charts and images wait for the maintainer to merge them.

## 2026-11-20: `renovate-automerge`

Renovate merges its pull requests itself once every check passes, majors
included; new versions wait 3 days, security fixes and image rebuilds don't.
Longhorn and Argo CD stay manual (their own pull requests). `platformAutomerge`
is true. (#50)
