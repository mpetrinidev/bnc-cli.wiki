# Spot Account/Trade

Spot Account/Trade endpoints are under `bnc spot` group command.

Jump to:
- [New order](#new-order)

# New order

[https://binance-docs.github.io/apidocs/spot/en/#new-order-trade](https://binance-docs.github.io/apidocs/spot/en/#new-order-trade)

Different types of orders are under `bnc spot new_order` group command.

Jump to:

- [Limit Order](#limit-order)

## Limit order

Send in a new limit order

### Binance CLI Command

`bnc spot new_order limit`

### Options

- `-sy` or `--symbol`
- `-si` or `--side`
- `-tif` or `--time_in_force`
- `-q` or `--quantity`
- `-qoq` or `--quote_order_qty`
- `-p` or `--price`
- `-ncoid` or `--new_client_order_id`
- `-sp` or `--stop_price`
- `-iq` or `--iceberg_qty`
- `-rw` or `--recv_window`
- `-nort` or `--new_order_resp_type`

> 🚨 required options:
> 
> - -sy  --symbol
> 
> - -si --side
> 
> - -tif --time_in_force
> 
> - -q --quantity
> 
> - -p --price


### Examples

```shell
$ bnc spot new_order limit --symbol="LTCBTC" --side="BUY" --time_in_force="GTC" --quantity=1 --price=0.0033

$ bnc spot new_order limit -sy "LTCBTC" -si "BUY" -tif "GTC" -q 1 -p 0.0033
```
