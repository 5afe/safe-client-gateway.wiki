# Balances

This endpoint returns the `Balances` with information (when available) of their converted balance into a designated fiat. The entries are sorted by their fiat balance value.

The `fiat_code` can be selected from any of the values returned by the supported fiat endpoint. Please see the `PATH` section for details. The entries are sorted alphabetically, with the exception of `USD` and `EUR` being placed in the top of the list in that order.

The total balance in the designated fiat is also part of the response.

## Path

`/v1/safes/<safe_address>/balances/<fiat>?<trusted>&<exclude_spam>` returns the balance for every supported ERC20 token for a `<safe_address>`, as well as the aggregated fiat total in the fiat currency requested with `<fiat>` . Sorted by fiat balance.

`/v1/balances/supported-fiat-codes` : returns the supported fiat codes to be included int the `<fiat>` segment of the balance endpoint. Sorted alphabetically.

## Query parameters

`<trusted>` : A token is defined as trusted by our core service process when adding them. Default value is `false`
`<exclude_spam>`: A token is defined as spam by our core service process when adding them. Default value is `true`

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

