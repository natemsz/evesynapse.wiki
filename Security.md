# Security

## Sign-in and passkeys

Sign-in is EVE SSO. On top of it, EveSynapse runs its own second
factor: a security key or passkey (WebAuthn), independent of the
EVE account's own two-factor settings. Any account can enroll
one. An account with admin access must, and is held at enrollment
after sign-in until its first key and its recovery codes are set
up. Recovery codes are issued at enrollment; there is no in-page
recovery path.

## Token encryption

Each linked character's EVE access and refresh tokens are stored
in the database. A refresh token is a standing credential, so
anyone holding a copy of the database could read that character's
data and use the write scopes the app requests (sending mail,
saving fittings).

Set `TOKEN_ENCRYPTION_KEY` to any random value of at least 32
characters and both tokens are stored encrypted (AES-256-GCM),
each bound to its character and column:

```sh
openssl rand -hex 32    # put the output in .env as TOKEN_ENCRYPTION_KEY=...
```

The setup script generates a key for new installs. Add the line
and restart, and tokens already stored are encrypted in place at
that start.

Two things to know before switching it on:

* **Keep the key.** It lives in `.env`, not in the database, so
  back the two up together. If the key is changed or removed, the
  app refuses to start rather than run with tokens it cannot
  read; the error explains how to clear the stored tokens if the
  key is truly lost, after which every character signs in once
  more.
* **Do not go back to a build from before token encryption.** It
  would present the encrypted values to CCP as tokens, be refused,
  and mark every character as needing a fresh sign-in.

Tokens sealed by earlier builds (`enc:v1:`, a single SHA-256 of
the key) still open, and the first start of a newer build
re-seals them as `enc:v2:` (a proper key derivation, HKDF); a
build from before that change cannot read `enc:v2:` values, so
take a database backup before upgrading if you might roll back.

Without a key, tokens are stored unencrypted and the app logs a
warning at startup.

## Keeping the key off the machine

The key in `.env` protects the tokens against a stolen copy of
the database, but it sits on the same machine, so a copy of the
machine's files (database and `.env` together) opens everything.
For any instance reachable from the web, the stronger arrangement
is a key service: the key is wrapped by a KMS, and the app
fetches it, unwrapped, at startup and keeps it in memory only.

```sh
TOKEN_KEY_PROVIDER=http
TOKEN_KEY_WRAPPED=...            # the key, wrapped by the key service
TOKEN_KEY_UNWRAP_URL=...         # its unwrap endpoint
TOKEN_KEY_UNWRAP_CREDENTIAL=...  # the credential the app presents
```

`TOKEN_KEY_PROVIDER` is `env` (the `TOKEN_ENCRYPTION_KEY` above;
the default when it is set), `http`, `oci`, or `none` (no key).
Any HTTPS endpoint speaking the two-call protocol (unwrap:
`POST {"wrapped": ...}` returns `{"secret": ...}`; wrap:
`POST {"secret": ...}` returns `{"wrapped": ...}`) can serve,
so nothing ties this to one vendor's KMS. A complete reference
service ships as a Cloudflare Worker you deploy to your own
account, free, in a few minutes:
[natemsz/cloudflare-kms](https://github.com/natemsz/cloudflare-kms).

On Oracle Cloud there is a second shape, `TOKEN_KEY_PROVIDER=oci`:
the key is wrapped by a master key in an OCI Vault (create it
with HSM protection, so the key cannot be exported) and unwrapped
at startup by a KMS Decrypt call authenticated by the instance's
own identity, an instance principal. Nothing cloud-shaped is
stored on the machine at all: no credential, no key, only the
ciphertext and the key's address. OCI authorizes the call
through IAM: put the instance in a dynamic group (its matching
rule is `instance.id = '<the instance OCID>'`) and give that
group this policy statement: `Allow dynamic-group <group> to use
keys in tenancy`. Keep it in that plain form: a statement
narrowed with a `where target.key.id = ...` condition looks
tighter but is not honored on the vault's cryptographic
endpoint, calls against it are refused, and scoping by
compartment only helps if the key itself (not just its vault)
lives in that compartment. Set:

```sh
TOKEN_KEY_PROVIDER=oci
TOKEN_KEY_WRAPPED=...              # the key, wrapped by the vault key
TOKEN_KEY_OCI_KEY_ID=...           # the vault key's OCID
TOKEN_KEY_OCI_CRYPTO_ENDPOINT=...  # the vault's cryptographic endpoint
```

Produce `TOKEN_KEY_WRAPPED` once, on the instance, while
`TOKEN_ENCRYPTION_KEY` is still set: `evesynapse
-wrap-token-key` prints it (the wrap itself is an
instance-principal call, so it only works there). Then remove
`TOKEN_ENCRYPTION_KEY` and restart.

With either provider the app starts and serves at once; the
unwrap is retried in the background until it succeeds, and until
then stored tokens report their key missing while everything
else, the public pages included, keeps working. A fetched key
is only used after it has been shown to open the stored tokens.
Losing the key service's wrapping key is the same as losing
`TOKEN_ENCRYPTION_KEY`: the stored tokens cannot be recovered
and every character signs in once more, so back the key
service's configuration up with the rest.

The four working credentials (`EVE_CLIENT_SECRET`,
`DISCORD_CLIENT_SECRET`, `DISCORD_BOT_TOKEN`, `MODEL_API_KEY`)
can come off the machine the same way. With the `oci` provider,
put each in OCI Secrets (in the same vault; the dynamic group
needs a `read secret-bundles` policy statement alongside the
key one) and name its OCID in `<name>_OCI_SECRET_ID`: the app
reads it at startup with the instance's identity and holds it
in memory only. With the `http` provider, wrap each once with
the key service's wrap call and store the ciphertext in
`<name>_WRAPPED`; it is unwrapped through the same endpoint as
the token key. Each credential moves independently: while a
fetch is still to land, the plain value (when one is set)
serves, so add the external source, watch the startup log name
the credential as loaded, and then take the plain value out. A
feature whose credential has not landed yet stays off and
recovers when it does. `SHARED_CACHE_SECRET` is the deliberate
exception: it stays in `.env`, because it is a proof shared
with other swarm operators by design, and moving it would buy
nothing.

### Moving an existing install to a key service

An install already running on `TOKEN_ENCRYPTION_KEY` moves over
without touching the stored tokens: the key itself never
changes, only how it is delivered:

1. Back `.env` up.
2. Wrap the current key. With `oci`, run `evesynapse
   -wrap-token-key` on the instance (with the `oci` settings
   above in place; the command prints only the ciphertext).
   With `http`, post the key to your key service's wrap
   endpoint once.
3. Put the complete set into `.env` together: the provider, the
   wrapped blob, and that provider's settings, while keeping
   `TOKEN_ENCRYPTION_KEY` for the moment. Never leave a
   half-written provider in `.env` across a restart: an app
   that is told to use a provider whose settings are incomplete
   refuses to start, by design.
4. Restart. The log shows `token encryption key loaded via the
   <provider> provider; stored tokens are unlocked`.
5. Remove `TOKEN_ENCRYPTION_KEY` from `.env` and restart again;
   the same line must appear. The plaintext key now exists
   nowhere on the machine.
6. Rollback at any point: restore the backed-up `.env` and
   restart.

## Backups

Back the database up with `pg_dump`, and restore with `psql`:

```sh
pg_dump evesynapse > evesynapse-$(date +%F).sql
psql evesynapse < evesynapse-2026-10-05.sql   # into a fresh database
```

The generated SQL file plus `/opt/evesynapse/.env` is a complete
backup of an install.
