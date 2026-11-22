# Configuration

Everything comes from the environment. The app auto-loads `./.env`
at startup; real environment variables win over the file. The
repository's `.env.example` carries the same table in comment
form. This page covers the settings every install touches and the
ones that change behavior first, then the complete table.

## Required

| Variable | Purpose |
| --- | --- |
| `EVE_CLIENT_ID` | EVE SSO application client ID |
| `EVE_CLIENT_SECRET` | EVE SSO application client secret |
| `EVE_CALLBACK_URL` | OAuth2 redirect URI; must match the callback registered at developers.eveonline.com character for character |
| `DATABASE_URL` | PostgreSQL connection URL (the setup script generates one for server installs) |

## Common

| Variable | Default | Purpose |
| --- | --- | --- |
| `ADDR` | `:8080` | HTTP listen address; use `127.0.0.1:8080` behind a reverse proxy |
| `TOKEN_ENCRYPTION_KEY` | unset | Encrypts the EVE tokens stored in the database (see [Security](Security)) |
| `ESI_CONTACT` | unset | How CCP can reach the operator; sent in the User-Agent of every ESI request, as CCP asks |
| `LOG_LEVEL` | `info` | Least severe log line written: `debug`, `info`, `warn`, or `error` |
| `LOG_FORMAT` | `text` | `text`, or `json` for one object per line |
| `EVE_SDE_BASE_URL` | Fuzzwork's dump | Base URL of the SDE CSV dump the importer downloads |

## Who can sign up

Out of the box, anyone who can reach the site and sign in with EVE
gets an account. To limit an instance, list EVE IDs in `.env` (any
mix, comma separated):

```sh
EVE_ALLOWED_CHARACTER_IDS=90000001,90000002
EVE_ALLOWED_CORPORATION_IDS=98000001
EVE_ALLOWED_ALLIANCE_IDS=99000001
```

A new account then needs a character that is listed itself, or
whose corporation or alliance is. Characters in
`EVE_ADMIN_CHARACTER_IDS` are always allowed. Someone who already
has an account can still link more characters, including alts
outside the lists, and accounts created before the lists were set
keep working. A list that cannot be read (a typo, a stray
separator) stops the app at startup rather than silently allowing
everyone.

`EVE_ADMIN_CHARACTER_IDS` names the accounts that may open the
Admin and Sync pages: comma-separated EVE character IDs, where any
character linked to an account makes the whole account an admin's.

## Choosing what to link

Signing in, or linking another character, opens a short chooser
instead of asking EVE for every permission at once:

1. **What do you want to do?** Activity cards (track my pilots,
   trade the market, build and produce, run my corporation, fit
   and plan ships, a bit of everything). Each feature declares
   which kinds of play it serves and what it needs.
2. **The reveal.** Before anything is sent to EVE, the page lists
   the features that will be turned on, each with the permissions
   it uses in plain words, and how many permissions EVE will ask
   for. Features can be unticked; one another feature needs stays,
   and says why.

The server works the scope list out from the declarations; a link
only ever asks for a subset of the scopes the EVE developer portal
allows. The account remembers its last choice, so the next
character opens on the reveal, preselected. Linking more onto a
character asks for what it already granted too, so a grant never
narrows. ESI cannot narrow a granted token, so there is no removal
flow: a narrower grant is a fresh link at the narrower set.

## Updates

`EVESYNAPSE_UPDATE_PROVIDER` lists the sources the updater reads
releases from (`github`, `gitlab`, `forgejo`, `mirror`), checked in
the order listed with no source preferred beyond that order. See
[Updating](Updating).

## Optional features

* **Browser push**: `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`,
  `VAPID_SUBJECT` (see [Notifications](Notifications)).
* **Discord**: `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET`,
  `DISCORD_BOT_TOKEN` (see [Discord](Discord)).
* **Trade Ideas**: `MODEL_API_KEY`, or `CLOUDFLARE_ACCOUNT_ID` and
  `CLOUDFLARE_AUTH_TOKEN` as the fallback model.
