# Automating FedRAMP 20x Evidence: From Screenshots to Machine-Readable Validation

A case study of how I built and ran automated evidence collection and validation for a FedRAMP 20x Moderate authorization at a compliance automation SaaS company.

> All examples here are simplified and sanitized. No client names, client data, credentials, or internal systems are shown. The fetcher patterns follow the public [paramify-fetchers](https://github.com/paramify/paramify-fetchers) repo.

---

## TL;DR

- **Problem:** FedRAMP 20x expects evidence that is machine-readable and continuously checked. Screenshots and spreadsheets don't meet that bar.
- **What I built:** read-only Python fetchers that pull live configuration from AWS, Azure, and Google Workspace; regex validators that test that evidence against requirements; a coverage CLI that shows which requirements still lack automated evidence; and an AI-assisted reviewer for every fetcher and validator pull request.
- **Result:** evidence that explains where it came from and re-checks itself, instead of screenshots gathered once per audit.

---

## Context: why FedRAMP 20x changes the evidence game

Traditional FedRAMP (Rev 5) is document-heavy: long SSPs, control narratives, and point-in-time screenshots.

FedRAMP 20x shifts the focus to **Key Security Indicators (KSIs)**: outcome-based requirements grouped into themes such as identity and access management (KSI-IAM) and monitoring, logging, and auditing (KSI-MLA). Cloud providers are expected to show that each KSI is met with **evidence that a machine can read and re-check**, ideally continuously.

That turns compliance into an engineering problem:

1. Where does the truth live? (Cloud and SaaS APIs.)
2. How do we collect it reliably and safely?
3. How do we prove it meets the requirement, every time, without a human eyeballing it?

## My role

Engineer on the team supporting the company's own FedRAMP 20x Moderate authorization, and later a Forward Deployed Engineer building the same kind of automation for customers.

- Wrote and maintained evidence fetchers and validators
- Built internal tooling for evidence coverage and code review
- Worked with the 3PAO and the FedRAMP PMO on evidence questions, and drove POA&M fixes

---

## Architecture

```mermaid
flowchart LR
    A[Cloud and SaaS APIs<br/>AWS, Azure, Google Workspace] -->|read-only credentials| B[Python fetchers]
    B --> C[JSON evidence<br/>+ provenance metadata]
    C --> D[Validators<br/>completeness first, then config checks]
    D --> E[GRC platform<br/>evidence sets mapped to requirements]
    E --> F[3PAO / FedRAMP review]
    G[Coverage CLI] -->|reads via API| E
    H[AI PR reviewer<br/>GitHub Actions] -->|reviews| B
    H -->|reviews| D
```

---

## Design principles

### 1. Read-only, least privilege
Every fetcher runs with a dedicated read-only identity scoped to the exact APIs it needs. A fetcher can describe a configuration but can never change it. This keeps the collector itself from becoming a risk.

### 2. Every record carries its provenance
An auditor should be able to trace any piece of evidence back to its source without asking me. Each output includes:

- which fetcher ran, and its code version (git commit)
- a run ID and the collection time in UTC
- the API that was called
- the identity that collected it
- a completeness status with expected vs collected counts

```json
{
  "metadata": {
    "fetcher": "google_workspace_2sv_enforcement",
    "fetcher_version": "git:3f2c1ab",
    "run_id": "2026-10-14T15-02-11Z-7c91",
    "collected_at": "2026-10-14T15:02:11Z",
    "source": "Admin SDK Directory API: users.list",
    "collector_identity": "evidence-readonly@example.com",
    "status": "complete",
    "expected_count": 142,
    "collected_count": 142
  },
  "summary": {
    "users_total": 142,
    "users_2sv_enforced": 142,
    "users_2sv_not_enforced": 0
  },
  "results": [
    { "user": "user-001@example.com", "isEnrolledIn2Sv": true, "isEnforcedIn2Sv": true }
  ]
}
```

### 3. Completeness before correctness
The worst evidence failure isn't a failed check. It's a check that **passes on partial data**. If an API rate-limits halfway through, a naive script returns half the users and every validator happily passes.

So fetchers follow pagination to the end, retry with backoff, and if they still can't finish, they **fail loudly** and mark the run `incomplete` instead of publishing partial results:

```python
import random
import time

class IncompleteCollection(Exception):
    pass

def with_backoff(call, retries=5):
    for attempt in range(retries):
        try:
            return call()
        except RateLimited as err:  # 429 or 5xx from the API client
            wait = getattr(err, "retry_after", None) or (2 ** attempt + random.random())
            time.sleep(wait)
    raise IncompleteCollection("API kept rate limiting after retries")

def collect_users(client):
    users, token = [], None
    while True:
        page = with_backoff(lambda: client.list_users(page_token=token, max_results=500))
        users.extend(page.get("users", []))
        token = page.get("nextPageToken")
        if not token:
            return users
```

### 4. One check per validator
Validators are small regex checks that run against the JSON evidence. Each one proves exactly one thing, so a failure points straight at the problem.

| Order | Validator | Regex (ECMAScript) | What it proves |
|---|---|---|---|
| 1 | Completeness | `"status":\s*"complete"` | The collection finished. Nothing else is trusted until this passes. |
| 2 | Enforcement | `"users_2sv_not_enforced":\s*0\b` | No user is exempt from 2-step verification. |

Each validator also states **what it does not prove**. For example, the enforcement check proves 2SV is required, not which second factor each user picked. That keeps the evidence honest in front of an assessor.

### 5. Keep automated and attestation evidence separate
Some requirements can't be fully proven by an API, like a training policy or a signed agreement. Those get attestation evidence in their own evidence sets, never mixed with automated checks. That way an "automated: passing" result always means what it says.

---

## Tooling that made it scale

### Evidence coverage CLI
A Python CLI that reads the GRC workspace through its API and reports, per requirement, whether evidence is automated, manual, or missing, plus a prioritized fix list. It answered the question leadership kept asking ("how close are we?") with a number instead of a guess.

### AI-assisted PR reviewer
A GitHub Actions workflow that uses Claude to review every fetcher and validator pull request against a checklist:

- read-only API scopes only
- pagination and retry handling present
- provenance fields included
- no secrets, client names, or personal names (the repo is public)

It caught issues before human review and kept quality consistent as more people contributed. API keys stay in CI secrets and never go to the model.

### Vulnerability evidence pipeline
Alongside configuration evidence, I helped build a Grype container-scanning step in CI/CD that feeds scan results into the platform, plus a CLI that normalizes severity across scanners, NVD, and GitHub Advisories and flags where they disagree.

---

## Results

- Requirements that used to rely on screenshots and written narratives now have automated evidence, with validators that re-check it on every run
- A clear view of which requirements still lacked automated evidence, turned into a prioritized fix list
- POA&M items closed with automated evidence of the fix, not just a written statement
- Every fetcher and validator pull request reviewed against the same checklist

---

## Lessons learned

1. **Evidence is a product, and the auditor is the user.** Provenance and plain-language statements mattered as much as the code.
2. **Fail loudly.** A clearly incomplete run is better than a quietly wrong pass.
3. **Small, single-purpose checks age better** than one clever regex that tests five things.
4. **Public repos need guardrails.** Automating the "no client names, no secrets" review step was worth it from day one.
5. **Not everything should be automated.** Knowing when attestation is the honest answer is part of the job.

## What I'd do next

- Sign evidence outputs and store them in write-once storage (for example, S3 Object Lock) for stronger integrity
- Run policy-as-code (OPA or Checkov) on Terraform plans so misconfigurations are blocked before deployment, not just detected after
- Add drift alerts when a validator flips from passing to failing between runs

---

**Related:** [Terraform Compliance-as-Code Project](https://github.com/bruceweygandt/Terraform-Compliance-as-Code-Project) · [My merged pull requests in paramify-fetchers](https://github.com/paramify/paramify-fetchers/pulls?q=is%3Apr+is%3Amerged+author%3Abruceweygandt)

**Contact:** [LinkedIn](https://linkedin.com/in/bruce-weygandt) · bruce.weyg@gmail.com
