# heroku-buildpack-op-cli

Heroku buildpack that installs the [1Password CLI](https://developer.1password.com/docs/cli/) (`op`) for use with Service Accounts.

## Usage

Add the buildpack (before your app buildpack):

    heroku buildpacks:add --index 1 https://github.com/stationzeroai/heroku-buildpack-op-cli

Set your service account token:

    heroku config:set OP_SERVICE_ACCOUNT_TOKEN=<your-token>

### Version Pinning (optional)

By default, the latest CLI version is installed. To pin a specific version:

    heroku config:set OP_CLI_VERSION=2.30.0

## Verify

    heroku run op --version
