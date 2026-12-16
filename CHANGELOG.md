# Changelog

All notable changes to homelab-kube are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- The *arr apps (`apps/arr.yaml`, `manifests/arr/`): Radarr, Radarr 4K, Sonarr, Sonarr 4K, Lidarr, Bazarr and
  Bazarr 4K at 0 replicas, as read-only shadows beside the Compose host first, then moved live one at a time
  ([docs/arr.md](docs/arr.md)).

- Sealed Secrets (`apps/sealed-secrets.yaml`, chart 2.22.0): Secrets can be committed encrypted as SealedSecret
  objects that only this cluster's controller decrypts; one sealing key, never renewed, backed up by hand
  ([docs/sealed-secrets.md](docs/sealed-secrets.md)). The cluster's public sealing certificate is
  `sealed-secrets.pem`.

### Removed

- The media trial's Application and manifests (`apps/media-trial.yaml`, `manifests/media-trial/`).

### Changed

- Renovate may open its weekly updates during the whole of Monday instead of only before 06:00
  America/Chicago, a window its runs could miss. New major versions of the charts and images no longer merge
  by themselves: Renovate opens the pull request and the maintainer merges it.
- Renovate merges its pull requests once every required check has passed, after a three-day wait for new
  versions; Longhorn and Argo CD stay manual.
- The *arr claims are also `Prune=false`, so removing their files from git can't prune them.
- The media trial is stopped: its Sonarr and Radarr, their Services, Ingresses and network policy are removed,
  since the *arr shadows in `arr` serve the same paths. Its claims stay.
- The Argus agent's Secret and Headlamp's single sign-on Secret are committed sealed
  (`manifests/argus-agent/argus-agent.sealed.yaml`, `manifests/headlamp-access/headlamp-oidc.sealed.yaml`) instead
  of being created by hand.
- Renovate may open pull requests at any time on Mondays (was before 06:00 UTC): its hosted runs could miss the
  six-hour window and hold updates for another week.
- The manifest checker recognises an Argo CD Application by its exact API group (`argoproj.io`) instead of a
  string prefix of `apiVersion` (CodeQL `py/incomplete-url-substring-sanitization`).

## [0.2.0] - 2026-11-02

### Added

- Nightly Longhorn backups (`apps/longhorn-backups.yaml`): every volume at 10:30 UTC, keeping 14, to a backup
  target set on the cluster by hand ([docs/longhorn-backups.md](docs/longhorn-backups.md)).
- Single sign-on for Argo CD and Headlamp with an OIDC provider; the API server trusts the same provider, so
  Headlamp acts as the signed-in user. Client, domain and users are set on the cluster by hand
  ([docs/sso.md](docs/sso.md)).

## [0.1.0] - 2026-10-30

The first release: a small k3s cluster driven from this repository by Argo CD.

### Added

- `bootstrap/root.yaml`: the root Argo CD Application ("app of apps") that syncs every Application in `apps/` from
  `main`, with automated sync, pruning and self-heal.
- `apps/argocd.yaml`: Argo CD manages its own Helm release (chart argo-cd 10.11.6, release `argocd`), so upgrades
  are pull requests; never pruned automatically; server-side apply.
- Headlamp 0.46.0 (Helm chart), the cluster's web UI, on a LoadBalancer address; its own ServiceAccount has no
  cluster role. The `headlamp-admin` ServiceAccount (cluster-admin) for logging in with short-lived tokens.
- Longhorn 1.13.0 (Helm chart): replicated block storage on the agents as the default StorageClass `longhorn`, two
  replicas, `Retain` reclaim, the UI ClusterIP only; pods stuck on a failed agent are deleted
  (`nodeDownPodDeletionPolicy`) so their volumes move with the replacement pods.
- The Argus agent (`apps/argus-agent.yaml`, `manifests/argus-agent/`): a DaemonSet that sends every node's metrics
  and logs to [Argus](https://github.com/HoneyBearTech/Argus) ([docs/argus-agent.md](docs/argus-agent.md)).
- The media trial (`apps/media-trial.yaml`, `manifests/media-trial/`, [docs/media-trial.md](docs/media-trial.md)):
  Sonarr 4.0.20 and Radarr 6.4.4 beside a Compose stack, on copied configs, each with a 10 GiB Longhorn config
  volume, the media read-only from a hand-applied volume, Traefik routes under `/sonarr-k8s` and `/radarr-k8s`
  (TCP health checks, since copied configs may restrict Allowed Hosts), `RuntimeDefault` seccomp, and a network
  policy that blocks every private network.
- `scripts/check_manifests.py`: the manifest policy (pinned charts, git sources and images; no Secrets; nothing
  privileged without a reason; no private addresses or internal names in any public file, apart from the
  well-known special-use ranges written as CIDRs), with unit tests and a CycloneDX SBOM of the Helm charts.
- `renovate.json`: Renovate proposes Helm chart and image bumps as pull requests, weekly, never auto-merged.
- CI (ruff, yamllint, actionlint, gitleaks, tests with coverage, the policy check, kubeconform), CodeQL, DCO,
  dependency review, OpenSSF Scorecard, Dependabot, and a release workflow that signs checksums keylessly and
  attaches SLSA provenance.
- Project documentation and policies, with the OpenSSF Best Practices and Baseline badges.

### Known issues

- On Ubuntu kernel 7.0.0-42, .NET applications (such as Sonarr and Radarr) abort every few seconds on CPUs without
  AVX2: the kernel logs a general protection fault in `abort()` of the C library. 7.0.0-38 is not affected. Run the
  agents that host .NET apps on an unaffected kernel until a fixed one is released.

[Unreleased]: https://github.com/HoneyBearTech/homelab-kube/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/HoneyBearTech/homelab-kube/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/HoneyBearTech/homelab-kube/releases/tag/v0.1.0
