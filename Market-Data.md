# Market Data

Market Data endpoints are under `bnc market` group command

Jump to:
- [Test Connectivity](#test-connectivity)
- [Check Server Time](#check-server-time)
- [Exchange Information](#exchange-information)
  - [Filter: Get info related to one symbol: BNBUSDT](#get-info-related-to-one-symbol-bnbusdt)
  - [Filter: Get supported order types of BNBUSDT](#get-supported-order-types-of-bnbusdt)  
- [Recent Trade List](#recent-trade-list)
- [Kline/Candlestick Data](#klinecandlestick-data)
- [Current Average Price](#current-average-price)
- [24hr Ticker Price Change Statistics](#24hr-ticker-price-change-statistics)
- [Symbol Price Ticker](#symbol-price-ticker)

## Test Connectivity

[https://binance-docs.github.io/apidocs/spot/en/#test-connectivity](https://binance-docs.github.io/apidocs/spot/en/#test-connectivity)

Test connectivity to the REST API.

### Binance CLI Command

`bnc market test`

### Examples

```shell
$ bnc market test
```

## Check Server Time

[https://binance-docs.github.io/apidocs/spot/en/#check-server-time](https://binance-docs.github.io/apidocs/spot/en/#check-server-time)

Test connectivity to the Rest API and get the current server time.

### Binance CLI Command

`bnc market server_time`

### Examples

```shell
$ bnc market server_time
```

## Exchange Information

[https://binance-docs.github.io/apidocs/spot/en/#exchange-information](https://binance-docs.github.io/apidocs/spot/en/#exchange-information)

Current exchange trading rules and symbol information

### Binance CLI Command

`bnc market exchange_info [options]`

### Options

- `--query`

### Examples

```shell
$ bnc market exchange_info
```

#### Get info related to one symbol: BNBUSDT

```shell
$ bnc market exchange_info --query="symbols[?symbol=='BNBUSDT']"
```

#### Get supported order types of BNBUSDT

```shell
$ bnc market exchange_info --query="symbols[?symbol=='BNBUSDT'].orderTypes"
```

## Recent Trade List

[https://binance-docs.github.io/apidocs/spot/en/#recent-trades-list](https://binance-docs.github.io/apidocs/spot/en/#recent-trades-list)

Get recent trades.

### Binance CLI Command

`bnc market trades [options]`

### Options

- `-sy` or `--symbol`
- `-l` or `--limit`

### Examples

```shell
$ bnc market trades --symbol="LTCBTC"
$ bnc market trades --symbol="LTCBTC" --limit=5
```

```shell
$ bnc market trades -sy "LTCBTC"
$ bnc market trades -sy "LTCBTC" -l 5
```

## Kline/Candlestick Data

[https://binance-docs.github.io/apidocs/spot/en/#kline-candlestick-data](https://binance-docs.github.io/apidocs/spot/en/#kline-candlestick-data)

Kline/candlestick bars for a symbol.

Klines are uniquely identified by their open time.

### Binance CLI Command

`bnc market klines [options]`

### Options

- `-sy` or `--symbol`
- `-i` or `--interval` *(possible values: 1m, 3m, 5m, 15m, 30m, 1h, 2h, 4h, 6h, 8h, 12h, 1d, 3d, 1w, 1M)*
- `-st` or `--start_time`
- `-et` or `--end_time`
- `-l` or `--limit`

#### 🚨 Required options

    -sy --symbol
    -i --interval


### Examples

```shell
$ bnc market klines --symbol="LTCBTC" --interval=1m
$ bnc market klines --symbol="LTCBTC" --interval=1m --start_time=1618670280000 --end_time=1618670579999
$ bnc market klines --symbol="LTCBTC" --interval=1m --limit=1
```

```shell
$ bnc market klines -sy "LTCBTC" -i 1m
$ bnc market klines -sy "LTCBTC" -i 1m -st 1618670280000 -et 1618670579999
$ bnc market klines -sy "LTCBTC" -i 1m -l 1
```

## Current Average Price

[https://binance-docs.github.io/apidocs/spot/en/#current-average-price](https://binance-docs.github.io/apidocs/spot/en/#current-average-price)

Current average price for a symbol.

### Binance CLI Command

`bnc market current_avg_price [options]`

### Options

- `-sy` or `--symbol`

#### 🚨 Required options

    -sy --symbol

### Examples

```shell
$ bnc market current_avg_price --symbol="LTCBTC"
```

```shell
$ bnc market current_avg_price -sy "LTCBTC"
```

## 24hr Ticker Price Change Statistics

[https://binance-docs.github.io/apidocs/spot/en/#24hr-ticker-price-change-statistics](https://binance-docs.github.io/apidocs/spot/en/#24hr-ticker-price-change-statistics)

24-hour rolling window price change statistics. **Careful** when accessing this with no symbol.

### Binance CLI Command

`bnc market ticker_24hr [options]`

### Options

- `-sy` or `--symbol`

### Examples

```shell
$ bnc market ticker_24hr
```

```shell
$ bnc market ticker_24hr --symbol="LTCBTC"
```

```shell
$ bnc market ticker_24hr -sy "LTCBTC"
```

## Symbol Price Ticker

[https://binance-docs.github.io/apidocs/spot/en/#symbol-price-ticker](https://binance-docs.github.io/apidocs/spot/en/#symbol-price-ticker)

Latest price for a symbol or symbols.

**Weight:**

- 1 for a single symbol.
- **2** when the symbol parameter is omitted.

### Binance CLI Command

`bnc market ticker_price [options]`

### Options

- `-sy` or `--symbol`

### Examples

```shell
$ bnc market ticker_price
```

```shell
$ bnc market ticker_price --symbol="LTCBTC"
```

```shell
$ bnc market ticker_price -sy "LTCBTC"
```