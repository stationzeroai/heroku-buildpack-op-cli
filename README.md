# heroku-buildpack-op-cli

Heroku buildpack that installs the [1Password CLI](https://developer.1password.com/docs/cli/) (`op`) for use with Service Accounts.

## Usage

Add the buildpack (before your app buildpack):

    heroku buildpacks:add --index 1 https://github.com/stationzeroai/heroku-buildpack-op-cli

Set your service account token:

    heroku config:set OP_SERVICE_ACCOUNT_TOKEN=<your-token>

### Verified version

This buildpack installs 1Password CLI 2.43.0 for Linux amd64. It checks
the SHA-256 of the download and verifies the binary before installation,
including when it is reused from the build cache.

Leave `OP_CLI_VERSION` unset or set it to `2.43.0`. Builds with another
value fail so that every installed version has verified checksums.

To update the CLI, download the exact Linux amd64 archive from 1Password.
Verify the included `op.sig` against the binary using the
[official 1Password signing key](https://www.1password.dev/cli/verify).
Update the version and both SHA-256 values in `bin/compile`, and update
the version documented here.

## Verify

    heroku run op --version
