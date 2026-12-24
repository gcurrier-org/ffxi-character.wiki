# Code signing policy

This page is the project's code signing policy, written to meet [SignPath Foundation's conditions for Open Source projects](https://signpath.org/terms.html). The same text is kept in the repository at [`docs/CODE_SIGNING.md`](https://github.com/gcurrier-org/ffxi-character/blob/main/docs/CODE_SIGNING.md).

**Status: releases are currently UNSIGNED.** The project has not yet been accepted by SignPath Foundation. When it is, signed releases will carry a signature with this attribution:

> Free code signing provided by [SignPath.io](https://about.signpath.io/), certificate by
> [SignPath Foundation](https://signpath.org/).

The project is licensed GPL-3.0-only (an OSI-approved licence, with no commercial dual licensing). See [[Licensing]].

## What is signed

Only release artifacts built from this repository are submitted for signing:

- The signed file is `ffxi-character-info.exe`.
- It is built only by the GitHub Actions workflow `.github/workflows/release.yml` on GitHub-hosted `windows-latest` runners. Local or developer builds are not signed.
- Third-party files shipped beside the exe in `_internal\` (for example the Python runtime DLLs) are included in the release package as their publishers provide them and are not signed with this project's certificate.

## Team roles

The team responsible for code signing is the same team that develops and maintains this project and owns this repository. The sole maintainer currently holds all three roles:

- **Authors / Committers** (trusted to modify source in this repository without additional review): [@gcurrier](https://github.com/gcurrier)
- **Reviewers** (review each change proposed by anyone who is not a committer, for example a pull request): [@gcurrier](https://github.com/gcurrier)
- **Approvers** (approve each SignPath signing request for a release): [@gcurrier](https://github.com/gcurrier)

All team members with repository or SignPath access must use multi-factor authentication for both GitHub and SignPath.

## Signing process

`.github/workflows/release.yml` already contains the SignPath GitHub Action (`signpath/github-action-submit-signing-request`). On a `v*` tag it uploads the unsigned exe and submits a signing request only when these are configured:

- GitHub Actions secret `SIGNPATH_API_TOKEN`
- GitHub Actions variables `SIGNPATH_ORGANIZATION_ID`, `SIGNPATH_PROJECT_SLUG`, and `SIGNPATH_SIGNING_POLICY_SLUG`

Those values will be filled in after SignPath Foundation accepts the project. Every signing request requires manual approval by an Approver in SignPath. Binary artifacts are built from source in this repository in a verifiable CI workflow.

Until then, those steps are skipped and the draft release says "UNSIGNED". After signing is set up, the run waits (up to 60 minutes) for the approver to approve the request in SignPath, then checks that the Authenticode signature is Valid before it builds the zip.

## Privacy

This program will not transfer any information to other networked systems unless specifically requested by the user or the person installing or operating it.

The site binds `127.0.0.1` only (the server refuses any other listen address) and makes one kind of outbound request: the campaign bar fetches the public PlayOnline topics feed (an HTTPS GET to `www.playonline.com`, about once an hour, sending no data about you or your characters). Set `campaignTicker` to `false` in `site\server\config.json` and it makes none. The CharacterInfo addon writes local spool files and (since 0.5.0) pushes snapshots and batched log lines only to the local server on loopback (`127.0.0.1:8765` by default; configurable via `ingest_url` and `ingest_enabled`). It never contacts any external host.
