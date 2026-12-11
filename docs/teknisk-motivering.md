# Teknisk Motivering: Säkerhet

## Beslut

Säkerhet job may stop a merge when npm audit or Trivy find a high or critical vulnerability, even if every test is green.

## Vad den stoppar och vad den släpper igenom

The job runs `npm audit --omit=dev --audit-level=high`, Trivy on the repo and on the `hlv-api` and `hlv-client` images, and a ZAP baseline scan of the running app.

On 9 Dec it stopped two unrelated PRs (#209, a CSS colour fix, and #211, a docs change). A critical advisory for `mongodb` had been published after the last green run. It was fixed by `npm audit fix` in #212.

Röd körning: https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/actions/runs/48315537989

### What it can skip:

- The gaps we fixed in `docs/security.md` (plaintext passwords, SQL injection in the search, missing login checks on delete and upload) are logic mistakes in our own code. A scanner of known vulnerabilities cannot see those. They were found by tests and review.
- ZAP is a passive scan and does not attack the app.
- Findings below `high` (for example the moderate `qs` and `express`) pass.

## Alternativet vi valde bort

Only `npm audit` would block a merge, and Trivy and ZAP would run nightly without blocking. A team could choose this, because it makes PRs faster and a nightly report is enough to see problems. We did not choose it because a vulnerable dependency or image would then reach `main` before anyone saw it, and `main` is what we tag and deploy.

## Priset

- Time: about 3.5 minutes when green (3m26s on #207), compared with 57 s for Bygg and about 1.5 minutes for Kvalitet. A red run is cheaper, about 1 minute, because `npm audit` fails before the images are built.
- Surprise: it can turn red for a vulnerability nobody on the team caused. On 9 Dec it blocked two PRs that did not touch dependencies, until the lockfile was fixed. In the last 100 CI runs it was red 4 times: one deliberate test and three from that one advisory.
- Upkeep: `.trivyignore` and `.zap/rules.tsv` need a reason for every exception. Two ZAP rules are ignored today.

## Vad som hade fått mig att byta

If most red runs are for findings that cannot be fixed in our repo, or the job time keeps growing, I would keep `npm audit` as a blocker and move Trivy and ZAP to a nightly run.

## Dokumentationen jag läste

Sidan: https://docs.npmjs.com/cli/v11/commands/npm-audit
Also: https://github.com/aquasecurity/trivy-action (README)
Läst: 2026-12-10

### Det som avgjorde:

- `--audit-level`: the npm page defines it as "the minimum level of vulnerability for `npm audit` to exit with a non-zero exit code", and says it "does not filter the report output, it simply changes the command's failure threshold". We use `--audit-level=high`, so moderate findings (`qs`, `express`, `dompurify`) show in the log but do not make the job red.
- `--omit=dev`: "Omitted dependency types are skipped when generating the report." So development-only tools such as `vitest` are not scanned, because they are not shipped to users.
- Trivy: `exit-code` defaults to `0`, so Trivy only reports. We set `exit-code: "1"` so a finding fails the job. `ignore-unfixed` is described as "Ignore unpatched/unfixed vulnerabilities". We set it to `true` so the job does not go red for something we cannot fix yet.
  Det den inte svarade på: the npm page does not say that the advisory list changes over time, so it does not warn that the same lockfile can pass one day and fail the next. We learned that from the run on 9 Dec, when a new `mongodb` advisory made the job red with no change in our code. The Trivy README also does not say how long its cached vulnerability database stays valid before it is downloaded again.

## Underskrift

Negar, 2026-12-11
