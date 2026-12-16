# Changelog

The project follows semantic versioning. This file records source changes; it is not evidence of deployment or tenant acceptance.

## 0.1.2 — Unreleased

- Treat a filename, fragment or topic as enough to start searching. Never ask the user to provide the location, link or file.
- Try the supplied name first, then name variants and English or Hebrew equivalents. Prioritize verified filenames, label alternatives and surface available links and folders.
- Add compiled instruction checks and bilingual pilot cases. Actual retrieval and response quality still require tenant testing.

## 0.1.0 — Unreleased

- Add Org Document Search with native, unscoped OneDrive and SharePoint retrieval.
- Add English/Hebrew discovery, grounded result presentation, constraint-aware selection, no-result handling, and untrusted-source instructions.
- Add TypeSpec sources, Microsoft 365 application manifests, icons, local validation, and application packaging.
- Add tenant-independent CI, configuration safeguards, evaluation tooling, and deployment/security documentation.
- Enforce pinned installation identity in every tenant staging/packaging path and reject missing or malformed identity records.
- Require explicit package verification profiles, trusted checksum sidecars, and tenant identity/publisher checks; support comparison with an independently approved app ID.
- Align pilot acceptance with concise relevant results, retain standard precision@k diagnostics, and reject run-supplied gate thresholds.
- Detect Entra-shaped secret assignments and scan committed env examples, isolate test compilation/staging, reject trailing-dot publisher hosts, refresh environment file permissions, and avoid duplicate feature-branch push/PR CI runs.
- Adopt Apache License 2.0 following the project owner's approval.

Authenticated retrieval, multilingual quality, permission isolation, performance, administrative approval, and production deployment remain unverified until separately recorded.
