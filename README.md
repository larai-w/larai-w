# Hi, I'm larai-w 👋

**AgeTech builder, caregiver at heart, and the person behind VEAI LAB. 🌱**

My experience as a **young carer** is why I build tools for caregiving and independent living. I care about the small, everyday moments: preparing for a care transition, remembering what happened today, and making it a little easier to ask for help.

I want these tools to feel warm and approachable, to respect the people using them, and to be honest about what they can and cannot do. They are not tied to any single condition.

I am also a certified project manager (PMP) who writes the code — from browser interfaces to AWS services and automated checks. Below are the projects, experiments and open-source contributions behind that work. Recent contributions have been approved by maintainers of Podman, Smart Forms (CSIRO), HAPI FHIR and Health New Zealand | Te Whatu Ora. 🛠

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

**12 merged pull requests across 8 projects**, mostly in healthcare data (HL7 FHIR and OMOP).

| Project | What changed | Merged |
| --- | --- | --- |
| **Smart Forms** (CSIRO) — FHIR questionnaires | Questions in repeating groups keep the right visibility when a row is removed | [#2276](https://github.com/aehrc/smart-forms/pull/2276) · [#2290](https://github.com/aehrc/smart-forms/pull/2290) |
| **HAPI FHIR** JPA Server Starter | Docker, Podman and health-check examples that work as written | [#1026](https://github.com/hapifhir/hapi-fhir-jpaserver-starter/pull/1026) · [#1027](https://github.com/hapifhir/hapi-fhir-jpaserver-starter/pull/1027) · [#1028](https://github.com/hapifhir/hapi-fhir-jpaserver-starter/pull/1028) |
| **Podman** — container engine | Health-check docs for images without `/bin/sh`: the JSON array form, including Quadlet | [#30563](https://github.com/podman-container-tools/podman/pull/30563) |
| **fhir-py** — Python FHIR client | Per-request headers, such as `If-Match` for safe updates; released in 2.3.2 | [#175](https://github.com/beda-software/fhir-py/pull/175) |
| **OHDSI** DataQualityDashboard | Uniqueness checks for death records in three data model versions | [#699](https://github.com/OHDSI/DataQualityDashboard/pull/699) |
| **Home Assistant** frontend | Accessible names for the analytics consent switches | [#54083](https://github.com/home-assistant/frontend/pull/54083) |
| **Microduck** (Pollen Robotics) | Fresh camera snapshots, and size limits for release files | [#241](https://github.com/pollen-robotics/microduck/pull/241) · [#330](https://github.com/pollen-robotics/microduck/pull/330) |
| **DuckDB** documentation | Reading Parquet files from nested folders | [#7309](https://github.com/duckdb/duckdb-web/pull/7309) |

<details>
<summary><b>Open pull requests</b> — in review as of 2026-12-31; links show the current state</summary>

| Project | What it changes | Pull request |
| --- | --- | --- |
| **Smart Forms** (CSIRO) | Saved answers, unanswered questions and quantities in `enableWhen` conditions | [#2293](https://github.com/aehrc/smart-forms/pull/2293) · [#2300](https://github.com/aehrc/smart-forms/pull/2300) · [#2301](https://github.com/aehrc/smart-forms/pull/2301) |
| **Health New Zealand** API standards | Links to implementation guides that moved (approved) | [#210](https://github.com/tewhatuora/api-standards/pull/210) |
| **LINZ Basemaps** (NZ government) | The bundle step in the operator quick start, checked by running it | [#3682](https://github.com/linz/basemaps/pull/3682) |
| **JP Core** — Japanese FHIR guide | Code system URLs, search examples and numbering | [#1129](https://github.com/jami-fhir-jp-wg/jp-core-v1x/pull/1129) |
| **stack-chan** | READMEs for two mods | [#904](https://github.com/stack-chan/stack-chan/pull/904) |
| **gitleaks-action** | Which commits are scanned for each event type | [#237](https://github.com/gitleaks/gitleaks-action/pull/237) |

</details>

Write-up of the experiments behind the HAPI FHIR and Podman changes: [Running HAPI FHIR the Red Hat way](https://veai.jp/blog/hapi-fhir-podman-rhel-openshift/).

## 🛠 Tools and working approach

- **Languages:** Python, TypeScript and JavaScript.
- **Cloud:** AWS Lambda, DynamoDB, Cognito, S3/CloudFront and CDK.
- **Quality:** synthetic fixtures, regression checks, CI and explicit data contracts.
- **Delivery:** small reviewable changes, documented limitations and traceable implementation evidence.
- **Certifications:** PMP · ITIL 4 Managing Professional · AWS Certified AI Practitioner and Cloud Practitioner · PSM II.

My solo projects use AI-assisted development. The linked source, checks and review history show what has been implemented and evaluated; they should be read alongside each project's limitations.

🌱 More products: [Medication Promise](https://veai.jp/apps/medication-promise/), [EchoCare](https://veai.jp/apps/echocare/) and [かんたん家族サポート](https://veai.jp/kazoku-support/).

🌐 [VEAI LAB.](https://veai.jp/) · [Engineering and product writing](https://veai.jp/blog/) · 📫 [Cloud and delivery work](https://hire-veai.com/)
