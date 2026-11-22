# Swarm Cache

Self-hosted instances can share public ESI data with each other (market
history, type names, corporation and alliance records,
and player structure names) so the whole swarm asks ESI for
each record once instead of once per instance. Nothing private
ever leaves the instance: no character data, no tokens, no
accounts. The design is section 3 of [How EveSynapse
syncs](https://synap6.io/how-evesynapse-syncs/).

It is off unless `SHARED_CACHE` says `open` (or `on`) or
`allowlist` (see [Configuration](Configuration)). `open` shares with every
instance holding the secret; `allowlist` additionally waits for
each instance to be approved on the Admin page. New instances find
the swarm through the `SHARED_CACHE_SEEDS` directory nodes,
then membership spreads peer to peer about once a day
(`SHARED_CACHE_GOSSIP_HOURS`). Every round ends with one
heartbeat per configured seed, so the directory keeps a fresh
record of each instance; every instance also accepts those
heartbeats itself (`POST /swarm/seed/register`), so any
instance works as a seed for the rest.

Fetch capacity is spent swarm-first. A dedicated warming node
(`SHARED_CACHE_WARM`) says which kinds it warms
(`GET /swarm/warms`) and takes the pull requests it cannot answer
as demand: the key joins its own queue and its worker fetches it
on its own ESI budget. An instance that a dedicated node covers
leaves a miss of that kind to the swarm for 15 minutes before
spending its own call, so its budget is the last resort; a kind
no dedicated node covers is fetched as before. Pages never wait
on any of this: a miss renders its not-yet-known state and fills
in when the record lands.

Trust is cryptographic and reputational. Every shared entry is
signed by the instance that fetched it (Ed25519); the signature
and shape are verified before anything is stored. Verification
against ESI is sampled, not exhaustive: new signers are checked
every time, then the check rate falls with trust (half at half
trust, five percent near the top), drawn unpredictably per
entry.

A failed check counts against its signer with weight
that doubles per consecutive failure, and five in a row excludes
on velocity alone; old bad marks fade a little every gossip
round, and passing checks rebuild trust, so a fixed peer earns
its way back and the operator's re-admit is the way home. Ten
checks under half trust excludes the signer on its own. Every
applied entry records the peer that served it, the instance
that signed it and the signed fetch time; when a signer is
excluded, the worker takes back what it supplied that this
instance has not fetched for itself since, and fetches it from
ESI instead. The
urgent drain asks peers before spending ESI, and a key with a
fresh staged entry skips its refetch while the spot decision
lands.

The operator can always add an
instance by address, approve, exclude, re-admit, or remove one
on the Admin page. The first key seen for an instance is the
one kept: a later sighting under another key is refused and
marked on that instance's row, and an address moves only when
the instance itself says so under its pinned key. Removing an
instance is the only way its key changes (the next sighting
pins the new one). Every member signs its own address with
its own key and the time it signed; that tuple travels through
every member list, relayed unchanged, so an address is always
its owner's word, and of two tuples the later-issued wins.

A seed is a member like any other, with its own instance ID and
key, and there can be several. Only peers a pull has lately
staged data from are asked for data; any other peer gets one
probe, then is dialed for membership alone until a gossip round
lets it be probed again. A seed serves its member list (itself plus
every peer it knows) so one address teaches a new
instance the whole swarm. The Sync page's "Swarm Cache" card
shows entries applied, ESI calls saved, spot checks for and
against, and each instance's trust.

The member list itself is private to the swarm. Fetching it
needs the shared secret, and the list is sealed under a key
derived from that secret on top: a response that leaks
anywhere else stays opaque, readable by members alone. Pages
show gossip-learned members under stable aliases
(`adjective.noun.number`) instead of their addresses; only
instances added by hand and the configured seeds show plainly.
