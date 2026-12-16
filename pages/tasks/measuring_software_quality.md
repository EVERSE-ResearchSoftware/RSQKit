---
title: "How to measure software quality and project health"
description: "Why measuring the quality and health of your research software matters, and how to run the EVERSE quality pipelines (resqui) automatically in your repository with GitHub Actions."
contributors: ["Andrés Montero"]
page_id: measuring_software_quality
related_pages:
  tasks: [ci_cd, task_automation_github_actions, research_software_security, fair_rs, static_analysis, maintaining_research_software, licensing_software, citing_software, testing_software]
quality_indicators: [software_has_license, software_has_citation, has_ci_tests, human_code_review_requirement, has_published_package, no_leaked_credentials, project_is_active, dependency_management, no_critical_vulnerability]
keywords: ["software quality", "quality assessment", "quality indicators", "project health", "continuous integration", "github actions", "ci/cd"]
roles: [researcher_who_codes, research_software_engineer, principal_investigator, project_manager, product_owner]
stages: [development, quality_assurance, release, maintenance]
---

## Why should you measure the quality and health of your research software?

Research software changes quickly: people join and leave the project, dependencies age, and deadlines push good practices aside.
Without measuring, problems such as a missing licence, changes merged without tests or review, or a credential committed by mistake often go unnoticed until someone tries to reuse, cite or depend on your software.
By then they are harder and more expensive to fix, and they can affect the trust others place in your results.

Measuring quality means checking your software against agreed [quality indicators](all_indicators), such as "the software has a licence", "the software can be cited" or "no credentials have been leaked in the repository".
Measuring project health looks at the project around the code: whether it is actively maintained, whether changes are reviewed and tested, and whether its dependencies are kept up to date.
Together, they tell you not only whether your code works today, but whether it is likely to remain usable, reusable and safe to depend on.

Regular, automated measurement turns quality from a vague goal into something visible and comparable.
It shows trends over time, so you can see whether your project is improving or slowly degrading, and it highlights the next concrete thing to fix.
It also gives users, reviewers and funders evidence they increasingly ask for when deciding whether to trust, adopt or support a piece of research software.

Indicators are proxies, not proof.
Passing "has CI tests" does not mean the tests are good, and a failed check is a prompt to look closer rather than a verdict.
Not every indicator fits every project either: a small analysis script, a prototype and a widely used library need different sets of checks, so choose the ones that match the purpose and maturity of your software.

### Solutions

- **Agree on what "quality" means for your project.**
  Browse the [EVERSE quality indicators](all_indicators) and pick a small set that matters for your software, starting with basics such as licensing, citation, CI tests and code review.
  See [Adopting FAIR software practices](fair_rs), [Licensing software](licensing_software) and [Citing software](citing_software) for the reasoning behind several of these indicators.

- **Automate the measurement.**
  Manual checklists are forgotten; checks that run in continuous integration are not.
  Use [resqui][resqui-docs], the command line tool behind the EVERSE quality pipelines, to assess a repository against a configurable set of indicators.
  resqui runs established tools as plugins, including {% tool "howfairis" %} for licences, {% tool "cffconvert" %} for citation files, {% tool "openssf-scorecard" %} for CI, code review, releases and dependency checks, and {% tool "gitleaks" %} for leaked credentials.
  It produces a machine-readable JSON-LD report that follows the EVERSE Research Software Quality Assessment schema, linking each result to its indicator.

- **Try it locally first.**
  Before adding it to CI, run resqui once on your own machine to see what it reports.
  resqui requires Python and Docker (most plugins run in containers) and a GitHub token with read access.

```bash
python -m venv .venv
source .venv/bin/activate
pip install resqui
cd /path/to/your/repository
resqui -t $GITHUB_TOKEN -o resqui_summary.json
```

- **Look at the results over time.**
  Upload the reports to [DashVERSE][dashverse-repo], the EVERSE software quality dashboard, to see the results of your projects in one place and follow how they evolve.
  Uploading is optional; the report file on its own is already useful.

- **Turn findings into work.**
  Treat each failed indicator as a candidate issue in your tracker, fix the ones that matter most, and document why you consider others not applicable.

## How do you add the quality pipeline action to your repository?

This section shows how to run resqui automatically in a GitHub repository using the resqui GitHub Action.

### Description

The [resqui GitHub Action][resqui-github-action] installs resqui and runs it inside a {% tool "github_actions" %} workflow.
Once the workflow file is in your repository, every push (or every scheduled run) produces a fresh quality assessment without anyone having to remember to run it.
If you are new to GitHub Actions, read [Task automation using GitHub Actions](task_automation_github_actions) and [CI/CD](ci_cd) first.

### Considerations

- The action needs a GitHub token.
  The token GitHub creates automatically for each workflow run (`secrets.GITHUB_TOKEN`) is enough; you do not need to create a personal token.
- Uploading to DashVERSE is optional.
  If you want the results on the dashboard, you need a DashVERSE token stored as a secret; without it the assessment still runs and only the upload step is skipped.
- The action reports, it does not block.
  Indicators that are not met are shown in the job log and the report, but they do not make the workflow fail, so you can adopt it without breaking existing pipelines.
