# Transaction Proposal

This endpoint provides a way for submitting transactions of any kind in the format expected by the core services.
See the example `json` to see how to submit a cancellation transaction (you would need to supply a `nonce`, `signature` and `contractTransactionHash` appropriate to the transaction you are submitting)

## Path

`POST /v1/transactions/<safe_address>/propose`

The expected `MultisigTransactionRequest` body for this request, can be found in the sections [models](https://github.com/gnosis/safe-client-gateway/wiki/transactions_confirmation#models)

## Query parameters

No query parameters available for this endpoint.

## Models

<details>
<summary>MultisigTransactionRequest</summary>

```rust
#[serde(rename_all = "camelCase")]
pub struct MultisigTransactionRequest {
    pub to: String,
    pub value: String,
    pub data: Option<String>,
    pub nonce: String,
    pub operation: Operation,
    pub safe_tx_gas: String,
    pub base_gas: String,
    pub gas_price: String,
    pub gas_token: String,
    pub refund_receiver: Option<String>,
    pub safe_tx_hash: String,
    pub sender: String,
    pub signature: String,
    pub origin: Option<String>,
}
```
</details>

## Json

<details>
<summary>Example body of MultisigTransactionRequest for submitting a Cancellation Transaction</summary>

```json
{
  "to": "0xBe8C10Dbf4c6148f9834C56C3331f8191f355552",
  "value": "0",
  "data": "0x",
  "nonce": "39",
  "operation": 0,
  "safeTxGas": "0",
  "baseGas": "0",
  "gasPrice": "0",
  "gasToken": "0x0000000000000000000000000000000000000000",
  "refundReceiver": "0x0000000000000000000000000000000000000000",
  "contractTransactionHash": "61b0acaeae49e74306536c3371cd80bb46aeb5732859b6ffd776ad24e2d57f8e",
  "sender": "0xBe8C10Dbf4c6148f9834C56C3331f8191f355552",
  "signature": "a519dd9aa226a5f6f1816035af85d43d834c3284912574bef0c04aaff1f21004602a5339da424cf53de9aac068f67a3417f3cba40e3049637ae901b6f345b4ac1b"
}
```
</details>
