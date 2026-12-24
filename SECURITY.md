# Security policy

This is the default security policy for every public `arkwarden-io` repository that doesn't have its own `SECURITY.md`. A repository's own policy takes precedence over this one.

## Supported versions

Only the latest release of a product gets security fixes: a fix comes in a new release, not as a patch to an older one. Prereleases and builds from `main` aren't supported. Upgrade to the latest release before reporting, if you can.

## Reporting a vulnerability

Please report vulnerabilities privately, and don't open a public issue. Open the repository the problem is in, go to its **Security** tab and choose **Report a vulnerability** (GitHub private vulnerability reporting). If the repository doesn't offer it, email <security@arkwarden.io>.

Include the affected product and version or commit, how to reproduce the issue, and its impact.

## What to expect

- **Acknowledgement** within 3 working days.
- **Triage and initial assessment** within 10 working days of the report.
- **Coordinated disclosure**: a fix in a new release and a GitHub security advisory, with a CVE where one
  applies, on a timeline agreed with you. Reporters are credited unless they ask not to be.

Once triaged, we aim to ship a fix within:

| Severity | Target |
| --- | --- |
| Critical: actively exploited, or exploitable without authentication | 7 days |
| High | 30 days |
| Medium | 90 days |
| Low | the next scheduled release |

These are targets from triage, not guarantees; if we are going to miss one, we tell you rather than let the
date pass quietly.

Repositories that publish releases describe how a security fix ships in their own `EMERGENCY-RELEASE.md`. How we review incidents in the tools ArkWarden depends on is in the [upstream incident runbook](security/upstream-incident-runbook.md), and what we have published is in the [advisories index](security/advisories.md).

## Safe harbour

If you make a good-faith effort to follow this policy while researching a vulnerability, we will not
pursue or support legal action against you, and we will work with you to understand and resolve the issue
quickly. Good faith means: only test against your own repositories, installations and cloud accounts, do
not access, modify or retain data that is not yours, give us reasonable time to fix before public
disclosure, and stop as soon as you have enough to write the report. If you are unsure whether something
is in bounds, ask first at <security@arkwarden.io>. Asking is always in bounds.

This is not a bug-bounty programme; we pay no monetary rewards.

## Scope

In scope: a vulnerability in code or configuration that an `arkwarden-io` repository publishes, such as a secret reaching generated output or logs, a permission template that grants more than it says, or a release artifact whose signature, checksum or provenance is wrong.

Not in scope: vulnerabilities in Terraform, OpenTofu, the cloud providers or the clouds themselves (report those to their maintainers), and what a configuration does once you apply it.
