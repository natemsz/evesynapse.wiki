# Command-Line Modes

```sh
evesynapse                          run the web app
evesynapse -version                 print the version and exit
evesynapse -update                  update to the latest release (right build for this machine)
evesynapse -update -arm64           update, fetching the ARM build
evesynapse -update -amd64           update, fetching the Intel/AMD build (-x86, -x64 also work)
evesynapse -update -dev             update to the newest development build
evesynapse -update <url> <sha256>   install a specific build from an address (checksum required)
evesynapse -update <file> [sha256]  install a build from a local file
evesynapse -refresh                 mark all cached data stale (run while the app is stopped)
evesynapse -populate-names          fill in stored corporation and alliance names
evesynapse -seed-demo               create or reset the shared demo account
evesynapse -push-keys               print a new key pair for browser push, as lines for .env
evesynapse -wrap-token-key          wrap the token key with a KMS key and print the result
evesynapse -h                       show this list
```
