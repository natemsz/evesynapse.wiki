# Updating

## How releases are published

Builds are published automatically. When a push to `main` passes
the blocking CI checks and `internal/app/version.txt` names a
version with no release yet, the release is published on the
project's Forgejo, GitHub, and GitLab. A release has eight files:
six builds (Linux, Windows and macOS, each for ARM64 and AMD64),
`setup.sh`, and one signed `latest.json` holding the version and
every build's SHA-256 checksum. Each published release is then mirrored
to the project's static mirror (a Cloudflare R2 bucket served
from `https://cdn.synap6.io`): the version's files under
`evesynapse/v<version>/`, the channel's binaries under
`evesynapse/latest/` (or `latest-dev/`), and the
channel's signed `latest.json` and per-platform manifests last; the mirror job needs the `R2_ACCOUNT_ID`,
`R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY` and `R2_BUCKET` CI/CD
variables, and skips without them. That mirror is also the
archive of versions: every published version's files are kept
under <https://cdn.synap6.io/evesynapse/>, one folder
per version (`evesynapse/v<version>/`, for example
`evesynapse/v0.7.2.1/`).

A release is one edit: `internal/app/version.txt`. Nothing else in
the repository repeats the version, and the tests read it from
that file, so there are no version numbers in tests to keep in
step. Versions are four plain
numbers, `stable.major.feature.fix`: a fix or a small addition
bumps the last number, a feature the third, a major version the
second. The first number stays 0 until there is a feature-complete
stable release. A development build adds a suffix (`0.4.2.0-dev`).
Releases up to `0.4.01.003` padded the last two parts with zeros.
The updater reads every part as a number and compares part by
part, so the padding makes no difference to it: `0.4.01.003` is
0.4.1.3, and installs on it update to `0.4.1.4`. A test fails if
`version.txt` is ever set to something those installs would take
for an older version.

## Updating a running install

```sh
sudo /opt/evesynapse/evesynapse -update          # right build for this machine
sudo /opt/evesynapse/evesynapse -update -arm64   # ARM build explicitly
sudo /opt/evesynapse/evesynapse -update -amd64   # Intel/AMD build (-x86, -x64 also work)
```

The updater first checks the latest release's signature and
refuses a release that is not signed with the project's release
key. Then it compares versions. If they are the same, it says so
and stops. If the release is newer, it downloads the build,
verifies it against the checksum in the signed manifest, checks it
is built for the right kind of computer, swaps it into place,
restarts the running server onto it, and reports the new version.

The updater reads releases from the sources
`EVESYNAPSE_UPDATE_PROVIDER` lists, in the order listed: no source
is preferred beyond that order. The newest signed release across
the sources wins, a tie goes to the earlier-listed source, and the
signed release file and the build both come from that one
source's release, verified by the same signatures and checksums
whichever source serves them. An update run reads out each source
it checks and the version it found there, then the download:

```
github    https://api.github.com/repos/natemsz/evesynapse          v0.7.0.10
gitlab    https://gitlab.com/api/v4/projects/natemsz%2Fevesynapse  v0.7.0.10
forgejo   https://natems.dev/api/v1/repos/EveSynapse/evesynapse    v0.7.0.10
mirror    https://cdn.synap6.io/evesynapse                v0.7.0.10
A new version is available: v0.7.0.10.
Signature verified: nate@evesynapse.app / natemsz, SHA256:...

Total download size: 54.0 MiB
Get: evesynapse-amd64 from github [54.0 MiB]
```

With the setting unset, the updater checks github, gitlab, forgejo
and mirror, in that order.

There is also a manual form that installs a specific build, from
an address with the checksum published for it, or from a local
file. The manual form checks what you give it and no signature: it
is your own word for that build.

```sh
sudo /opt/evesynapse/evesynapse -update <url> <sha256>
sudo /opt/evesynapse/evesynapse -update <file> [sha256]
```

## Development builds

Builds from the `evesynapse-dev` branch carry a version ending in
`-dev` and are published as prereleases, which a plain `-update`
never installs. To follow them on a test box:

```sh
sudo /opt/evesynapse/evesynapse -update -dev
```

A plain `-update` from a development build goes back to the latest
release once that release's number catches up.

## Release signing

Every release is signed, and the updater installs nothing that is
not.

* **What is signed.** `latest.json`: the version and the SHA-256 of
  the build for each platform, with the signature in the same file.
  Because the checksums are inside what is signed, the signature
  covers every byte of every build. Older releases use
  `latest-<platform>.json` with a `.sig` beside it, and the updater
  still reads them.
