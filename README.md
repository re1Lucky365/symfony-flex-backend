Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (jump-ahead state projection,
        immutable SHA-256 hash chains, invariant policy gates, and tiered
        SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

F. adpBetty One-Way-In / No-Way-Out Monitoring Pipeline Architecture:
   • Jump-Ahead State Projection: Logarithmic/Markov matrix exponentiation
     by squaring (O(log k) transitions across arbitrarily large horizons
     such as 999 billion steps) executed strictly offline without linear
     step-by-step compute exhaustion.
   • Forward-Secure Hash Chaining: Every ingested batch (`adpbetty_seal.py`
     / `unified_diag_pipeline.py`) is chained with SHA-256 manifests and
     Merkle roots for tamper-evident offline verification.
   • Deterministic Boundary Invariants (`secpolicy-validate`): Strict Draft
     2020-12 JSON Schema enforcement, quarantine bundle policy gates, and
     local secret/SAST checks (Gitleaks, Betterleaks, Semgrep) prior to
     read-only archival (`chmod a-w`).
   • Multi-Horizon Rollup Storage: Immutable quarantine payloads paired with
     tiered SQLite rollups (1m → 1h → 1d → 1y) and ZFS/Restic snapshots.

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (45,000-step deterministic
        horizon simulation, O(log k) jump-ahead state projection across
        up to 999 billion steps, immutable SHA-256 hash chains, invariant
        policy gates, and tiered SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

------------------------------------------------------------------------
3. IDENTITY, LEGAL OWNERSHIP RIGHTS & LICENSING
------------------------------------------------------------------------
A. Identity & Principal Authority:
   • Legal Owner / Principal Authority: Robert Edward Evans
   • Associated Handles: @re1Lucky365, @adpsnake7-beep, @adpbetty
   • Identity Corroboration: Available via primary email verification
     (evansrobert517@gmail.com), prior associated Indiana addresses listed
     above, and cryptographic challenge signing upon request.

B. Intellectual Property & Legal Ownership Rights:
   • All original source code, scripts, policies, documentation, schemas,
     and digital assets within the listed repositories are authored by
     and belong exclusively to Robert Edward Evans (except third-party
     upstream code explicitly attributed in forks such as
     re1Lucky365/ldaputils).
   • All rights regarding copyright, trademark, distribution, and
     attribution are reserved by the owner. Unauthorized cloning,
     impersonation, credential hijacking, or transfer of these accounts
     and repositories is strictly prohibited.
   • Supporting governance and enforcement artifacts include
     `DO-NOT-SELL.md`, `COPYRIGHT-ENFORCEMENT.md`, and
     `rights_enforcement_ledger.py` (SHA-256 hashed SQLite/JSONL logging).

C. Licensing Standard:
   • Dual-licensed under the MIT License and the Apache License, Version
     2.0 (where applicable).

------------------------------------------------------------------------
4. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline
     (`git bundle verify`), sealed with SHA-256 checksum manifests and
     `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and
     `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

F. adpBetty One-Way-In / No-Way-Out Monitoring Pipeline Architecture:
   • 45,000-Step Deterministic Horizon & Jump-Ahead State Projection:
     - Direct linear simulation for 45,000-step deterministic transition
       checks where intermediate states or rule-drift auditing matter.
     - Logarithmic/Markov matrix exponentiation by squaring (O(log k)
       transitions across arbitrarily large horizons, including 999
       billion steps) executed strictly offline without linear compute
       exhaustion.
   • Forward-Secure Hash Chaining: Every ingested batch (`adpbetty_seal.py`
     / `unified_diag_pipeline.py`) is chained with SHA-256 manifests and
     Merkle roots for tamper-evident offline verification.
   • Deterministic Boundary Invariants (`secpolicy-validate`): Strict Draft
     2020-12 JSON Schema enforcement, quarantine bundle policy gates, and
     local secret/SAST checks (Gitleaks, Betterleaks, Semgrep) prior to
     read-only archival (`chmod a-w`).
   • Multi-Horizon Rollup Storage: Immutable quarantine payloads paired with
     tiered SQLite rollups (1m → 1h → 1d → 1y) and ZFS/Restic snapshots.

------------------------------------------------------------------------
5. ANTI-THEFT PREVENTIONS, KEYS, BADGES 
# What is this?

<a id="what-is-this"></a>

[![MIT licensed](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![CI](https://github.com/tarlepp/symfony-flex-backend/workflows/CI/badge.svg)](https://github.com/tarlepp/symfony-flex-backend/actions?query=workflow%3ACI)
[![Coverage Status](https://coveralls.io/repos/github/tarlepp/symfony-flex-backend/badge.svg?branch=master)](https://coveralls.io/github/tarlepp/symfony-flex-backend?branch=master)
[![Psalm coverage](https://shepherd.dev/github/tarlepp/symfony-flex-backend/coverage.svg)](https://shepherd.dev/github/tarlepp/symfony-flex-backend)
[![Maintainability](https://api.codeclimate.com/v1/badges/69d6dc6b9fb4791e6b92/maintainability)](https://codeclimate.com/github/tarlepp/symfony-flex-backend/maintainability)
[![Sonarcloud Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=github.com.tarlepp.symfony-flex-backend&metric=alert_status)](https://sonarcloud.io/dashboard?id=github.com.tarlepp.symfony-flex-backend)
[![Sonarcloud Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=github.com.tarlepp.symfony-flex-backend&metric=security_rating)](https://sonarcloud.io/dashboard?id=github.com.tarlepp.symfony-flex-backend)
[![Sonarcloud Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=github.com.tarlepp.symfony-flex-backend&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=github.com.tarlepp.symfony-flex-backend)
[![Sonarcloud Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=github.com.tarlepp.symfony-flex-backend&metric=reliability_rating)](https://sonarcloud.io/dashboard?id=github.com.tarlepp.symfony-flex-backend)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/tarlepp/symfony-flex-backend/badge)](https://securityscorecards.dev/viewer/?platform=github.com&org=tarlepp&repo=symfony-flex-backend)

JSON REST API which is built on top of [Symfony](https://symfony.com/) framework.

This application is meant to be used as an `API` that frontend applications or
different backend applications can use as needed. One example frontend is
[this Angular template](https://github.com/tarlepp/angular-ngrx-frontend), though
you can use any frontend solution.

## Table of Contents [ᐞ](#table-of-contents)

<a id="table-of-contents"></a>

* [What is this](#what-is-this)
  * [Table of Contents](#table-of-contents)
    * [Quick Start](#quick-start)
    * [Requirements](#requirements)
      * [Recommendations](#recommendations)
    * [Installation](#installation)
      * [1. Clone repository](#1-clone-repository)
      * [2. Start containers](#2-start-containers)
    * [Running the application](#running-the-application)
      * [Using application](#using-application)
      * [Getting shell to container](#getting-shell-to-container)
      * [Building containers](#building-containers)
      * [Health check](#health-check)
    * [Dev Containers](#dev-containers)
    * [AI-assisted development](#ai-assisted-development)
    * [Continuous integration](#continuous-integration)
    * [Frontend?](#frontend)
    * [Resources](#resources)
    * [External links / resources](#external-links-resources)
    * [Authors](#authors)
    * [License](#license)

## Quick Start [ᐞ](#table-of-contents)

<a id="quick-start"></a>

```bash
git clone https://github.com/tarlepp/symfony-flex-backend.git
cd symfony-flex-backend
make start
```

Then open `https://localhost:8000` in your browser. For more details, see
[Installation](#installation).

## Requirements [ᐞ](#table-of-contents)

<a id="requirements"></a>

* [Docker Engine](https://docs.docker.com/engine/install/)
* [Docker Compose v2](https://docs.docker.com/compose/install/) (included with Docker
  Desktop)

Standalone installation is not currently maintained; see the
[standalone installation status](doc/INSTALLATION_WITHOUT_DOCKER.md) before attempting
to run without Docker.

Docker images are multi-platform, so the same setup works natively on x86-64
(`linux/amd64`) and ARM (`linux/arm64`, e.g. Apple Silicon) hosts. See
[Docker multi-platform images](doc/DOCKER_MULTI_PLATFORM.md) for details.

### Recommendations [ᐞ](#table-of-contents)

<a id="recommendations"></a>

* `*nix platform` - most likely you're going to host your application on *nix
  platform - so I would recommend to do development also on that platform.
* `WSL2 on Windows` - if you develop on Windows, use WSL2 to get a Linux-like
  development environment for Docker and tooling.
* `Dev Container capable IDE` - recommended for the quickest setup (e.g. VS Code
  or JetBrains IDEs with Dev Container support).
* `Makefile` support - recommended if you run containers with Make commands; if
  you do not have `make`, check `Makefile` to see equivalent Docker commands.

## Installation [ᐞ](#table-of-contents)

<a id="installation"></a>

This installation guide expects that you're using Docker Engine.

### 1. Clone repository [ᐞ](#table-of-contents)

<a id="1-clone-repository"></a>

Use your favorite IDE and check out the repository from GitHub, or use the
following command:

```bash
git clone https://github.com/tarlepp/symfony-flex-backend.git
```

### 2. Start containers [ᐞ](#table-of-contents)

<a id="2-start-containers"></a>

You can run this project either with Dev Containers (for example in VS Code or
JetBrains IDEs) or with Make commands.

For Dev Containers, open this repository in your IDE and use its Dev Container
workflow to reopen/start the project in a container (see [Dev Containers](#dev-containers)
section for details).

If you want to use Make commands instead, run the following command, which will
start all the containers:

```bash
make start
```

If you want to start containers in the background, use the following command:

```bash
make daemon
```

To run the production PHP image locally instead, stop development first and
start local production mode:

```bash
make stop
make daemon-prod
```

Use `make start-prod` for foreground logs. Local production serves HTTP at
<http://localhost:8001> and reuses the development database, including running
migrations. It requires Docker Compose 2.24.4 or newer. See
[Running production locally](doc/DOCKER_MULTI_PLATFORM.md#running-production-locally)
for configuration, limitations and switching back to development.

These commands will create following containers to run this backend application:

* [php](https://www.php.net/) (this is for actual application)
* [nginx](https://www.nginx.com/) (this will serve application)
* [mariadb](https://mariadb.org/) (stores application data; see the pinned version
  in [its Dockerfile](docker/mariadb/Dockerfile))
* [dozzle](https://dozzle.dev/) (to see your docker container logs)
* [adminer](https://www.adminer.org/) (to manage your database via browser)

For next steps (application URLs, shell access, and rebuilding containers), see
[Running the application](#running-the-application).

## Running the application [ᐞ](#table-of-contents)

<a id="running-the-application"></a>

These instructions are shared for both Make-based and Dev Container-based
workflows.

### Using application [ᐞ](#table-of-contents)

<a id="using-application"></a>

When containers are running (either via Make commands or Dev Containers),
following ports are exposed on `localhost` on your host machine:

* symfony-backend-nginx - [https://localhost:8000](https://localhost:8000) (nginx)
  * PHP-FPM status page - [https://localhost:8000/status](https://localhost:8000/status)
  * SSL with self-signed certificates
* symfony-backend-nginx - [http://localhost:8080](http://localhost:8080) (nginx)
  * PHP-FPM status page - [http://localhost:8080/status](http://localhost:8080/status)
  * Normal HTTP
* symfony-backend-php-fpm - this is not exposed to host machine (php-fpm)
* symfony-backend-mariadb - `localhost:33060` (mariadb)
* symfony-backend-dozzle - [http://localhost:8100](http://localhost:8100) (dozzle)
* symfony-backend-adminer - [http://localhost:8200](http://localhost:8200) (adminer)

And this application is usable in your browser at `https://localhost:8000`. When
you open that site for the first time, you will see a "Your connection is not
private" warning - see [this](./docker/nginx/ssl/README.md) to resolve that.

Another choice is to use `http://localhost:8080`, which does not use SSL.

MariaDB credentials:

```bash
user: root
password: password
```

**Note:** These credentials are for local development only and should never be
used in production.

### Getting shell to container [ᐞ](#table-of-contents)

<a id="getting-shell-to-container"></a>

After you've started containers (`make start` / `make daemon` or via Dev
Containers), you can list all running containers with `docker ps`.

To get shell (bash or fish) access inside one of those containers, run the
following command:

```bash
make bash
```

or

```bash
make fish
```

If you are using Dev Containers, you can also use the IDE terminal that is
already attached to the `php` container.

### Building containers [ᐞ](#table-of-contents)

<a id="building-containers"></a>

From time to time you probably need to build containers again. This is something
that you should do every time if you have some problems getting containers up
and running.

If you use Make commands, rebuild/start containers with:

```bash
make daemon-build
```

If you want to see container logs directly, use the following command:

```bash
make start-build
```

If you use Dev Containers, use your IDE's Dev Container rebuild action (for
example, "Rebuild Container" / "Rebuild and Reopen in Container").

If you prefer CLI, you can rebuild with:

```bash
docker compose -f compose.yaml -f .devcontainer/docker-compose.devcontainer.yml build
docker compose -f compose.yaml -f .devcontainer/docker-compose.devcontainer.yml up -d php mariadb nginx dozzle adminer
```

Containers are built for your host platform automatically. For building images
for another platform (for example `linux/arm64` on an x86-64 host) or updating
pinned base image digests, see [Docker multi-platform images](doc/DOCKER_MULTI_PLATFORM.md).

### Health check [ᐞ](#table-of-contents)

<a id="health-check"></a>

To verify your setup is working correctly, you can check:

```bash
# Check container status
docker compose ps

# Test HTTP endpoint
curl -I http://localhost:8080

# Test HTTPS endpoint (ignore SSL warning)
curl -k -I https://localhost:8000
```

Alternatively, you can use **Dozzle** (container log viewer) to monitor all
services:

* Open [http://localhost:8100](http://localhost:8100) in your browser
* View real-time logs for all running containers
* Check container status and resource usage

## Dev Containers [ᐞ](#table-of-contents)

<a id="dev-containers"></a>

This project also includes a Dev Container setup in `.devcontainer/` that can be
used from VS Code and JetBrains IDEs with Dev Container support.

When you reopen the repository in a container, it starts the full Docker Compose
stack:

* `php`
* `nginx`
* `mariadb`
* `dozzle`
* `adminer`

For application URLs, shell access, and rebuild commands, see
[Running the application](#running-the-application).

For detailed usage, UID/GID notes, and port mappings, see
[`.devcontainer/README.md`](.devcontainer/README.md).

## AI-assisted development [ᐞ](#table-of-contents)

<a id="ai-assisted-development"></a>

New to the project agents and skills? Start with the [visual introduction](doc/AI_AGENTS_AND_SKILLS.md)
for roles, approval steps, repair, conflict and CVE flows, and practical skill
selection.

If you use AI assistance in this repository, use this canonical inventory and
reading order for its guidance:

* [`doc/AI_AGENTS_AND_SKILLS.md`](doc/AI_AGENTS_AND_SKILLS.md) for a contributor-friendly
  overview with interaction diagrams
* [`AGENTS.md`](AGENTS.md) for repository-wide instructions for AI coding agents
* [`.github/copilot-instructions.md`](.github/copilot-instructions.md) as the Copilot
  entry point to actionable repository instructions
* [`CLAUDE.md`](CLAUDE.md) for architecture and workflow context
* [`doc/AI_RULES.md`](doc/AI_RULES.md) for AI guidance maintenance
* [`.github/skills/README.md`](.github/skills/README.md) for task workflows
* [`doc/FEATURE_AGENTS.md`](doc/FEATURE_AGENTS.md) for the feature lead, architect,
  implementer, verifier, bounded workers, and client requirements
* [`doc/AI_AGENT_CLIENT_SETUP.md`](doc/AI_AGENT_CLIENT_SETUP.md) for IDE setup and
  client tool-access diagnostics
* [`.github/pull_request_template.md`](.github/pull_request_template.md) for the
  human review checklist when preparing pull requests

This is a reading order, not a precedence rule: platform instructions apply
first, and the implementation, tests, configuration, and CI remain the source of
truth for current behavior. See the [documentation ownership map](doc/AI_RULES.md#documentation-ownership)
for where each kind of guidance is maintained.

As a simple rule of thumb, update the AI guidance when the same review comment,
architectural correction, or project convention appears repeatedly and should
become a repository default.

For local pre-PR validation, run this from the repository root on the Docker
host with the development services running:

```bash
make pre-pr-checks
```

This selects checks from the committed `BASE_SHA...HEAD_SHA` range, defaulting
to `HEAD^` and `HEAD`; uncommitted changes are excluded. Empty or uncertain
comparisons run all local checks. Use `make pre-pr-checks-all` to always run
every locally reproducible check.

Run the all-checks target from the same host terminal:

```bash
make pre-pr-checks-all
```

Either target can overwrite generated test/report files. The all-checks target
always builds both image targets; selected mode builds them when the Docker
category is selected. Image builds overwrite the local
`symfony-flex-backend:pre-pr-development` and
`symfony-flex-backend:pre-pr-production` tags and require Docker Buildx and
registry access.

GitHub-hosted checks, including Dependency Review, the Symfony Security Checker
action, Gitleaks, Trivy scans/SARIF uploads, and optional external reporting,
remain part of hosted CI. Scheduled and informational jobs are excluded. For
task-scoped validation, follow [AGENTS.md](AGENTS.md#testing-and-validation) and
the [testing guide](doc/TESTING.md).

## Continuous integration [ᐞ](#table-of-contents)

<a id="continuous-integration"></a>

GitHub Actions runs linting, static analysis, PHPUnit and Docker builds, with
reduced checks for Markdown-only PRs. PR edits trigger fresh validation,
including edits to the title, body or base branch. `Validate CI result` and
`dependency-review` are the required checks. See the
[workflow guide and execution graphs](doc/GITHUB_WORKFLOWS.md),
[required checks and branch protection](doc/REQUIRED_CHECKS.md), and the
[contributor CI guide](doc/DEVELOPMENT.md#continuous-integration).

The Coveralls, CodeClimate and SonarCloud badges come from external services.
GitHub Actions uploads reports only to Coveralls and SonarCloud on all PRs and
successful pushes to `master`, after both tests and `ci-summary` succeed. Each
upload requires its optional token; upload errors fail the reporting job.
Eligible external reporting must succeed for `Validate CI result` to pass; it
does not need a separate required-check entry. Fork PRs run the job without
repository secrets and skip uploads. Markdown-only PRs skip reporting because
tests and artifacts are skipped. The CI and OpenSSF Scorecard badges reflect
GitHub-hosted checks.

## Frontend? [ᐞ](#table-of-contents)

<a id="frontend"></a>

This backend API can be consumed by any frontend technology or framework. You
can use React, Vue, Angular, Svelte, or any other frontend solution that can
make HTTP requests.

As a reference example, I've created an
[Angular NgRx powered frontend template project](https://github.com/tarlepp/angular-ngrx-frontend)
that works with this backend. It demonstrates how to integrate with this API,
but you're free to use any technology stack that fits your project needs.

With this backend, it should be quite easy to start building _your_ own
application with the frontend technology of your choice.

## Resources [ᐞ](#table-of-contents)

<a id="resources"></a>

* [Resource index](doc/README.md)
* [AI-assisted change policy](doc/AI_RULES.md)
* [Application commands](doc/COMMANDS.md)
* [GitHub workflows and execution graphs](doc/GITHUB_WORKFLOWS.md)
* [Required checks and branch protection](doc/REQUIRED_CHECKS.md)
* [Security policy](doc/SECURITY.md)
* [GitHub Actions update guide](doc/ACTIONS_UPDATE.md)
* [Concepts and features](doc/CONCEPTS_AND_FEATURES.md)
* [Custom configuration](doc/CUSTOM_CONFIGURATION.md)
* [Development guide](doc/DEVELOPMENT.md)
* [Docker multi-platform images](doc/DOCKER_MULTI_PLATFORM.md)
* [Event listeners and subscribers](doc/EVENT_HANDLING.md)
* [Installation without docker](doc/INSTALLATION_WITHOUT_DOCKER.md)
* [PhpStorm configuration](doc/PHPSTORM.md)
* [Speed problems with Docker Engine?](doc/SPEED_UP_DOCKER_COMPOSE.md)
* [Testing guide](doc/TESTING.md)
* [Usage checklist](doc/USAGE_CHECKLIST.md)
* [Using Xdebug](doc/XDEBUG.md)
* [Scripts](scripts/README.md)

## External links / resources [ᐞ](#table-of-contents)

<a id="external-links-resources"></a>

* [Symfony Flex set to enable RAD (Rapid Application Development)](https://www.symfony.fi/entry/symfony-flex-to-enable-rad-rapid-application-development)
* [Symfony 4: A quick Demo](https://medium.com/@fabpot/symfony-4-a-quick-demo-da7d32be323)
* [composer-version](https://github.com/vutran/composer-version)
* [Symfony Recipes Server](https://symfony.sh/)

## Authors [ᐞ](#table-of-contents)

<a id="authors"></a>

* [Tarmo Leppänen](https://github.com/tarlepp)

## License [ᐞ](#table-of-contents)

<a id="license"></a>

[The MIT License (MIT)](LICENSE)

Copyright © 2024 Tarmo Leppänen

---

[Back to previous](#table-of-contents)
