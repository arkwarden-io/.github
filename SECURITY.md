# Security policy

This is the default security policy for every public `arkwarden-io` repository that doesn't have its own `SECURITY.md`. A repository's own policy takes precedence over this one.

## Supported versions

Only the latest release of a product gets security fixes: a fix comes in a new release, not as a patch to an older one. Prereleases and builds from `main` aren't supported. Upgrade to the latest release before reporting, if you can.

## Reporting a vulnerability

Please report vulnerabilities privately, and don't open a public issue. Open the repository the problem is in, go to its **Security** tab and choose **Report a vulnerability** (GitHub private vulnerability reporting). If the repository doesn't offer it, email <security@arkwarden.io>.

Include the affected product and version or commit, how to reproduce the issue, and its impact.

## What happens next

- **Acknowledgement** within 5 working days.
- **Assessment** within 10 working days of that: whether it is a vulnerability, how severe, and what a fix involves. You hear the outcome either way.
- **A fix** in a new release, aimed at within 90 days of the report, sooner for a severe one. You're kept up to date until it ships.
- **Disclosure**: a GitHub security advisory, with a CVE where one applies, once the fix is released. You can agree a different date with us. Reporters are credited in the advisory unless they ask not to be.

## Scope

In scope: a vulnerability in code or configuration that an `arkwarden-io` repository publishes, such as a secret reaching generated output or logs, a permission template that grants more than it says, or a release artifact whose signature, checksum or provenance is wrong.

Not in scope: vulnerabilities in Terraform, OpenTofu, the cloud providers or the clouds themselves (report those to their maintainers), and what a configuration does once you apply it.
