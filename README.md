# ArkWarden community health files

These are the organisation's default community health files. GitHub applies them
to every public `arkwarden-io` repository that does not have its own copy.

| File | What it is |
| --- | --- |
| [`profile/README.md`](profile/README.md) | The organisation profile shown on [github.com/arkwarden-io](https://github.com/arkwarden-io). |
| [`SECURITY.md`](SECURITY.md) | How to report a vulnerability, and what happens next. |
| [`SUPPORT.md`](SUPPORT.md) | Where to ask for help. |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to contribute. |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | The Contributor Covenant 2.1. |
| [`PULL_REQUEST_TEMPLATE.md`](PULL_REQUEST_TEMPLATE.md) | The pull request description. |
| [`.github/ISSUE_TEMPLATE`](.github/ISSUE_TEMPLATE) | The bug report and feature request forms, each asking which product, the version, and what happened or what you would like. Blank issues are off. |

A repository's own copy of any of these takes precedence over the default. The
[Uptime workflow](.github/workflows/uptime.yml) checks the public endpoints listed
in the `UPTIME_URLS` variable every 15 minutes and opens an issue when one stops
answering. It checks the model proxy too, at the address in the `UPTIME_PROXY_URL` secret, and names it
only "the proxy". The run fails if `UPTIME_URLS` is unset, and a weekly job re-enables the
workflow so GitHub does not disable the schedule after 60 days without repository
activity.

The [Scheduled runs workflow](.github/workflows/scheduled-runs.yml) checks once a day that
the scheduled workflows of the public repositories pass, and opens an issue labelled
`scheduled-run` for each one whose last run failed. The issue closes when it passes again.
