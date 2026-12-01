# Changelog

All repository content and GitHub configuration changes are recorded here.
This repository does not currently publish versioned releases, so entries are
grouped by date with pending pull-request work under **Unreleased**.

The changelog workflow updates the Unreleased section automatically for
same-repository pull requests. GitHub settings changes do not emit a file-change
event and must be recorded manually when they are made.

## Unreleased

- **Check branch-publication effects in the context-pack prompt**
  - Require reviewing push-triggered workflows and external integrations before publishing a branch or opening its PR.
  - Keep publication outstanding when hosted effects are unverified or exceed the approved scope; local Git isolation does not constrain hosted execution.

- **Reconcile preserved content branch with main**
  - Retained the context-pack prompt and library improvements alongside PR #16's verified README badge requirements.
  - Fixed review-draft Markdown formatting and distinguished historical assessment evidence from current validation.

- **Review reusable prompts and Project instructions**
  - Reviewed all 41 content resources; improved 30 and retained 11, with file-by-file reasons and 90 static scenario reviews in `ASSESSMENT.md`.
  - Corrected authorization and delivery defaults, tool-capability claims, clinical assumptions, CAD example geometry, Tennessee LLE references, and documentation-standard contradictions. Preserved domain safeguards and proportionate follow-up behavior.
  - Updated both input guides and regenerated the README catalog. No embedded live workflows or model/API evaluations were run as part of the content review.

- **Add repository AI context pack prompt**
  - Added `prompts/project-governance/repository-ai-context-pack.md` for creating and refreshing evidence-based `project-analysis.md` and `quick-context.md` files without replacing current source inspection.
  - Added the prompt's required inputs, safe defaults, and sensitive-data boundaries to `prompts/PROJECT-INPUTS.md`.
  - Updated the generated README catalog to include the new prompt.

- **Fix OpenClaw runbook Markdown lint**
  - Converted primary reference URLs in `prompts/automation/openclaw-secure-setup-runbook.md` to Markdown links.

- **Add software project living documentation standard prompt**
  - Added `prompts/project-governance/software-project-living-documentation-standard.md` with the reusable repository documentation standard and bootstrap instructions.
  - Updated the generated README catalog to include the new prompt.

- **Add hot tub modernization project instruction set**
  - Added `openai/instruction-sets/hot-tub/hot-tub-project-instructions.md` with the hot-tub modernization strategy, electrical-safety rules, compatibility checks, troubleshooting workflow, and upgrade recommendation format.
  - Updated the generated README catalog to include the new instruction set.

- **Add outdoor gym project instruction set**
  - Added `openai/instruction-sets/outdoor-gym/outdoor-gym-project-instructions.md` with the current project baseline, decision-state rules, design priorities, safety requirements, and repository expectations for the Highland Reserves outdoor gym.
  - Updated the generated README catalog to include the new instruction set.

- **Add Tennessee LLE exam prep instruction set**
  - Added `openai/instruction-sets/tennessee-lle/tennessee-lle-exam-prep-instructions.md` with the exam matrix, source hierarchy, practice modes, and remediation workflow for the Tennessee LLE study plan.
  - Updated the generated README catalog to include the new instruction set.

- **Fix GitHub API request validation in metadata automation**
  - Hardened the repository metadata workflow to validate the GitHub API base URL and reject path injection attempts before making API requests.
  - Updated the automated metadata script to keep requests scoped to the configured GitHub host.

- **Sync generated README catalog with repository contents**
  - Refreshed the generated resource catalog in `README.md` after adding the new instruction-set files.
  - Verified the markdown lint workflow checks pass locally for the README catalog, local-link validation, and script tests.

<!-- automated-changelog -->