* **Swarm Cache**: `SHARED_CACHE`, `SHARED_CACHE_SECRET`,
  `SHARED_CACHE_SEEDS` (see [Swarm-Cache](Swarm-Cache)).
* **Intel classifier**: `INTEL_TAGGER` (set `off` to read intel
  without it) and `INTEL_TAGGER_WEIGHTS` for a different model
  file. The classifier is a small model built into the server; it
  runs on the operator's machine and sends nothing anywhere.
* **Android app**: `ANDROID_APP_PACKAGE` and
  `ANDROID_APP_FINGERPRINTS` name the site's Android app (see
  [Notifications](Notifications)).

## Worker sizing

The defaults suit a small instance. Larger ones may meet:
`WORKER_TIERS` (how refresh cadence follows account activity),
`WORKER_FETCHES_PER_CYCLE` and `WORKER_LANES` (how much ESI work a
cycle may do, and how many characters refresh at once), `FORESIGHT`
(warming the data an account is likely to open next, on game
events), and `DB_MAX_CONNS`. The complete table below gives the
ranges and the reasoning for each.

## Complete table

Everything comes from the environment (after `./.env` fills any
gaps; real environment variables win over the file):

| Variable | Required | Default | Purpose |
|----------|----------|---------|---------|
| `EVE_CLIENT_ID` | yes | none | EVE SSO application client ID |
| `EVE_CLIENT_SECRET` | yes | none | EVE SSO application client secret |
| `EVE_CALLBACK_URL` | yes | `http://localhost:8080/auth/callback` | OAuth2 redirect URI; must match the callback registered at developers.eveonline.com character-for-character |
| `EVE_SSO_REVOKE_URL` | no | CCP's endpoint | Token revocation endpoint (RFC 7009); only changed to point the unlink flow's "revoke at EVE" call somewhere else, for example in tests |
| `DATABASE_URL` | yes | `postgres://evesynapse@localhost:5432/evesynapse?sslmode=disable` | PostgreSQL connection URL |
| `ADDR` | no | `:8080` | HTTP listen address |
| `MARKET_API_HOST` | no | none | The market API's own host (for example `api.example.com`): requests for it reach `/api/` only, never the site's pages or sessions. Unset, the API is served on the site's host alone |
| `TOKEN_ENCRYPTION_KEY` | no | none | Encrypts the EVE tokens stored in the database (see [Security](Security)) |
| `TOKEN_KEY_PROVIDER` | no | derived | Where the token key comes from: `env` (the key above; the default when it is set), `http` (fetched from a key service at startup), `oci` (unwrapped by OCI KMS at startup), or `none` (tokens stored unencrypted; the default when no key is set). See [Security](Security) |
| `TOKEN_KEY_WRAPPED`, `TOKEN_KEY_UNWRAP_URL`, `TOKEN_KEY_UNWRAP_CREDENTIAL` | with `http` | none | The wrapped token key, the key service's unwrap endpoint, and the credential the app presents to it (http provider) |
| `TOKEN_KEY_OCI_KEY_ID`, `TOKEN_KEY_OCI_CRYPTO_ENDPOINT` | with `oci` | none | The OCI Vault key that wrapped the token key (in `TOKEN_KEY_WRAPPED`) and the vault's cryptographic endpoint (oci provider) |
| `TOKEN_KEY_OCI_METADATA_URL`, `TOKEN_KEY_OCI_FEDERATION_URL`, `TOKEN_KEY_OCI_SECRETS_URL` | with `oci` | derived from the crypto endpoint | Overrides for the OCI provider: the instance metadata base, the region federation endpoint, and the OCI Secrets service base. Only set to point at a different endpoint, for example in tests |
| `EVE_CLIENT_SECRET_OCI_SECRET_ID`, `DISCORD_CLIENT_SECRET_OCI_SECRET_ID`, `DISCORD_BOT_TOKEN_OCI_SECRET_ID`, `MODEL_API_KEY_OCI_SECRET_ID` | with `oci` | none | The OCI Secrets OCID each working credential is read from at startup instead of sitting in `.env` (oci provider). The plain variable can stay until the fetched value is seen to land, then come out |
| `EVE_CLIENT_SECRET_WRAPPED`, `DISCORD_CLIENT_SECRET_WRAPPED`, `DISCORD_BOT_TOKEN_WRAPPED`, `MODEL_API_KEY_WRAPPED` | with `http` | none | Each working credential wrapped by the key service, unwrapped at startup through the same endpoint as the token key (http provider) |
| `EVE_ADMIN_CHARACTER_IDS` | no | none | Comma-separated EVE character IDs whose accounts may open the Admin and Sync pages. Any character linked to an account makes that whole account an admin's. Empty = nobody. The status belongs to whoever owned the character when it was first seen as an admin: if the character is sold or transferred, its new owner does not get it. To give it to a new owner on purpose, remove the id, restart, add it back and restart |
| `EVE_ALLOWED_CHARACTER_IDS`, `EVE_ALLOWED_CORPORATION_IDS`, `EVE_ALLOWED_ALLIANCE_IDS` | no | none | Limit who may create an account (see "Who can sign up" above). All empty = anyone who can sign in with EVE |
| `EVESYNAPSE_UPDATE_PROVIDER` | no | `github, gitlab, forgejo, mirror` | The sources the updater reads releases from: one or more of `github`, `gitlab`, `forgejo`, `mirror` (the project's static mirror), comma-separated. The updater checks them in the order listed and prefers no source beyond that order: the newest signed release wins, and a tie goes to the earlier-listed source. Unset, it walks the default shown here: the three forges, then the mirror |
| `EVESYNAPSE_UPDATE_PROJECT` | no | `natemsz/evesynapse` | The project (group/project) the updater checks on each forge; `EVESYNAPSE_UPDATE_REPO`, set by older installs, is read as the same project's path |
| `EVESYNAPSE_UPDATE_API_URL` | no | the provider's public API | The API address of the chosen provider the updater lists releases from; set it only for a self-hosted GitLab or a GitHub Enterprise host |
| `EVESYNAPSE_UPDATE_MIRROR_URL` | no | `https://cdn.synap6.io/evesynapse` | The mirror provider's root |
| `EVE_SDE_BASE_URL` | no | Fuzzwork's dump | Base URL of the SDE CSV dump the importer downloads |
| `EVE_FUZZWORK_BASE_URL` | no | `https://market.fuzzwork.co.uk/` | Base URL of Fuzzwork's market aggregate, the fallback price source |
| `ZKILL_API_BASE_URL` | no | `https://zkillboard.com/api/` | Base URL of zKillboard's history API, which pilot activity reads |
| `ESI_CONTACT` | no | none | How CCP can reach whoever runs this instance (an email address, a Discord handle, a character name). Sent in the User-Agent of every ESI request, as CCP asks of third-party apps |
| `STATUS_PAGE_ORIGIN` | no | none | The status page's origin (`https://status.example.com`): the one site whose pages may read `/status.json`, the public summary of how the database, worker, notifications, ESI, market sweeps and push are doing (a state and an age each, nothing more) |
| `LOG_LEVEL` | no | `info` | Least severe kind of log line written: `debug`, `info`, `warn` or `error` (see [Logging](Logging)) |
| `LOG_FORMAT` | no | `text` | `text` for the classic line, `json` for one object per line |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` | no | none | The key pair that turns on browser push notifications (see [Notifications](Notifications)). Make one with `evesynapse -push-keys`. Unset, notifications show in the top bar only |
| `VAPID_SUBJECT` | no | the site's address | A contact address (`mailto:` or `https:`) the browsers' push services may use to reach the operator |
| `ANDROID_APP_PACKAGE`, `ANDROID_APP_FINGERPRINTS` | no | none | Name the site's Android app (see [Notifications](Notifications)): its package, and the SHA-256 fingerprints of the certificates it is signed with, comma separated. Unset, the site names no app |
| `OPS_MANAGER_ROLES` | no | `Director` | The in-game corporation roles whose holders may create, change and cancel ops on the calendar, comma separated and spelled as ESI spells them (`Director,Personnel_Manager`) |
| `NOTIFY_POLL_SECONDS` | no | `30` | How often, in seconds, an open page checks whether its notifications icon has changed, so new notifications show without a reload. `0` turns the checks off; other values are kept between 5 and 3600. Takes effect on restart |
| `WORKER_TIERS` | no | on | How often a character's data is refreshed follows its account: as often as ESI allows for the character someone has open, every 5 minutes (position every 2) for that account's other characters, every 5 to 15 minutes for an account seen in the last day, every 30 minutes (position every 6 hours) for one not seen for a day, and every 2 hours for one not seen for a week that has no browser subscribed to push and no Discord account linked. `off` refreshes everything as often as ESI allows for everyone, which uses up the worker's allowance at around fifteen characters |
| `WORKER_FETCHES_PER_CYCLE` | no | 120 per lane (`480`) | How many ESI fetches the worker's character pass may make in one one-minute cycle, for the whole server (kept between 20 and 2000). Raise it when the Sync page shows the allowance used up and characters put off. One lane gets through about 200 fetches in a minute, so more than about 200 per lane makes a cycle run past its minute |
| `FORESIGHT` | no | on | Warming on game events: when a character docks at a trade hub, an industry job is about to finish, an order is undercut, a skill queue runs out or a war is declared on a corporation, the data the account is likely to open next is fetched ahead. `off` switches it off. The Sync page's "Warmed ahead" table shows what it cost and how often it was right |
| `FORESIGHT_FETCHES_PER_CYCLE` | no | `30` | The most ESI calls a cycle may spend on that (0 to 200), out of what the rest of the cycle leaves of its allowance |
| `SHARED_CACHE` | no | `off` | Sharing public data with other instances (see [Swarm Cache](Swarm-Cache)): `open` (or `on`) shares with every instance holding the secret, `allowlist` also waits for each instance to be approved on the Admin page. Anything else stays off |
| `SHARED_CACHE_SECRET` | no | none | The swarm's membership proof: at least 32 random characters (`openssl rand -hex 32`). Enabling sharing without one refuses to start. Never shown on any page |
| `SHARED_CACHE_SEEDS` | no | none | Bootstrap and fallback directory nodes (comma-separated `https` URLs; `http` only on loopback): the instances a new or lonely one asks for the membership list. Afterwards membership spreads peer to peer |
| `SHARED_CACHE_GOSSIP_HOURS` | no | `18` | How often, in hours, membership is re-gossiped (12 to 168). Takes effect on restart |
| `SHARED_CACHE_WARM` | no | none | Run as a dedicated warming node for these shared kinds (`all`, or a comma list of `corporation_record`, `alliance_record`, `type_name`, `market_history`, `structure_name`): the instance fetches the swarm's misses of them on its own ESI budget, and other instances spend theirs on those kinds only as the last resort. Takes effect on restart |
| `WORKER_LANES` | no | `4` | How many characters the worker refreshes at the same time (1 to 16). Each character is still fetched one request after another, so ESI's per-character rate limits are unaffected; `1` is the worker as it was, one character at a time. More lanes mean more database connections in use at once: with more than 8, raise `DB_MAX_CONNS` to about two and a half per lane (40 for 16 lanes), which still fits PostgreSQL's default of 100. The Sync page's "Fetches a cycle" beside "Characters on average" shows what the characters actually cost, which is what to size this and the allowance by |
| `BATTLE_LOG_READERS` | no | three eighths of the cores, at least two | How many game logs are read at once for battle reports (1 to 32). Logs wait in a queue for a free reader |
| `DB_MAX_CONNS` | no | `20` | How many database connections the app may hold open (5 to 500). The session store keeps a few more of its own (at most 4, or one per CPU core if that is more). Raise it together with PostgreSQL's `max_connections` (100 unless changed), which must stay above the two added together; more than a few dozen is rarely useful on one machine |
| `LOW_RAM_MODE` | no | none | `1` on a low-RAM install: the app keeps no in-memory snapshots or rings, serving search, the pricing stack, recent kills, universe topology, entity directory, system threat heatmap, and fleet overview straight from Postgres instead. Saves roughly 600 to 1,200 MB in total. Takes effect on restart |
| `MARKET_ANON` | no | `off` | The boot default for the anonymous-market switch: while off, anonymous visitors get the market order book from stored sweep data and may queue market history wants. The Admin page flips the live setting at runtime |
| `KILLFEED` | no | on | The public killmail stream the killboard and pilot activity read. `off` turns it off |
| `ASSETS_PATH` | no | none | A host that mirrors the `/static` tree, for example `cdn.example.com`. A bare host gains `https://`, a trailing `/static` is removed, and a value that is not https is ignored with a warning. Wallpapers and landing media load from it, and the built-in default wallpapers take over if it cannot be reached. Unset, the Full wallpaper option is off, every scheme uses the default muted wallpaper, and landing videos show a still image |
| `TRUST_CF_CONNECTING_IP` | no | on | `off` when nothing from Cloudflare sits in front of the app, so a local process cannot choose its own address |
| `BOT_GUARD_ASN_HEADER` | no | none | The request header a Cloudflare rule sets to the visitor's network number. Read only under the same trust as `CF-Connecting-IP` |
| `BOT_GUARD_SETTINGS` | no | none | A JSON file on this server with your own overrides of Ranvia's rules |
| `RANVIA_KEY` | no | none | A site key from the Ranvia dashboard. Ranvia then guards the site against scrapers. Unset, the built-in bot guard runs |
| `RANVIA_URL` | no | `https://ranvia.io` | The Ranvia service address |
| `RANVIA_CACHE_DIR` | no | systemd's cache directory | Where Ranvia keeps its engine between starts |
| `RANVIA_LOG_REFUSALS` | no | off | `1` logs each request Ranvia refuses, checks or slows, on this server |
| `KILL_ARCHIVE_BASE_URL` | no | `https://data.everef.net/killmails` | The archive past kills are restored from. `off` turns it off |
| `GOMEMLIMIT` | no | a quarter of RAM, at least 1 GiB | The Go runtime's soft memory limit |
| `KILLFEED_BASE_URL` | no | `https://r2z2.zkillboard.com/ephemeral/` | Base URL of the killmail stream. Only changed to point it somewhere else, for example in tests |
| `PILOT_BACKFILL` | no | on | The worker filling in a pilot's past activity when it first appears. `off` turns the backfills off |
| `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET` | no | none | A Discord application's id and secret: turns on "Connect Discord" (see [Discord](Discord)) |
| `DISCORD_BOT_TOKEN` | no | none | That application's bot: lets it be added to Discord servers, where it gives roles and sends messages. What it does in each server is set on the site by that server's directors, not here |
| `MODEL_API_KEY` | no | none | Turns on the Trade ideas page (Market > Trade ideas) and its optional home module with the hosted model (Meta's Muse Wonder): the worker asks it for trade opportunities in The Forge from the spread scanner's rows, at most twice a day. Keep the key secret |
| `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_AUTH_TOKEN` | no | none | Cloudflare Workers AI credentials: the Trade ideas fallback when no `MODEL_API_KEY` is set, asking the Gemma model instead, on the same twice-a-day cadence. With neither configured, the page shows its empty state. Keep the token secret |
| `INTEL_TAGGER` | no | on | The intel classifier: a small model built into the server that helps the intel reader tell where one pilot's name ends and the next begins. It runs on this machine and sends nothing anywhere. `off` reads intel without it |
| `INTEL_TAGGER_WEIGHTS` | no | the built-in model | A model file to use for the intel classifier instead of the built-in one |
| `RESIDUE_MODEL` | no | on | The intel residue reader: a local model that reads the intel the classifier cannot carry. It runs on this machine and sends nothing anywhere. `off` switches the step off; the classifier keeps working |
| `RESIDUE_MODEL_PATH` | no | none | The residue reader's model file. Unset, it is not installed and the step idles |
| `RESIDUE_MODEL_BIN` | no | `llama-server` | The residue reader's runtime binary |
| `RESIDUE_MODEL_ADDR` | no | `127.0.0.1:18099` | Where the residue reader listens (loopback only) |
| `DEV_LOGIN` | no | none | Dev build only: `1` registers the `/dev-login` route |