- Choose when it runs.
  Running on every push gives the most detail, while a weekly schedule is often enough to follow project health and uses fewer CI minutes.
- Pin the version.
  Referring to a released version of the action (for example `@v0.3.0`) rather than `@main` keeps your results reproducible and protects you from unexpected changes.
- Some checks rely on external tools and services.
  For example, the OpenSSF Scorecard checks query the GitHub API, so results can vary with repository visibility, settings and API limits.

### Solutions

- **Add a workflow file.**
  Create the file `.github/workflows/resqui.yml` in your repository with the following content, commit it and push it to GitHub:

```yaml
name: Software quality assessment

on:
  push:
    branches: [main]
  schedule:
    - cron: "0 6 * * 1"   # every Monday at 06:00 UTC
  workflow_dispatch:       # allows running it manually from the Actions tab

jobs:
  resqui:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Run resqui
        uses: EVERSE-ResearchSoftware/resqui-github-action@v0.3.0
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}

      - name: Keep the report
        uses: actions/upload-artifact@v4
        with:
          name: resqui-report
          path: resqui_summary.json
```

- **Check the results.**
  Open the **Actions** tab of your repository, select the "Software quality assessment" workflow and open the latest run.
  The log of the "Run resqui" step lists each indicator with a tick or a cross, and the `resqui-report` artifact contains the full JSON report with the evidence for each result.

- **Optionally, send the results to DashVERSE.**
  Obtain a token from your DashVERSE instance and add it to your repository as a secret named `DASHVERSE_TOKEN` (**Settings → Secrets and variables → Actions → New repository secret**).
  Then pass it to the action:

```yaml
      - name: Run resqui
        uses: EVERSE-ResearchSoftware/resqui-github-action@v0.3.0
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          dashverse_token: ${{ secrets.DASHVERSE_TOKEN }}
```

- **Optionally, choose your own indicators.**
  By default resqui checks a basic set of indicators: licence, citation, CI tests, code review, published package and leaked credentials.
  To change this, add a configuration file such as `.resqui.json` to the root of your repository, listing the indicators and the plugin that checks each one, and pass its path with the `config` input:

```json
{
  "indicators": [
    { "name": "software_has_license", "plugin": "HowFairIs", "@id": "https://w3id.org/everse/i/indicators/software_has_license" },
    { "name": "software_has_citation", "plugin": "CFFConvert", "@id": "https://w3id.org/everse/i/indicators/software_has_citation" },
    { "name": "has_ci_tests", "plugin": "OpenSSFScorecard", "@id": "https://w3id.org/everse/i/indicators/has_ci_tests" },
    { "name": "project_is_active", "plugin": "OpenSSFScorecard", "@id": "https://w3id.org/everse/i/indicators/project_is_active" },
    { "name": "no_leaked_credentials", "plugin": "Gitleaks", "@id": "https://w3id.org/everse/i/indicators/no_leaked_credentials" }
  ]
}
```

```yaml
      - name: Run resqui
        uses: EVERSE-ResearchSoftware/resqui-github-action@v0.3.0
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          config: .resqui.json
```

  Run `resqui indicators` locally to list the available plugins and their indicators, and see the [resqui configuration reference][resqui-configuration] and the ready-made configurations in the [QualityPipelines repository][qualitypipelines-repo] for more examples.

- **Make the results visible.**
  Mention the quality assessment in your README or contributing guide, so that contributors know it exists and where to find the results.

## Further Reading

- **[resqui documentation][resqui-docs]** — The official documentation of the EVERSE quality pipelines, with a first-assessment tutorial, how-to guides for custom configurations and CI integration, and a reference of the command line options.
  Useful for research software engineers who want to go beyond the default setup.

- **[resqui GitHub Action][resqui-github-action]** — The repository of the GitHub Action used on this page, describing its inputs and giving example workflows.
  Useful when you set up or update the workflow in your repository.

- **[EVERSE quality indicators](all_indicators)** — The list of research software quality indicators used by RSQKit and resqui, with their descriptions and related tasks.
  Useful for everyone deciding which aspects of quality to measure.

- **[OpenSSF Scorecard checks][scorecard-checks]** — Documentation of the checks run by OpenSSF Scorecard, which resqui uses for several project health indicators.
  Useful for understanding why a specific check passes or fails.

{% assign child_pages = page.child_pages | join: ', ' %}
{% if child_pages != null and child_pages != '' %}
## Tool- or Domain-Specific Tasks

This is a suggested list of tool-specific sub-tasks to have a look at.

{% include section-navigation-tiles.html type="tasks" custom=child_pages sort=false col=2 %}
{% endif %}


[resqui-docs]: https://everse.software/QualityPipelines/
[resqui-configuration]: https://everse.software/QualityPipelines/reference/configuration/
[resqui-github-action]: https://github.com/EVERSE-ResearchSoftware/resqui-github-action
[qualitypipelines-repo]: https://github.com/EVERSE-ResearchSoftware/QualityPipelines
[scorecard-checks]: https://github.com/ossf/scorecard/blob/main/docs/checks.md
[dashverse-repo]: https://github.com/EVERSE-ResearchSoftware/DashVERSE