<!-- changelog:pr-19:start -->
- **Bump the github-actions group with 3 updates** ([#19](https://github.com/mickpletcher/prompt-repo/pull/19))
  - Updated `.github/workflows/codeql.yml`.
  - Updated `.github/workflows/markdownlint.yml`.
<!-- changelog:pr-19:end -->

<!-- changelog:pr-18:start -->
- **Check hosted effects before context-pack branch publication** ([#18](https://github.com/mickpletcher/prompt-repo/pull/18))
  - Updated `prompts/project-governance/repository-ai-context-pack.md`.
<!-- changelog:pr-18:end -->

<!-- changelog:pr-17:start -->
- **Preserve context-pack prompt and improve library execution boundaries** ([#17](https://github.com/mickpletcher/prompt-repo/pull/17))
  - Updated `ASSESSMENT.md`.
  - Updated `openai/instruction-sets/cad/ai-cad-design-book.md`.
  - Updated `openai/instruction-sets/career/ats-resume-and-cover-letter.md`.
  - Updated `openai/instruction-sets/content/ai-prompt-engineering-media-creator.md`.
  - Updated `openai/instruction-sets/events/high-school-reunion.md`.
  - Updated `openai/instruction-sets/fitness/ai-trainer-nutrition-health.md`.
  - Updated `openai/instruction-sets/fitness/post-bariatric-ai-coach.md`.
  - Updated `openai/instruction-sets/fitness/voice-strength-conditioning-coach.md`.
  - Updated `openai/instruction-sets/hot-tub/hot-tub-project-instructions.md`.
  - Updated `openai/instruction-sets/hvac/hvac-troubleshooting.md`.
  - Updated `openai/instruction-sets/nutrition/bariatric-recipe-meal-planner.md`.
  - Updated `openai/instruction-sets/personal-website/personal-website-instruction-set.md`.
  - Updated `openai/instruction-sets/tennessee-lle/tennessee-lle-exam-prep-instructions.md`.
  - Updated `openai/instruction-sets/trading/trading-automations-project-instructions.md`.
  - Updated `openai/instruction-sets/vehicle/truck-bed-rack-designer.md`.
  - Updated `openai/instruction-sets/writing/epilepsy-memoir-development.md`.
  - Updated `openai/PROJECT-INPUTS.md`.
  - Added `prompt-library-review-and-improvement.md`.
  - Updated `prompts/automation/automation-project-agent-kickoff-prompt.md`.
  - Updated `prompts/automation/openclaw-secure-setup-runbook.md`.
  - Updated `prompts/automation/unattended-automation-reliability-audit.md`.
  - Updated `prompts/documentation/novice-ready-readme-and-distribution-review.md`.
  - Updated `prompts/github/dependency-update-triage-and-merge.md`.
  - Updated `prompts/github/github-actions-failure-diagnosis-and-repair.md`.
  - Updated `prompts/github/GitHub-Repository-Settings-Audit.md`.
  - Updated `prompts/github/github-social-preview-production.md`.
  - Updated `prompts/github/pull-request-and-branch-reconciliation.md`.
  - Updated `prompts/implementation/safe-backlog-item-implementation.md`.
  - Updated `prompts/implementation/specification-to-working-repository.md`.
  - Updated `prompts/powershell/powershell-rest-api-production-readiness.md`.
  - Added `prompts/project-governance/repository-ai-context-pack.md`.
  - Updated `prompts/project-governance/software-project-living-documentation-standard.md`.
  - Updated `prompts/PROJECT-INPUTS.md`.
  - Updated `prompts/project-review/software-project-assessment-and-remediation.md`.
  - Updated `prompts/security/privacy-first-local-tool-safety-review.md`.
  - Updated `README.md`.
<!-- changelog:pr-17:end -->

<!-- changelog:pr-15:start -->
- **Bump the github-actions group across 1 directory with 3 updates** ([#15](https://github.com/mickpletcher/prompt-repo/pull/15))
  - Updated `.github/workflows/codeql.yml`.
  - Updated `.github/workflows/markdownlint.yml`.
<!-- changelog:pr-15:end -->

<!-- changelog:pr-16:start -->
- **Require verified README status badges in repository audit prompt** ([#16](https://github.com/mickpletcher/prompt-repo/pull/16))
  - Updated `prompts/github/GitHub-Repository-Settings-Audit.md`.
<!-- changelog:pr-16:end -->

<!-- changelog:pr-13:start -->
- **Update CodeQL Action to 4.37.9** ([#13](https://github.com/mickpletcher/prompt-repo/pull/13))
  - Updated `.github/workflows/codeql.yml`.
<!-- changelog:pr-13:end -->

<!-- changelog:pr-12:start -->
- **Preserve README catalog line endings** ([#12](https://github.com/mickpletcher/prompt-repo/pull/12))
  - Updated `.github/scripts/readme-catalog.mjs`.
  - Updated `.github/scripts/readme-catalog.test.mjs`.
<!-- changelog:pr-12:end -->

<!-- changelog:pr-11:start -->
- **Add 12 reusable workflow prompts** ([#11](https://github.com/mickpletcher/prompt-repo/pull/11))
  - Updated `ASSESSMENT.md`.
  - Added `prompts/diagnostics/screenshot-evidence-triage.md`.
  - Added `prompts/documentation/novice-ready-readme-and-distribution-review.md`.
  - Added `prompts/github/dependency-update-triage-and-merge.md`.
  - Added `prompts/github/github-actions-failure-diagnosis-and-repair.md`.
  - Added `prompts/github/github-social-preview-production.md`.
  - Added `prompts/github/pull-request-and-branch-reconciliation.md`.
  - Added `prompts/implementation/specification-to-working-repository.md`.
  - Added `prompts/operations/safe-live-configuration-change.md`.
  - Updated `prompts/PROJECT-INPUTS.md`.
  - Added `prompts/release/cross-platform-desktop-release-readiness.md`.
  - Added `prompts/research/evidence-based-product-comparison.md`.
  - Added `prompts/research/official-source-and-data-catalog-audit.md`.
  - Added `prompts/windows/remote-service-connectivity-diagnosis.md`.
  - Updated `README.md`.
<!-- changelog:pr-11:end -->

<!-- changelog:pr-9:start -->
- **Add reusable engineering workflow prompts** ([#9](https://github.com/mickpletcher/prompt-repo/pull/9))
  - Updated `ASSESSMENT.md`.
  - Added `prompts/automation/unattended-automation-reliability-audit.md`.
  - Added `prompts/hardware/physical-device-change-readiness-gate.md`.
  - Added `prompts/implementation/safe-backlog-item-implementation.md`.
  - Added `prompts/powershell/powershell-rest-api-production-readiness.md`.
  - Updated `prompts/PROJECT-INPUTS.md`.
  - Added `prompts/project-review/software-project-assessment-and-remediation.md`.
  - Added `prompts/security/privacy-first-local-tool-safety-review.md`.
  - Updated `README.md`.
<!-- changelog:pr-9:end -->

<!-- changelog:pr-8:start -->
- **Improve repository security and validation** ([#8](https://github.com/mickpletcher/prompt-repo/pull/8))
  - Added `.github/scripts/check-markdown-links.mjs`.
  - Added `.github/scripts/check-markdown-links.test.mjs`.
  - Added `.github/workflows/codeql.yml`.
  - Updated `.github/workflows/markdownlint.yml`.
  - Updated `.gitignore`.
  - Updated `ASSESSMENT.md`.
  - Updated `COMPLETED-UPGRADES.md`.
  - Updated `CONTRIBUTING.md`.
  - Updated `FUTURE-UPGRADES.md`.
  - Updated `README.md`.
<!-- changelog:pr-8:end -->

- **2026-08-12: Add living project management files**
  - Added `ASSESSMENT.md`, `FUTURE-UPGRADES.md`, and `COMPLETED-UPGRADES.md`.
  - Established the current repository assessment and upgrade backlog.

- **Document reusable prompt inputs**
  - Added `prompts/PROJECT-INPUTS.md` with required information, missing context, safe defaults, and sensitive-data warnings for each prompt.

- **Document missing OpenAI Project inputs**
  - Added `openai/PROJECT-INPUTS.md` with required information, missing context, safe defaults, and personal-data flags for each instruction set.

- **Strengthen instruction set contracts**
  - Added a purpose section to the ATS resume instruction set.
  - Added response and change-control requirements to the CAD instruction set.
  - Required the patent assistant to report its current workflow stage.

- **Normalize instruction set naming**
  - Renamed `openai/instruction-sets/hvac/HVAC-Troubleshooting.md` to `openai/instruction-sets/hvac/hvac-troubleshooting.md`.

- **Add epilepsy memoir development instruction set**
  - Added `openai/instruction-sets/writing/epilepsy-memoir-development.md`.
  - Updated `README.md` with the generated catalog entry.

- **Add AI prompt engineering media creator instruction set**
  - Added `openai/instruction-sets/content/ai-prompt-engineering-media-creator.md`.
  - Updated `README.md` with the generated catalog entry.

- **Add modular truck bed rack designer instruction set**
  - Added `openai/instruction-sets/vehicle/truck-bed-rack-designer.md`.
  - Updated `README.md` with the generated catalog entry.

- **Add patent development assistant instruction set**
  - Added `openai/instruction-sets/legal/patent-development-assistant.md`.
  - Updated `README.md` with the generated catalog entry.

- **Add ATS resume and cover letter instruction set**
  - Added `openai/instruction-sets/career/ats-resume-and-cover-letter.md`.
  - Updated `README.md` with the generated catalog entry.

- **Add container home expansion instruction set**
  - Added `openai/instruction-sets/container-home/container-home-expansion.md`.
  - Updated `README.md` with the generated catalog entry.

- **Add AI CAD Design Book instruction set**
  - Added `openai/instruction-sets/cad/ai-cad-design-book.md`.
  - Updated `README.md` with the generated catalog entry.

- **Add bariatric recipe and meal planner instruction set**
  - Added `openai/instruction-sets/nutrition/bariatric-recipe-meal-planner.md`.
  - Updated `README.md` with the generated catalog entry.

- **Add voice strength and conditioning coach instruction set**
  - Added `openai/instruction-sets/fitness/voice-strength-conditioning-coach.md`.
  - Updated `README.md` with the generated catalog entry.

- **Group instruction sets under the OpenAI directory**
  - Moved event, fitness, and HVAC instruction sets under `openai/instruction-sets/`.
  - Updated the README catalog and repository layout guidance.

- **Add post-bariatric Phase 4 AI coach instruction set**
  - Added `openai/instruction-sets/fitness/post-bariatric-ai-coach.md`.
  - Updated `README.md` with the generated catalog entry.

- **Add AI trainer, nutritionist, and health analyst instruction set**
  - Added `openai/instruction-sets/fitness/ai-trainer-nutrition-health.md`.
  - Updated `README.md` with the generated catalog entry.

- **Add high school reunion ChatGPT Project instruction set**
  - Added `openai/instruction-sets/events/high-school-reunion.md`.

- **Clarify ChatGPT Project instruction set terminology**
  - Updated `CONTRIBUTING.md` to use the repository's defined term consistently.

- **Organize resources into category directories**
  - Moved prompts into `prompts/automation/` and `prompts/github/`.
  - Moved HVAC instructions into `instruction-sets/hvac/`.
  - Updated the generated resource catalog in `README.md`.

- **Clarify ChatGPT Project instruction set organization**
  - Updated `README.md`, `CONTRIBUTING.md`, and `instruction-sets/README.md` to define the intended use of instruction sets.

- **Validate generated repository metadata in CI**
  - Updated `.github/workflows/markdownlint.yml` to check the README catalog and run its tests.
  - Updated `README.md` to match the generated catalog.

<!-- changelog:pr-7:start -->
- **Add automation project kickoff prompt** ([#7](https://github.com/mickpletcher/prompt-repo/pull/7))
  - Added `prompts/automation-project-agent-kickoff-prompt.md`.
  - Updated `README.md`.
<!-- changelog:pr-7:end -->

<!-- changelog:pr-6:start -->
- **Automate README resource catalog** ([#6](https://github.com/mickpletcher/prompt-repo/pull/6))
  - Added `.github/scripts/readme-catalog.mjs`.
  - Added `.github/scripts/readme-catalog.test.mjs`.
  - Removed `.github/scripts/update-changelog.mjs`.
  - Added `.github/scripts/update-repository-metadata.mjs`.
  - Updated `.github/workflows/changelog.yml`.
  - Updated `CONTRIBUTING.md`.
  - Updated `README.md`.
<!-- changelog:pr-6:end -->

<!-- changelog:pr-5:start -->
- **Organize prompts and instruction sets** ([#5](https://github.com/mickpletcher/prompt-repo/pull/5))
  - Updated `CONTRIBUTING.md`.
  - Renamed `instruction sets/HVAC-Troubleshooting.md` to `instruction-sets/HVAC-Troubleshooting.md`.
  - Added `instruction-sets/README.md`.
  - Renamed `instruction sets/GitHub-Repository-Settings-Audit.md` to `prompts/GitHub-Repository-Settings-Audit.md`.
  - Updated `README.md`.
<!-- changelog:pr-5:end -->

<!-- changelog:pr-3:start -->
- **Bump DavidAnson/markdownlint-cli2-action from 4580e1612f6407034edd6c0e4e316d725920867b to 21c1be1b93ad9ed58fa840aacc3f279cde2a72ff in the github-actions group across 1 directory** ([#3](https://github.com/mickpletcher/prompt-repo/pull/3))
  - Updated `.github/workflows/markdownlint.yml`.
<!-- changelog:pr-3:end -->

<!-- changelog:pr-4:start -->
- **Organize prompts and instruction sets** ([#4](https://github.com/mickpletcher/prompt-repo/pull/4))
  - Added `.github/scripts/update-changelog.mjs` to generate pull-request entries.
  - Added `.github/workflows/changelog.yml` to maintain this file automatically.
  - Added `changelog.md` with the repository's complete known history.
  - Added `prompts/README.md` so Git tracks and documents the prompts directory.
  - Moved `GitHub-Repository-Settings-Audit.md` to `instruction sets/GitHub-Repository-Settings-Audit.md` without changing its contents.
  - Updated `.github/PULL_REQUEST_TEMPLATE.md` with a changelog-verification item.
  - Updated `CONTRIBUTING.md` with the requested directory path and changelog process.
  - Updated `README.md` with the new path, content type, directory organization, and changelog link.
<!-- changelog:pr-4:end -->

## 2026-08-11

### Repository content and automation

- Renamed `GitHub-Repository-Audit.md` to `GitHub-Repository-Settings-Audit.md` without changing its content ([#2](https://github.com/mickpletcher/prompt-repo/pull/2)).
- Replaced the one-line README with the repository purpose, intended audience, catalog, usage instructions, organization, support, security, status, license, and badges ([#1](https://github.com/mickpletcher/prompt-repo/pull/1)).
- Added `.github/CODEOWNERS` with `@mickpletcher` as the default owner.
- Added issue forms for content problems and content requests, plus private-security-report routing.
- Added `.github/PULL_REQUEST_TEMPLATE.md` with validation and safety checks.
- Added `.github/assets/social-preview.jpg` as a 1280×640, 82,293-byte JPEG.
- Added `.github/dependabot.yml` for monthly grouped GitHub Actions updates.
- Added `.github/workflows/markdownlint.yml` with read-only permissions, timeouts, concurrency control, and full-SHA action pins.
- Added `.markdownlint-cli2.jsonc` and `.gitignore`.
- Added `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, and `SUPPORT.md`.

### GitHub repository configuration

- Added the repository About description and the topics `prompts`, `prompt-engineering`, `ai-prompts`, `project-instructions`, `developer-tools`, `automation`, `github`, and `codex`.
- Uploaded the custom social preview and hid unused Releases, Packages, and Deployments sections.
- Disabled Wiki and Projects while retaining Issues and pull requests.
- Enabled squash-only merging, branch-update suggestions, auto-merge, and automatic deletion of merged branches.
- Added the active `Protect main` ruleset with an administrator bypass, pull-request requirement, conversation resolution, required `markdownlint` check, and force-push/deletion protection.

### GitHub security configuration

- Enabled the dependency graph, Dependabot alerts, malware alerts, security updates, grouped security updates, and private vulnerability reporting.
- Retained secret scanning and push protection.
- Required GitHub Actions dependencies to use full commit SHAs.
- Retained read-only default workflow permissions and prevented Actions from creating or approving pull requests.

## 2026-08-07

### Initial repository

- Created the repository with a one-line README and MIT License.
- Added `GitHub-Repository-Audit.md` containing the reusable GitHub repository audit and configuration prompt.
