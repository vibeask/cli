# VibeAsk CLI

> Vibe code. Ask humans.

`vibeask` is the command-line client for VibeAsk (https://vibeask.io). A game
developer, or the coding agent working for them, uses it to ask players
about screens, clips, or a playable build of a game, read what people picked,
said, and why, and take the prompt built from those answers into the next
change. The CLI talks
only to the VibeAsk HTTP API.

## On vibeask.io for now

- Answers come only from people: each question is answered by players who
  signed up to rate games, and a person at VibeAsk checks the material before
  any player is asked and each answer before it counts. No AI read is
  included for now, and the Result says how many people answered.
- Four kinds of question: A/B (two screens or clips; each person picks one
  and says why), Q/A (one screen; each person types a short answer), Comment
  (one clip; each person says or types what they think while they watch it),
  and Play (your public itch.io game page; each person plays in their browser
  and says what they think). Screens are PNG, JPEG, or WebP; clips are MP4 or
  WebM.
- Spending stays within what a person approved: each price (Quote) is
  approved on the web by a person on your Team, or at once by the Team's
  monthly spending limit, which an Owner or billing admin sets. The limit
  approves a price only when it fits what is left this month, the Team has
  enough to spend, and everyone the question asks can take it now. The CLI
  never approves, charges, or raises a limit.

## Install

With Homebrew on macOS or Linux:

```bash
brew install vibeask/tap/vibeask
```

## Download and verify

Releases are published at https://github.com/vibeask/cli/releases. Each
release carries six archives (macOS, Linux and Windows, each on amd64 and
arm64), `SHA256SUMS` with its signature `SHA256SUMS.sig`, the SPDX 2.3 bill of
materials `SBOM.spdx.json`, and the build provenance `PROVENANCE.intoto.json`
with its signature `PROVENANCE.intoto.json.sig`.

`INSTALL.md` gives the exact steps: check the signature with OpenSSH, check
the archive against `SHA256SUMS`, then put `vibeask` on your `PATH`. The
release public key is published twice, on separate hosts:
https://vibeask.io/cli/allowed_signers.txt and `allowed_signers` in the
release repository.

## First commands

```bash
vibeask --version
vibeask doctor --json            # checks https://vibeask.io (or the origin you set) and the sign-in
vibeask auth login               # one-use browser code; the token goes to the OS keychain
vibeask skills install <host> --user
```

## Safety model

- The CLI uses the VibeAsk HTTP API only.
- API origin precedence is `--api-url` → `VIBEASK_API_URL` → the OS-native
  non-secret `vibeask/config.json` → the release build's default
  `https://vibeask.io`; credentials are forbidden in that file. Another origin
  (a local stack or a test deployment) comes only from the first three.
  `vibeask version --json` names the build's `default_api_origin`.
- `auth login` uses a one-use browser code plus PKCE, never prints the token,
  and saves it only to macOS Keychain, Linux Secret Service, or Windows
  Credential Manager. There is no plaintext fallback.
- Signing in the CLI is not a Human Approval, and the CLI never creates one:
  `study start` uses an Approval ID that a person created on the web, or the
  Team's monthly spending limit.
- Human answers and AI output stay separate. On vibeask.io no AI read is
  included for now; where a server offers one, it is an add-on a person allows
  on one question, shown apart from people's answers and never added to them.
- `--read-only` blocks writes before any network call.
- `skills install` and `skills uninstall` require an explicit `--user` or
  `--project` scope, copy only the bundled Markdown, and refuse to overwrite
  or remove different content.

## How releases are built

The source code of the CLI is not published. Each release is built from one
commit of the VibeAsk source with Go, `CGO_ENABLED=0`, `-trimpath`,
`-buildvcs=false` and `-ldflags "-s -w"`, twice, and is prepared only when
the two builds are byte-identical. The archives carry the binary, the
bundled Agent Skill, the JSON Schema and OpenAPI contracts, and these
documents; no source code. `PROVENANCE.intoto.json` (an in-toto Statement v1
with a SLSA Provenance v1 predicate) names each archive, `SHA256SUMS` and
`SBOM.spdx.json` by SHA-256 and records the version, the Go version, the
build flags and the source commit. It is signed with the same release key as
`SHA256SUMS`. The "Source code" downloads that GitHub adds to each release
contain only the documents of the release repository.

## Versions

The CLI version (`vibeask --version`) is separate from the VibeAsk server
version that `vibeask doctor` reports. A published version is never rebuilt
or replaced; a fix ships as a new version. When the server is newer than the
CLI, commands fail with `incompatible_api` and name
https://vibeask.io/docs/cli for the current release.

## Upgrade and uninstall

Upgrade: `brew upgrade vibeask` with Homebrew; otherwise download and
verify the new archive as in `INSTALL.md` and replace the `vibeask` binary.
Then run `vibeask skills install <host> --user` again to refresh the
installed Skill.

Uninstall: `vibeask skills uninstall <host> --user` removes the installed
Skill copies; then `brew uninstall vibeask`, or delete the `vibeask` binary.

## License and terms

The `vibeask` software is licensed under the Apache License 2.0 (`LICENSE`);
third-party notices are in `NOTICE`. Use of the VibeAsk service, including
through this CLI, is governed by the Builder terms at
https://vibeask.io/terms. The source code is not published, and the release
repository takes no code contributions or issues. Contact: the address at
https://vibeask.io/contact, which also takes security reports sent
privately; the security policy is `SECURITY.md` inside each release
archive.
