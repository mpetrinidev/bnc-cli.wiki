# Credentials

Manage credentials to authenticate requests for Binance API.

Jump to:
- [Add credentials](#add-credentials)
- [Remove credentials](#remove-credentials)
- [Show credentials](#show-credentials)

## Add credentials

Add Binance CLI's credentials (api_key and secret) to start using Binance CLI

### Binance CLI Command

`bnc credentials add [options]`

### Options

- `-ak` or `--api_key`
- `-s` or `--secret`

### Examples

```shell
$ bnc credentials add -ak "YOUR_API_KEY" -s "YOUR_SECRET_KEY"
```

```shell
$ bnc credentials add --api_key="YOUR_API_KEY" --secret="YOUR_SECRET_KEY"
```

## Remove credentials

Remove Binance CLI's credentials (api_key and secret).

**WARNING:** You cannot use Binance CLI again until you add new credentials.

### Binance CLI Command

`bnc credentials remove`

### Examples

```shell
$ bnc credentials remove
```

## Show credentials

Show Binance CLI's credentials

### Binance CLI Command

`bnc credentials show`

### Examples

```shell
$ bnc credentials show
```