* **With what.** An Ed25519 key. Its private half exists only as
  the project's `RELEASE_SIGNING_KEY` CI secret, which the release
  job signs with. Its public half is
  `internal/releasesig/trusted_keys.pem`, compiled into every
  build.
* **What the updater does with it.** It fetches `latest.json`,
  checks the signature against the keys it was built with, and only
  then reads the version and checksums. A release that is
  unsigned, signed with another key, or changed after signing is
  refused and nothing is downloaded. An older release offered
  again is still genuinely signed, and is turned down by the
  version comparison instead.
* **What it proves, and what it does not.** That the release was
  published by this repository's release job. Someone who can
  replace the files of a release, but cannot run that job with the
  key, can no longer get a build installed. It is no protection
  against someone who controls the repository itself, since they
  control what the job signs.

To check a release by hand with `jq` and OpenSSL 3:

```sh
jq -r .manifest latest.json | base64 -d > manifest.json
jq -r '.signatures[0]' latest.json | base64 -d > sig.bin
openssl pkeyutl -verify -pubin -inkey internal/releasesig/trusted_keys.pem \
    -rawin -in manifest.json -sigfile sig.bin
jq -r '.sha256.arm64' manifest.json
sha256sum evesynapse-arm64   # must match the line above
```

OpenSSL reads only the first key in `trusted_keys.pem`.

**Making the key.** Once, from the repository root:

```sh
go run ./cmd/releasesign keygen -out ~/evesynapse-release-key.pem
```

It makes the key pair, writes the private half to that file (the
key is never printed), and only when that has worked adds the
public half to `trusted_keys.pem`. Commit that file. The variable
store masks single-line values only, so the key goes in encoded:

```sh
base64 -w0 ~/evesynapse-release-key.pem
```

Paste that one line into the project's CI secrets (on the
mainline's Forgejo: the repository's Settings > Actions >
Secrets) as `RELEASE_SIGNING_KEY`, and keep the file somewhere
offline. `releasesign` reads the key in either form. That copy
is one more place the key can leak from, and without one, losing
the variable means the manual update described under "If the key
is lost".

The release job fails, and publishes nothing, when the variable
is missing or is not the other half of a key in
`trusted_keys.pem`.

**Replacing the key.** An install only trusts the keys of the
build it is running, so the new key has to reach installs in a
release signed with the old one:

1. `go run ./cmd/releasesign keygen -add -out ~/new-release-key.pem`
   adds the new public key beside the old, and writes the new
   private half outside the repository. Commit `trusted_keys.pem`
   and publish a release. It is still signed with the old key,
   and its updater trusts both.
2. Once installs have had time to take that release, switch the
   variable: paste the new private half into `RELEASE_SIGNING_KEY`
   in the project's CI/CD variables, then delete that file or
   move it somewhere offline.
3. Later, delete the old key's block from `trusted_keys.pem`.

An install that skipped the release from step 1 needs the manual
update below. If you kept a copy of the old private half you can
avoid even that: put both keys in the variable for a while (one
PEM block after the other) and every release carries both
signatures, which an install knowing either key accepts. If the
private half may have leaked, replace it the same way without
waiting.

**If the key is lost** (the variable deleted, and no copy kept),
make a new one (delete the old block from `trusted_keys.pem`,
then `keygen` as above) and publish a release. Existing installs
cannot verify it, because the only key they trust is the lost
one. Each needs one manual update, with the address and checksum
from the release page, and updates normally from then on:

```sh
sudo evesynapse -update https://gitlab.com/api/v4/projects/natemsz%2Fevesynapse/packages/generic/evesynapse/v<version>/evesynapse-arm64 <sha256>
```

## Forks

By default the updater checks the mainline project's releases. To
have it check your fork instead, set `EVESYNAPSE_UPDATE_PROJECT`
in `/opt/evesynapse/.env` (the setup script writes it for you
when you install from a fork):

```sh
EVESYNAPSE_UPDATE_PROJECT=yourname/evesynapse
```
The pipelines are already in the repository: the mainline
publishes through the Forgejo release workflow
(`.forgejo/workflows/release.yml`), and `.gitlab-ci.yml` carries
the same release contract for a GitLab-hosted fork: your pushes
get tested, built, and released the same way, with the fork's
own `RELEASE_SIGNING_KEY` variable (see Release signing above).

A fork signs its releases with its own key. In the fork, delete
the mainline key's block from
`internal/releasesig/trusted_keys.pem`, run the `keygen` command
under Release signing above, and commit the file; until the fork
has a key its release job fails rather than publish unsigned
builds. It follows that the setting above only moves an install
that is already running a build of the fork: a mainline build
refuses the fork's releases, since they are not signed with the
key it trusts. Install the fork's build first (its setup script
does that), and it updates from the fork from then on.
