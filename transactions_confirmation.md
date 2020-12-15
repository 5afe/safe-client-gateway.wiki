# Transaction Confirmation

This endpoint provides a way for submitting confirmations for clients making use of the `safe_tx_hash` as part of the path, and the very same `safe_tx_hash` signed by an owner corresponding to the safe from which the transaction is being sent.

If the confirmation is submitted successfully to the core services, then the local cache for that specific transaction is invalidated and the updated transaction details with the confirmation are returned in the request.

## Path
`POST /v1/transactions/<safe_tx_hash>/confirmations`

The expected `ConfirmationRequest` body for this request, as well as the returned `TransactionDetails` structure, can be found in the sections [models](https://github.com/gnosis/safe-client-gateway/wiki/transactions_confirmation#models)

## Query parameters

No query parameters available for this endpoint.

## Models

<details>
<summary>ConfirmationRequest</summary>

```rust
#[serde(rename_all = "camelCase")]
pub struct ConfirmationRequest {
    pub signed_safe_tx_hash: String,
}
```
</details>


<details>
<summary>TransactionDetails</summary>

```rust
#[serde(rename_all = "camelCase")]
pub struct TransactionDetails {
    pub executed_at: Option<i64>,
    pub tx_status: TransactionStatus,
    pub tx_info: TransactionInfo,
    pub tx_data: Option<TransactionData>,
    pub detailed_execution_info: Option<DetailedExecutionInfo>,
    pub tx_hash: Option<String>,
}
```
</details>

## Json

<details>
<summary>Example body of ConfirmationRequest</summary>

```json
{
    "signedSafeTxHash":"your_signed_safe_tx_hash"
}
```
</details>

<details>
<summary>Example of returned TransactionDetails</summary>

```json
{
  "executedAt": null,
  "txStatus": "AWAITING_CONFIRMATIONS",
  "txInfo": {
    "type": "Transfer",
    "sender": "0x1230B3d59858296A31053C1b8562Ecf89A2f888b",
    "recipient": "0xf2565317F3Ae8Ae9EA98E9Fe1e7FADC77F823cbD",
    "direction": "OUTGOING",
    "transferInfo": {
      "type": "ERC20",
      "tokenAddress": "0xD81F7D71ed570D121A1Ef9e3Bc0fc2bd6192De46",
      "tokenName": "BigAmount",
      "tokenSymbol": "BA-T",
      "logoUri": "https://gnosis-safe-token-logos.s3.amazonaws.com/0xD81F7D71ed570D121A1Ef9e3Bc0fc2bd6192De46.png",
      "decimals": 1,
      "value": "20"
    }
  },
  "txData": {
    "hexData": "0xa9059cbb000000000000000000000000f2565317f3ae8ae9ea98e9fe1e7fadc77f823cbd0000000000000000000000000000000000000000000000000000000000000014",
    "dataDecoded": {
      "method": "transfer",
      "parameters": [
        {
          "name": "to",
          "type": "address",
          "value": "0xf2565317F3Ae8Ae9EA98E9Fe1e7FADC77F823cbD"
        },
        {
          "name": "value",
          "type": "uint256",
          "value": "20"
        }
      ]
    },
    "to": "0xD81F7D71ed570D121A1Ef9e3Bc0fc2bd6192De46",
    "value": "0",
    "operation": 0
  },
  "detailedExecutionInfo": {
    "type": "MULTISIG",
    "submittedAt": 1607696810392,
    "nonce": 400,
    "safeTxGas": 26746,
    "baseGas": 0,
    "gasPrice": "0",
    "gasToken": "0x0000000000000000000000000000000000000000",
    "refundReceiver": "0x0000000000000000000000000000000000000000",
    "safeTxHash": "0x93d9e60706c8685a6f75c813794ec7d4c11f6f802ccbb2d0bd191ac568b3d1ce",
    "executor": null,
    "signers": [
      "0x65F8236309e5A99Ff0d129d04E486EBCE20DC7B0",
      "0x8bc9Ab35a2A8b20ad8c23410C61db69F2e5d8164",
      "0xF2CeA96575d6b10f51d9aF3b10e3e4E5738aa6bd"
    ],
    "confirmationsRequired": 3,
    "confirmations": [
      {
        "signer": "0x65F8236309e5A99Ff0d129d04E486EBCE20DC7B0",
        "signature": "0x7b49f0ab41371fff298e223fff1086841e5d7730f1757f100e2f3a061a3685c37f0715265f24943bd9b0b1b95779bf35a5a81d59d61e5214a7dd6ca515259be51c",
        "submittedAt": 1607696810502
      }
    ]
  },
  "txHash": null
}
```
</details>
