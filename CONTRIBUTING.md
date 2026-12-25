# Contributing to walletd

## Sending a change

This repository lives on Flokicoin's own git server, `grasp.flokicoin.org`. Pull requests, reviews and
merges happen there; the GitHub copy is a read-only mirror of `main` and takes no pull requests.

1. Install [ngit](https://ngit.dev) and log in with your Nostr key: `ngit login`.
2. Clone: `git clone nostr://npub1lfwkfe3kt60wa3nqeysmwz3t7h7n3p0zpruqd7yzlqf500rnp68qxzkjuj/grasp.flokicoin.org/walletd`
3. Work on a branch named `pr/<what-it-does>`, commit, then open the pull request:
   `git push -u origin pr/<what-it-does>`. The first commit's message becomes its title.
4. Update it after review with `git push`; the maintainers merge it on grasp, and GitHub follows.

Questions go to the Flokicoin community's help channel.

## Building and testing

```sh
go build ./...
go vet ./...
go test ./...
```

These are the same commands CI runs, so run them before opening a pull request.

## Pull requests

- Keep each change focused; split unrelated work into separate pull requests.
- Add a `CHANGELOG.md` entry for anything that changes behaviour, under the
  topmost `## [X.Y.Z]` heading in the matching `### Added` / `### Changed` /
  `### Fixed` subsection. If the last release just shipped and no heading is
  open yet, add one with the version the change warrants.
- Once your pull request has a number, append `(#N)` to the changelog bullets it
  introduces. The release notes are generated from that text, so a bullet
  without its reference loses the link back to the discussion.

## Versioning

There is no `VERSION` file. `CHANGELOG.md` is the only place the version is
recorded, and it is injected into the binary at build time from the git tag via
`main.appVersion`.

A plain `go build` leaves that variable at its default, so a development build
reports a placeholder rather than claiming to be a release.

## How releases are cut

Releases are manual. `.github/workflows/release.yml` is `workflow_dispatch`-only
and does the tagging itself:

```sh
gh workflow run release.yml --repo flokiorg/walletd
```

It resolves the version from the topmost `## [X.Y.Z]` heading in `CHANGELOG.md`
(or from the optional `version` input, given as a bare number with no `v`),
re-runs the CI gate, extracts that changelog section as the release notes, then
creates and pushes the annotated `vX.Y.Z` tag, then publishes the
`walletd` binary with GoReleaser.

Do not create the tag by hand — the workflow creates it, and a manual tag would
collide with the one it makes.
