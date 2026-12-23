# Hi, I'm larai-w 👋

**AgeTech builder, caregiver at heart, and the person behind VEAI LAB. 🌱**

My experience as a **young carer** is why I build tools for caregiving and independent living. I care about the small, everyday moments: preparing for a care transition, remembering what happened today, and making it a little easier to ask for help.

I want these tools to feel warm and approachable, to respect the people using them, and to be honest about what they can and cannot do. They are not tied to any single condition.

I am also a certified project manager (PMP) who writes the code — from browser interfaces to AWS services and automated checks. Below are the projects, experiments and open-source contributions behind that work. Recent contributions have been approved by maintainers of Smart Forms (CSIRO), HAPI FHIR and Health New Zealand | Te Whatu Ora. 🛠

## 🔎 Start here: engineering evidence

### 🧪 [Open Care Evidence Toolkit](https://github.com/larai-w/open-care-evidence-toolkit)

An offline Python toolkit for inspecting synthetic care observations before they enter analytics or ML pipelines.

- **Data quality:** deterministic JSON/CSV checks with stable rule IDs and explicit missingness semantics.
- **Evaluation:** [controlled data-quality experiments](https://github.com/larai-w/open-care-evidence-toolkit/tree/main/benchmarks), including false alarms and missed problems.
- **Time and lineage:** [history replay](https://github.com/larai-w/open-care-evidence-toolkit/blob/main/HISTORY.md) distinguishes observation, revision and arrival times to prevent later information from entering earlier snapshots.
- **Reproducibility:** [CLI/browser compatibility](https://github.com/larai-w/open-care-evidence-toolkit/blob/main/docs/input-compatibility.md), synthetic fixtures and [CI](https://github.com/larai-w/open-care-evidence-toolkit/actions/workflows/test.yml).

This is data-quality and pipeline engineering evidence. The toolkit does not train or evaluate an ML model, and its examples do not establish clinical performance.

### 📦 Application engineering

| Project | What to inspect |
| --- | --- |
| [CareQuest](https://github.com/larai-w/carequest) | Local-first TypeScript PWA, optional Cognito authentication, backup/restore boundaries, Vitest and Playwright checks. [App](https://veai.jp/carequest/) |
| [CareReady](https://github.com/larai-w/careready-belongings-checker) | Offline belongings checklist for care transitions. [App](https://veai.jp/ready/) |
| [GutPacer](https://github.com/larai-w/GutPacer-ParkinSync-Module) | Bowel and medication records, Lambda/DynamoDB, LINE reminders and explicit observation semantics. In development. |
| [ParkinSync](https://github.com/larai-w/ParkinSync) | Synthetic health-data research and a deterministic HL7 FHIR R4 evidence path. No clinical inference. |

## 🤝 Open-source contributions

**Merged**

- [Smart Forms #2290](https://github.com/aehrc/smart-forms/pull/2290) — evaluate `enableWhenExpression` for blank and removed repeat group instances, so no state is left from removed answers.
- [HAPI FHIR JPA Server Starter #1028](https://github.com/hapifhir/hapi-fhir-jpaserver-starter/pull/1028) — exec form for self-configured health checks; the distroless image has no `/bin/sh`.
- [Smart Forms #2276](https://github.com/aehrc/smart-forms/pull/2276) — keep `enableWhen` state with its instance when a repeat group instance is removed.
- [HAPI FHIR JPA Server Starter #1026](https://github.com/hapifhir/hapi-fhir-jpaserver-starter/pull/1026) — fully qualified image name for Podman on RHEL/Fedora, where short names fail without a terminal.
- [fhir-py #175](https://github.com/beda-software/fhir-py/pull/175) — per-request headers in `client.execute` (e.g. `If-Match` for a single FHIR update), released in 2.3.2.
- [OHDSI DataQualityDashboard #699](https://github.com/OHDSI/DataQualityDashboard/pull/699) — `DEATH.person_id` uniqueness checks for CDM 5.3, 5.4 and 5.5.
- [Microduck #330](https://github.com/pollen-robotics/microduck/pull/330) — enforcing per-component artifact size budgets and required files.
- [Home Assistant frontend #54083](https://github.com/home-assistant/frontend/pull/54083) — accessible names for analytics consent switches.
- [Microduck #241](https://github.com/pollen-robotics/microduck/pull/241) — fresh camera snapshots through robotctl and console HTTP.
- [DuckDB documentation #7309](https://github.com/duckdb/duckdb-web/pull/7309) — recursive Parquet directory inputs, checked against two CLI versions.

**Approved, waiting to merge** — status checked on 2026-12-23; links show the current state.

- [HAPI FHIR JPA Server Starter #1027](https://github.com/hapifhir/hapi-fhir-jpaserver-starter/pull/1027) — pin PostgreSQL in the README compose examples; 18+ rejects the old mount.
- [Health NZ API standards #210](https://github.com/tewhatuora/api-standards/pull/210) — point moved implementation guide links to fhir-ig.digital.health.nz.

**In review**

- [JP Core #1129](https://github.com/jami-fhir-jp-wg/jp-core-v1x/pull/1129) — correct a URL, a search example and list numbering in the Japanese FHIR implementation guide.
- [LINZ Basemaps #3682](https://github.com/linz/basemaps/pull/3682) — fix the bundle step in the operator quick start, checked by running it.
- [Smart Forms #2293](https://github.com/aehrc/smart-forms/pull/2293) — pass each repeat group instance's own answers to `enableWhen` when a form opens with saved or initial values.
- [Podman #30563](https://github.com/podman-container-tools/podman/pull/30563) — show the JSON array form of Quadlet `HealthCmd=` and `HealthStartupCmd=`, and when an image without `/bin/sh` needs it.
- [stack-chan #904](https://github.com/stack-chan/stack-chan/pull/904) — READMEs for the smoke-test and calibration mods.
- [gitleaks-action #237](https://github.com/gitleaks/gitleaks-action/pull/237) — documenting which commits are scanned for each event type.

**In progress** — fixes and tests written, not submitted yet; proposed to the maintainer on the issues.

- [Smart Forms #2279](https://github.com/aehrc/smart-forms/issues/2279) — check every answer of a multi-answer question inside a repeating group.
- [Smart Forms #2280](https://github.com/aehrc/smart-forms/issues/2280) — `enableWhen` `!=` on an unanswered question of any type.
- [Smart Forms #2282](https://github.com/aehrc/smart-forms/issues/2282) — compare quantity answers by value when the units match.

Write-ups of the experiments behind these: [Running HAPI FHIR the Red Hat way](https://veai.jp/blog/hapi-fhir-podman-rhel-openshift/).

## 🛠 Tools and working approach

- **Languages:** Python, TypeScript and JavaScript.
- **Cloud:** AWS Lambda, DynamoDB, Cognito, S3/CloudFront and CDK.
- **Quality:** synthetic fixtures, regression checks, CI and explicit data contracts.
- **Delivery:** small reviewable changes, documented limitations and traceable implementation evidence.
- **Certifications:** PMP · ITIL 4 Managing Professional · AWS Certified AI Practitioner and Cloud Practitioner · PSM II.

My solo projects use AI-assisted development. The linked source, checks and review history show what has been implemented and evaluated; they should be read alongside each project's limitations.

🌱 More products: [Medication Promise](https://veai.jp/apps/medication-promise/), [EchoCare](https://veai.jp/apps/echocare/) and [かんたん家族サポート](https://veai.jp/kazoku-support/).

🌐 [VEAI LAB.](https://veai.jp/) · [Engineering and product writing](https://veai.jp/blog/) · 📫 [Cloud and delivery work](https://hire-veai.com/)
