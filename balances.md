# Balances

This endpoint returns the `Balances` with information (when available) of their converted balance into a designated fiat. The entries are sorted by their fiat balance value.

The `fiat_code` can be selected from any of the values returned by the supported fiat endpoint. Please see the `PATH` section for details. The entries are sorted alphabetically, with the exception of `USD` and `EUR` being placed in the top of the list in that order.

The total balance in the designated fiat is also part of the response.

## Path

- `/v1/safes/<safe_address>/balances/<fiat>?<trusted>&<exclude_spam>` returns the balance for every supported ERC20 token for a `<safe_address>`, as well as the aggregated fiat total in the fiat currency requested with `<fiat>` . Sorted by fiat balance.

- `/v1/balances/supported-fiat-codes` : returns the supported fiat codes to be included int the `<fiat>` segment of the balance endpoint. Sorted alphabetically.

## Query parameters

- `<trusted>` : A token is defined as trusted by our core service process when adding them. Default value is `false`
- `<exclude_spam>`: A token is defined as spam by our core service process when adding them. Default value is `true`

## Models

```rust
#[serde(rename_all = "camelCase")]
pub struct Balance {
    pub token_info: TokenInfo,
    pub balance: String,
    pub fiat_balance: String,
    pub fiat_conversion: String,
}

#[serde(rename_all = "camelCase")]
pub struct Balances {
    pub fiat_total: String,
    pub items: Vec<Balance>,
}
#[serde(rename_all = "camelCase")]
pub struct TokenInfo {
    #[serde(rename = "type")]
    pub token_type: TokenType,
    pub address: String,
    pub decimals: u64,
    pub symbol: String,
    pub name: String,
    pub logo_uri: Option<String>,
}
#[serde(rename_all = "SCREAMING_SNAKE_CASE")]
pub enum TokenType {
    Erc721,
    Erc20,
    Ether,
    #[serde(other)]
    Unknown,
}
```

## JSON

<details>
<summary>Full response</summary>

```json
{
  "fiatTotal": "6332.425499999999",
  "items": [
    {
      "tokenInfo": {
        "type": "ETHER",
        "address": "0x0000000000000000000000000000000000000000",
        "decimals": 18,
        "symbol": "ETH",
        "name": "Ether",
        "logoUri": null
      },
      "balance": "1658236899999999960",
      "fiatBalance": "4607.2952",
      "fiatConversion": "2778.43"
    },
    {
      "tokenInfo": {
        "type": "ERC20",
        "address": "0x5592EC0cfb4dbc12D3aB100b257153436a1f0FEa",
        "decimals": 18,
        "symbol": "DAI",
        "name": "Dai",
        "logoUri": "https://gnosis-safe-token-logos.s3.amazonaws.com/0x5592EC0cfb4dbc12D3aB100b257153436a1f0FEa.png"
      },
      "balance": "107000000000000000000",
      "fiatBalance": "890.0923",
      "fiatConversion": "8.3186"
    },
    {
      "tokenInfo": {
        "type": "ERC20",
        "address": "0xc778417E063141139Fce010982780140Aa0cD5Ab",
        "decimals": 18,
        "symbol": "WETH",
        "name": "Wrapped Ether",
        "logoUri": "https://gnosis-safe-token-logos.s3.amazonaws.com/0xc778417E063141139Fce010982780140Aa0cD5Ab.png"
      },
      "balance": "300543100000000000",
      "fiatBalance": "835.038",
      "fiatConversion": "2778.43"
    }
  ]
}
```
</details>

<details>
<summary>Single balance entry</summary>

```json
{
      "tokenInfo": {
        "type": "ERC20",
        "address": "0x5592EC0cfb4dbc12D3aB100b257153436a1f0FEa",
        "decimals": 18,
        "symbol": "DAI",
        "name": "Dai",
        "logoUri": "https://gnosis-safe-token-logos.s3.amazonaws.com/0x5592EC0cfb4dbc12D3aB100b257153436a1f0FEa.png"
      },
      "balance": "107000000000000000000",
      "fiatBalance": "890.0923",
      "fiatConversion": "8.3186"
    }
```
</details>