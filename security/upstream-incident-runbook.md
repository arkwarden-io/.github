# Upstream incident review

How we handle a security advisory or incident in the toolchain our products and our customers run: Terraform, OpenTofu, the providers, and the services and libraries around them.

The [Upstream advisories](../.github/workflows/upstream-advisories.yml) workflow checks HashiCorp's security bulletins, the OpenTofu and Terraform repository advisories and the GitHub Advisory Database every day. It opens one issue per new advisory, labelled `upstream-advisory`. An advisory reported anywhere else (a vendor email, a news report, a customer) gets an issue opened by hand with the same label.

## 1. Triage within one working day

Whoever is on duty answers three questions on the issue:

- **Our products:** does a released ArkWarden product depend on the affected component or version, or run it?
- **Our build and release path:** do our CI, our release workflows or our hosted services use it?
- **Our customers:** does it change what customers should run, pin or check, even if our own code is unaffected?

If all three answers are no, close the issue with the reasoning. Otherwise continue.

## 2. Record a decision

Add a comment to the issue, starting with `Decision:`, that says:

- what is affected, and how we know;
- what we do (section 3), and in which repositories;
- who owns each action;
- the condition for lifting any hold (section 4).

The issue stays open until every action is done and any hold is lifted.

## 3. Actions

Pick what fits; most incidents need one or two.

- **Pin:** pin our CI and release workflows to the last version released before the incident: exact versions, checksums or commit SHAs.
- **Hold:** stop automated updates for the component (a Dependabot `ignore` entry naming the versions, or the product's release-age hold) so no affected version is proposed or installed.
- **Rotate:** rotate any credential the affected component could have read.
- **Detect:** add or update a finding in the scanners so customers' repositories show the risky pattern.
- **Ship a fix:** follow the repository's `EMERGENCY-RELEASE.md`.

## 4. Lifting a hold

Lift a pin or hold only when all of these are true, and record it on the issue:

- the vendor has published a fixed release, or has confirmed which releases are safe;
- that release is past our normal update cooldown, or has been reviewed by hand;
- its signatures, checksums or provenance verify against the vendor's published keys.

## 5. Tell customers

When the answer to "our customers" was yes, publish an advisory in the [Trust Center](https://arkwarden.io/trust-center/advisories/hashicorp-ci-breach) the same week. It says what happened, whether ArkWarden is affected, what customers should pin, rotate or check, and what we changed. Link it from the issue and from the [advisories index](advisories.md).
