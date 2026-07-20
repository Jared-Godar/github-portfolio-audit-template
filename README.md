# GitHub Portfolio Audit Template

<!-- INTRO: WHY AUDIT YOUR PORTFOLIO
Write 2-3 sentences in your own words about why you decided to audit your personal GitHub, 
what you were worried about, and what you wanted the result to be. This is Jared's voice.
-->

## TL;DR

This is a **fork-friendly template for auditing your personal GitHub portfolio** — systematically reviewing your repositories against a comprehensive risk taxonomy, making informed decisions about which to keep public and which to privatize, and encoding those decisions in automation so your portfolio stays clean and intentional over time.

Here's what you'll get:

- **A structured audit process** for ~100 repositories against 9 risk categories (employer material, licensed content, secrets, datasets, copyright, attribution, and presentation)
- **A decision matrix** (CSV-based, batch-processable) to track your triage and evidence
- **Governance automation** — CI workflows that enforce decision logging, metadata consistency, and full-history secret scanning
- **Reusable machinery** — copy the workflows, customize the labels and rules, and adapt them to your context

The audit is **repeatable and evidence-backed**. No guesswork, no "probably fine." Everything you decide gets logged and stays logged.

## Getting Started

### What You'll Need

- A GitHub account with access to your repositories
- Roughly **2 hours** to audit your portfolio (scalable — do it in batches)
- This repo forked into your GitHub account (or cloned locally to start)
- Optional but recommended: [`gitleaks`](https://github.com/gitleaks/gitleaks) CLI for local secret scanning

### 7 Steps to Audit Your Portfolio

**Step 1: Fork This Repo**

Click "Fork" at the top of this repository to create your own copy. This repo is your audit control plane — your decisions, your rules, your timeline.

```bash
# Or clone locally
git clone git@github.com:<YOUR-USERNAME>/github-portfolio-audit-template.git
cd github-portfolio-audit-template
```

**Step 2: Customize Your Repo List**

Open `TRIAGE_MATRIX.csv` and add a row for each of your repositories you want to audit. Start with your most active or visible repos (those most likely to be reviewed by colleagues or interviewers).

```csv
Repo Name,Employer/Client,Licensed Content,Partner Training,Internal Info,Secrets/Credentials,Private Datasets,Copyright,Image Attribution,Presentation/Framing,Disposition,Evidence
my-web-app,N,N,N,N,N,N,N,N,N,Keep Public,Reviewed 2026-07-20; no employer material; all images properly attributed
```

**Step 3: Audit Each Repository Against the Risk Taxonomy**

For each repo in your matrix, work through the 9-category taxonomy (detailed below). For each category:

- **Y** = You found a risk or can't rule it out → flag as high-priority
- **N** = You've reviewed and cleared this category → note your evidence
- **Unsure** = You need to investigate further → escalate this repo

Use the taxonomy as a **checklist**. Conservative default: assume risky until you have proof otherwise.

**Step 4: Make Disposition Decisions**

For each repo, decide:

- **Keep Public** — all categories cleared; the repo adds credibly to your portfolio
- **Privatize** — one or more unresolved risks; move it to private
- **Remediate & Re-evaluate** — you found an issue (like a secret) but can fix it; fix it, re-scan, and revisit

Record your decision and evidence in the `Disposition` and `Evidence` columns.

**Step 5: Privatize High-Risk Repositories**

For repos marked "Privatize":

```bash
gh repo edit <repo-name> --visibility private
```

This action is **fully reversible** — you can flip a repo back to public if you later remediate an issue.

**Step 6: Set Up Governance Automation**

The included CI workflows enforce decision discipline:

- **`full-history-scan.yml`** — Runs `gitleaks` on your full commit history to detect any secrets you might have missed (runs on schedule or on-demand)
- **`pr-metadata-gate.yml`** — Enforces that every PR has labels (`type:`, `area:`), a milestone, and a CHANGELOG entry

Enable these workflows and customize the labels and schedules for your needs.

**Step 7: Document and Monitor**

- **DECISIONS.md** — Record consequential choices ("why I privatized `old-project`")
- **TIMELINE.md** — Add milestones as you complete phases ("audit phase 1 complete")
- **CHANGELOG.md** — Update as you make improvements ("added secret scanning to CI")

Your portfolio stays intentional because every change is logged and reviewable.

## Why This Matters

### A Portfolio Is an Exposure Surface

Your GitHub profile is often the first place a colleague, potential employer, or security researcher looks. It's not just code — it's a record of your judgment, your security practices, and (sometimes without meaning to) sensitive information.

**"Probably fine" isn't a posture.** You should know:

- Whether that old bootcamp project contains unlicensed material
- Whether a repo ever held credentials (even if deleted, it's in history)
- Whether you're comfortable with a piece of work being attributed to you publicly

### Governance Automation Scales

Instead of relying on memory or manual review, automation enforces your rules. Once you've documented a decision, CI checks make sure you stay consistent. This works whether you have 10 repos or 1000.

### Evidence > Assumption

This audit methodology is **evidence-backed**. You don't mark a repo as safe because "it looks fine." You mark it safe because you can point to your checklist and say, "I reviewed categories 1-9, found no issues, and documented it."

## The Risk Taxonomy

Use these **9 categories** to evaluate every repository. For each, I've included concrete examples and guidance on how to clear it.

### 1. Employer / Client Material

**What to look for:**
- Code written while employed (even on personal time, if it's related to your role)
- Internal frameworks or libraries your employer built
- Client deliverables or project artifacts
- Engagement-specific documentation

**How to clear it:**
- Confirm with your employer or former employer that you can publicly share this work
- Check any employment agreements or IP clauses
- If in doubt, privatize it

**Conservative default:** Assume risky. Employer materials usually have IP implications.

---

### 2. Licensed Course Content

**What to look for:**
- Projects from paid bootcamps (Codecademy, General Assembly, Springboard, etc.)
- Curriculum-specific assignments with vendor restrictions
- Solutions to licensed course problems

**How to clear it:**
- Check your course's terms of service — some allow portfolio sharing, others don't
- Verify with the course provider if unclear
- Personal implementations of *concepts* are usually fine; direct copies of provided starter code often aren't

**Conservative default:** Assume risky. Bootcamp materials often come with restrictions.

---

### 3. Partner / Vendor Training Content

**What to look for:**
- Training materials provided by external partners (e.g., AWS training, Stripe workshops)
- Code samples provided by a vendor for reference or learning
- Partner-labeled documentation or templates

**How to clear it:**
- Check if the training material is open-source or MIT-licensed
- Confirm the vendor allows you to share your work based on their training
- If it's a derivative of proprietary training, privatize it

**Conservative default:** Assume risky if the original material wasn't open-source.

---

### 4. Internal / Non-Public Information

**What to look for:**
- Organizational documentation (architecture, infrastructure details)
- Non-public API schemas or internal system designs
- Third-party non-public data you accessed or worked with
- Unpublished research or preliminary findings

**How to clear it:**
- Confirm the information is now public or sufficiently anonymized
- Verify no organizational or third-party secrets remain
- Redact any IPs, hostnames, or identifying details

**Conservative default:** Assume risky. Once it's public, you can't take it back.

---

### 5. Secrets / Credentials

**What to look for:**
- API keys, tokens, or connection strings in code or history
- SSH keys or private certificates
- Passwords or session secrets
- OAuth tokens or service account credentials

**How to clear it:**
- **Mandatory:** Run a full-history secret scan using `gitleaks` or similar (never rely on visual review alone)
- If secrets are found, use `git filter-branch` or similar to remove them from history
- Rotate any exposed credentials immediately
- Re-scan to confirm removal

**Conservative default:** Assume risky until a full-history scan confirms otherwise.

---

### 6. Private Datasets

**What to look for:**
- Research data without clear public or licensed provenance
- Personally identifiable information (PII) or sensitive data
- Data you don't have explicit permission to share
- Datasets from third-party APIs with usage restrictions

**How to clear it:**
- Confirm the dataset is public or you have a license to share it
- Verify no PII or sensitive information is included
- Check API terms of service if the data was scraped or downloaded

**Conservative default:** Assume risky. Data ownership and licensing are complex.

---

### 7. Copyrighted Material

**What to look for:**
- Scraped or embedded text from websites without attribution
- Images or graphics used without a license or fair-use justification
- Substantial excerpts from books or publications
- Media (audio, video) without explicit permission

**How to clear it:**
- Verify you have a license (Creative Commons, commercial, etc.) or fair-use grounds
- Add proper attribution and license information
- Remove or replace unlicensed material

**Conservative default:** Assume risky. Reuse without explicit license is a liability.

---

### 8. Image Attribution

**What to look for:**
- Images in README or documentation without a source link
- Graphics or diagrams without attribution
- Stock photos without license confirmation
- Embedded images where the source or license is unclear

**How to clear it:**
- For every image, document the source (URL or author)
- Confirm the license (Creative Commons, stock service, public domain, etc.)
- Add attribution in the README or alt text
- Link to the original source where possible

**Conservative default:** Assume risky until you can point to a source and valid license.

---

### 9. Presentation / Framing Review

**What to look for:**
- Does the work read clearly to someone unfamiliar with your context?
- Are there outdated assumptions or framing that might confuse a reader?
- Does the code look like your best work, or is it rough/experimental?
- Is there anything in the tone, comments, or structure that could reflect poorly on your judgment?

**How to clear it:**
- Read the README and code as if you're a stranger reviewing your portfolio
- Check for clarity, professionalism, and accuracy of claims
- Customize this category for your context (e.g., if you work in a sensitive industry, frame this around regulatory or brand risk)

**Conservative default:** This is subjective. Trust your judgment, but err on the side of professionalism.

---

### Customization: Your Edge Cases

The taxonomy is a starting point. **If your situation has edge cases, customize these categories.** Examples:

- **Biotech researcher:** Add a category for unpublished research or data with embargo dates
- **Contractor with NDAs:** Add a category for client-specific code or frameworks
- **Open-source contributor:** Add a category for contributor agreements or CLAs
- **Academic:** Add a category for pre-publication research or conference submissions

The principle: **evidence, not assumption**. If a category doesn't apply to you, remove it. If you have a custom risk, add it.

## Using the TRIAGE_MATRIX.csv

The matrix is your audit control ledger. Here's what each column means:

- **Repo Name** — Your repository name or full GitHub URL
- **Employer/Client** through **Presentation/Framing** — Risk categories (Y/N/Unsure)
- **Disposition** — Your decision: "Keep Public", "Privatize", or "Remediate & Re-evaluate"
- **Evidence** — Brief note on your reasoning: "Reviewed 2026-07-20; no secrets found; all images attributed" or "Contains employer code; privatizing per IP agreement"

**How to fill it in:**

1. For each category, mark Y, N, or Unsure
   - **Y** = Found a risk or unresolved → escalate
   - **N** = Reviewed and cleared → note evidence
   - **Unsure** = Needs investigation

2. Conservative scoring: Default to risky. Flip to safe when you have clear evidence.

3. Example row (already in the CSV):
   ```
   my-web-app,N,N,N,N,N,N,N,N,N,Keep Public,Reviewed 2026-07-20; no employer material; full-history scan passed; images in /docs properly attributed; README clear
   ```

4. Once you've audited ~10-20 repos, you'll notice patterns. Use those to speed up the rest.

**Batch processing:** If you have 100 repos, audit in phases (20 per week). Update the TRIAGE_MATRIX as you go, and commit it regularly so you have a history of your progress.

## Governance Setup

The included CI workflows encode your decisions in automation:

### Full-History Secret Scanning (`full-history-scan.yml`)

Runs `gitleaks` on your entire commit history to detect secrets you might have missed (keys, tokens, passwords, credentials). This is a **Cat-5 security gate** — it must pass before you finalize any repo as "safe to keep public."

**What it does:**
- Runs on a schedule (default: weekly) or on-demand
- Scans your entire history with `gitleaks detect --log-opts="--all"`
- Redacts findings and exits with code 1 if any secrets are found

**If findings surface:**
1. Use `gitleaks` locally to confirm and locate the secret
2. Remove it from history (`git filter-branch` or `git filter-repo`)
3. Rotate any exposed credentials immediately
4. Push the cleaned history and re-scan

### PR Metadata Gate (`pr-metadata-gate.yml`)

Enforces that every PR to this audit repo meets baseline standards:
- At least one `type:` label (`type:audit`, `type:governance`, `type:docs`)
- At least one `area:` label (`area:triage`, `area:governance`, `area:secret-scanning`)
- A milestone assigned
- A CHANGELOG entry under `## Unreleased`

This keeps your audit history clean and traceable.

**Customize these rules** in the workflow — they're a template. Adjust labels, milestones, and gates for your context.

### Setting Up Labels

Use the included `labels.json` to bootstrap your label taxonomy. Create labels in your repo:

```bash
# Manually in GitHub: Settings → Labels → New Label
# Or use a tool to batch-create from labels.json
```

See the section below for label definitions.

## What's Included

- **README.md** — This file; your getting-started guide
- **TRIAGE_MATRIX.csv** — Audit matrix with headers and one example row
- **DECISIONS.md** — Append-only log of consequential audit decisions
- **TIMELINE.md** — Append-only milestone log
- **CHANGELOG.md** — Release notes and project history
- **.github/workflows/full-history-scan.yml** — Recurring secret scan on your entire history
- **.github/workflows/pr-metadata-gate.yml** — CI gate enforcing PR metadata standards
- **labels.json** — Label taxonomy template (create these in your GitHub repo settings)
- **LICENSE** — MIT license; modify the copyright holder if you fork this template

## Customization Guide

### Which Files to Modify

**Always customize these:**

- **TRIAGE_MATRIX.csv** — Add your repositories, audit each one, record decisions
- **labels.json** — Adjust colors and descriptions to match your style guide
- **DECISIONS.md** — Add entries as you make audit choices
- **TIMELINE.md** — Log milestones as you progress
- **.github/workflows/full-history-scan.yml** — Adjust the schedule (default: weekly) and any `gitleaks` flags
- **.github/workflows/pr-metadata-gate.yml** — Adjust labels, milestone requirements, and validation logic

### Which Files to Leave Alone

**Don't modify these unless you have a specific reason:**

- The workflow logic itself — these are battle-tested patterns
- The risk taxonomy categories (unless you have edge cases) — this taxonomy is comprehensive and generalizable
- The README structure — this is designed to onboard new forkers

### Adapting the Risk Taxonomy

If your situation has edge cases, **add or refine categories**:

1. Open the **"The Risk Taxonomy"** section in this README
2. Add your custom category (e.g., "Unpublished Research" for academics)
3. Include examples, clearing criteria, and conservative defaults
4. Update the TRIAGE_MATRIX.csv header to include your custom column

Example: If you're a contractor, add:
```
5.5. NDA / Confidential Agreement,Contractor engagements with active NDAs or confidentiality obligations,Confirm with the client that the code is no longer confidential; check your NDA terms; if unsure privatize it,Assume risky until you have written confirmation
```

## Troubleshooting

### "How do I know if a repo is safe to keep public?"

Use the 9-category taxonomy as a checklist. For each repo:

1. Go through each category
2. Mark Y/N/Unsure based on your review
3. Collect evidence (screenshots, confirmation emails, test results)
4. If any category is Y or Unsure, privatize the repo
5. Only mark a repo "Keep Public" if all categories are N (cleared)

**Pro tip:** Start with repos you're confident about to build momentum. Harder decisions (old bootcamp projects, code from your first job) get easier as you establish patterns.

### "What if I find a secret in history?"

1. **Confirm with `gitleaks`** — Run `gitleaks detect --source <repo-path>` locally to get details
2. **Remove it** — Use `git filter-repo` or `git filter-branch` to purge the secret from all commits
3. **Rotate credentials** — Any exposed key, token, or password should be rotated immediately
4. **Re-scan** — Push the cleaned history and run the full-history scan again to confirm removal
5. **Privatize (temporarily)** — Until confirmed clean, mark the repo as private in your matrix

### "How do I manage 100 repos?"

The TRIAGE_MATRIX scales:

1. **Batch-process** — Audit in phases (20 repos per week, for example)
2. **Use patterns** — After 10-20 repos, you'll notice patterns ("all my 2015 bootcamp projects have the same issues"). Apply those patterns to new repos
3. **Automate what you can** — Use `gitleaks` in CI to catch secrets automatically; you focus on judgment calls (copyright, framing, etc.)
4. **Commit regularly** — Push your TRIAGE_MATRIX progress weekly so you have a history

## Read More

The full audit methodology, results, and decision logs are documented in the **case study repository**:

→ [**Jared Godar — GitHub Portfolio Audit Case Study**](https://github.com/Jared-Godar/gh-repository-automized-modernization-audit)

That repo shows the audit in action: the risk taxonomy applied to a real portfolio, the decisions made for each repo, the remediation steps taken, and the governance automation that keeps it clean. Use it as a reference and inspiration for your own audit.

---

**Ready to audit your portfolio?** Fork this repo, work through the 7 steps above, and make your GitHub portfolio intentional and defensible.

Questions or feedback? Open an issue in your fork or reach out to the author.
