# Transactions Queued

This endpoint returns all the transactions that are still awaiting execution for a given safe. The list will contain a `Next` marker if there is a transaction matching the nonce of the safe, which means, that it will be the next transaction to be executed, provided there aren't any other transactions proposed utilizing the same nonce. If that were, the case a `ConflictHeader` will be introduced for which the `nonce` field will hold the conflicting value.

Additionally to the `Next` marker, there is also `Queued`. Under this marker, transactions that have a nonce greater than that of the safe are listed. Analogously to the `Next` section of the list, a `ConflictHeader` will be introduced for any group of transactions sharing the same `nonce`.

The structure of the transaction object corresponds to that of a `TransactionSummary` (as presented in [models](https://github.com/gnosis/safe-client-gateway/wiki/transactions_queued#models))

A `TransactionListItem` can be either a `Label` (containing either `Next` or `Queued`), `ConflictHeader` (with the conflicting `nonce`) and a `Transaction`, for which there is a `TransactionSummary` and a `ConflictType` associated. The conflict type can have `HasNext` or `End` value. These values signal to which extent a group of conflicting transactions spans, ending as soon as a `Transaction` type item contains a `ConflictType::End`.

## Path

`GET /v1/safes/<safe_address>/transactions/queued?<page_url>&<timezone_offset>&<trusted>`

The response is a list of `TransactionListItem`, which is a polymorphic struct. Details follow in the models sections. 

## Query parameters

- `<safe_address>` should be the checksummed address of the safe to be observed. 
- `<page_url>` is the desired page of data to be loaded. Values for this parameter can be either `Page.next` or `Page.previous`. **WARNING:** Don't fiddle with the values of these 2 fields.
- `<timezone_offset>`: Currently ignored by the gateway.
- `<trusted>`: forwarded directly to the core services. Only for debugging purposes clients **should not** send it (unless they know what they are doing).

## Models

<details>
<summary>TransactionListItem</summary>

```rust
#[serde(rename_all = "SCREAMING_SNAKE_CASE")]
pub enum TransactionListItem {
    #[serde(rename_all = "camelCase")]
    Transaction {
        transaction: TransactionSummary,
        conflict_type: ConflictType,
    },
    DateLabel {
        timestamp: i64,
    },
    Label {
        label: Label,
    },
    ConflictHeader {
        nonce: u64,
    },
}
```
</details>

<details>
<summary>TransactionSummary</summary> 

```rust
#[derive(Serialize, Debug, PartialEq)]
#[serde(rename_all = "camelCase")]
pub struct TransactionSummary {
    pub id: String,
    pub timestamp: i64,
    pub tx_status: TransactionStatus,
    pub tx_info: TransactionInfo,
    pub execution_info: Option<ExecutionInfo>,
}
```
</details>

For more details: [transaction summary](https://github.com/gnosis/safe-client-gateway/wiki/transaction_summary_list)

## Json

<details>
<summary>Sample 1: Current safe nonce = 399, 2 conflicting transactions in the next section with a single transaction in queue</summary>
Safe:

```json
{
  "address": "0x1230B3d59858296A31053C1b8562Ecf89A2f888b",
  "nonce": 399,
  "threshold": 3,
  "owners": [
    "0x65F8236309e5A99Ff0d129d04E486EBCE20DC7B0",
    "0x8bc9Ab35a2A8b20ad8c23410C61db69F2e5d8164",
    "0xF2CeA96575d6b10f51d9aF3b10e3e4E5738aa6bd"
  ],
  "masterCopy": "0x34CfAC646f301356fAa8B21e94227e3583Fe3F5F",
  "modules": [
    "0xCFbFaC74C26F8647cBDb8c5caf80BB5b32E43134",
    "0x25F73b24B866963B0e560fFF9bbA7908be0263E8",
    "0x10A7EC8D10CD175dC33781fB9Cf3394220Fac78c",
    "0xF5dC3718EEbC5b003F1672A499F2ACBE77Ba790d"
  ],
  "fallbackHandler": "0xd5D82B6aDDc9027B22dCA772Aa68D5d74cdBdF44",
  "version": "1.1.1"
}
```

Transactions:
```json
{
  "next": null,
  "previous": null,
  "results": [
    {
      "type": "LABEL",
      "label": "Next"
    },
    {
      "type": "CONFLICT_HEADER",
      "nonce": 399
    },
    {
      "type": "TRANSACTION",
      "transaction": {
        "id": "multisig_0x1230B3d59858296A31053C1b8562Ecf89A2f888b_0xc89ebae042737c1a1a9926b01ca543d1209350cbddbadf42a6572e655d24f38f",
        "timestamp": 1607692173545,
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
            "value": "30"
          }
        },
        "executionInfo": {
          "nonce": 399,
          "confirmationsRequired": 3,
          "confirmationsSubmitted": 2,
          "missingSigners": [
            "0x8bc9Ab35a2A8b20ad8c23410C61db69F2e5d8164"
          ]
        }
      },
      "conflictType": "HasNext"
    },
    {
      "type": "TRANSACTION",
      "transaction": {
        "id": "multisig_0x1230B3d59858296A31053C1b8562Ecf89A2f888b_0xfebfe4839f65910abb3de6a5e07fccab90a445a411b4759c594a985b0ac9fc95",
        "timestamp": 1607692427426,
        "txStatus": "AWAITING_CONFIRMATIONS",
        "txInfo": {
          "type": "Custom",
          "to": "0x1230B3d59858296A31053C1b8562Ecf89A2f888b",
          "dataSize": "0",
          "value": "0",
          "methodName": null
        },
        "executionInfo": {
          "nonce": 399,
          "confirmationsRequired": 3,
          "confirmationsSubmitted": 1,
          "missingSigners": [
            "0x65F8236309e5A99Ff0d129d04E486EBCE20DC7B0",
            "0xF2CeA96575d6b10f51d9aF3b10e3e4E5738aa6bd"
          ]
        }
      },
      "conflictType": "End"
    },
    {
      "type": "LABEL",
      "label": "Queued"
    },
    {
      "type": "TRANSACTION",
      "transaction": {
        "id": "multisig_0x1230B3d59858296A31053C1b8562Ecf89A2f888b_0x93d9e60706c8685a6f75c813794ec7d4c11f6f802ccbb2d0bd191ac568b3d1ce",
        "timestamp": 1607696810392,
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
        "executionInfo": {
          "nonce": 400,
          "confirmationsRequired": 3,
          "confirmationsSubmitted": 1,
          "missingSigners": [
            "0x8bc9Ab35a2A8b20ad8c23410C61db69F2e5d8164",
            "0xF2CeA96575d6b10f51d9aF3b10e3e4E5738aa6bd"
          ]
        }
      },
      "conflictType": "None"
    }
  ]
}
```
</details>

<details>
<summary>Sample 2: Current safe nonce = 3, 3 conflicting transactions in the next section with 3 transaction in queue where 2 are conflicting</summary>

Safe:
```json
{
  "address": "0x126ab4d9e87b5cba98Ddeb75Df703E83500b6B7f",
  "nonce": 3,
  "threshold": 1,
  "owners": [
    "0x05c85Ab5B09Eb8A55020d72daf6091E04e264af9"
  ],
  "masterCopy": "0x34CfAC646f301356fAa8B21e94227e3583Fe3F5F",
  "modules": [],
  "fallbackHandler": "0xd5D82B6aDDc9027B22dCA772Aa68D5d74cdBdF44",
  "version": "1.1.1"
}
```

Transactions:
```json
{
  "next": null,
  "previous": null,
  "results": [
    {
      "type": "LABEL",
      "label": "Next"
    },
    {
      "type": "CONFLICT_HEADER",
      "nonce": 3
    },
    {
      "type": "TRANSACTION",
      "transaction": {
        "id": "multisig_0x126ab4d9e87b5cba98Ddeb75Df703E83500b6B7f_0x8ec2103ec6d9d298f38e1d5b6e0e3f475a875a103219742b8376ca0fda5b5eb9",
        "timestamp": 1607087027786,
        "txStatus": "AWAITING_CONFIRMATIONS",
        "txInfo": {
          "type": "Transfer",
          "sender": "0x126ab4d9e87b5cba98Ddeb75Df703E83500b6B7f",
          "recipient": "0x05c85Ab5B09Eb8A55020d72daf6091E04e264af9",
          "direction": "OUTGOING",
          "transferInfo": {
            "type": "ETHER",
            "value": "100000"
          }
        },
        "executionInfo": {
          "nonce": 3,
          "confirmationsRequired": 1,
          "confirmationsSubmitted": 0,
          "missingSigners": [
            "0x05c85Ab5B09Eb8A55020d72daf6091E04e264af9"
          ]
        }
      },
      "conflictType": "HasNext"
    },
    {
      "type": "TRANSACTION",
      "transaction": {
        "id": "multisig_0x126ab4d9e87b5cba98Ddeb75Df703E83500b6B7f_0xdfa23b5831bc5530bc7646d372dddd9afd1ef1883d799752a515f27cd4058bf5",
        "timestamp": 1607087028340,
        "txStatus": "AWAITING_CONFIRMATIONS",
        "txInfo": {
          "type": "Custom",
          "to": "0x126ab4d9e87b5cba98Ddeb75Df703E83500b6B7f",
          "dataSize": "0",
          "value": "0",
          "methodName": null
        },
        "executionInfo": {
          "nonce": 3,
          "confirmationsRequired": 1,
          "confirmationsSubmitted": 0,
          "missingSigners": [
            "0x05c85Ab5B09Eb8A55020d72daf6091E04e264af9"
          ]
        }
      },
      "conflictType": "HasNext"
    },
    {
      "type": "TRANSACTION",
      "transaction": {
        "id": "multisig_0x126ab4d9e87b5cba98Ddeb75Df703E83500b6B7f_0x1addcdee38ce15c04ccfead718c23aadcc17b62774b4e6875d9d02231129e67f",
        "timestamp": 1607087028720,
        "txStatus": "AWAITING_CONFIRMATIONS",
        "txInfo": {
          "type": "Transfer",
          "sender": "0x126ab4d9e87b5cba98Ddeb75Df703E83500b6B7f",
          "recipient": "0x126ab4d9e87b5cba98Ddeb75Df703E83500b6B7f",
          "direction": "OUTGOING",
          "transferInfo": {
            "type": "ETHER",
            "value": "12378797979797979792616486748431541"
          }
        },
        "executionInfo": {
          "nonce": 3,
          "confirmationsRequired": 1,
          "confirmationsSubmitted": 0,
          "missingSigners": [
            "0x05c85Ab5B09Eb8A55020d72daf6091E04e264af9"
          ]
        }
      },
      "conflictType": "End"
    },
    {
      "type": "LABEL",
      "label": "Queued"
    },
    {
      "type": "TRANSACTION",
      "transaction": {
        "id": "multisig_0x126ab4d9e87b5cba98Ddeb75Df703E83500b6B7f_0xd720f976fe7dd6692217dedbeec1ca2936d3e677ddf77e3da57b8b8b914dc09d",
        "timestamp": 1607087029022,
        "txStatus": "AWAITING_CONFIRMATIONS",
        "txInfo": {
          "type": "Transfer",
          "sender": "0x126ab4d9e87b5cba98Ddeb75Df703E83500b6B7f",
          "recipient": "0x05c85Ab5B09Eb8A55020d72daf6091E04e264af9",
          "direction": "OUTGOING",
          "transferInfo": {
            "type": "ETHER",
            "value": "12378797979797979792616486748431541"
          }
        },
        "executionInfo": {
          "nonce": 4,
          "confirmationsRequired": 1,
          "confirmationsSubmitted": 0,
          "missingSigners": [
            "0x05c85Ab5B09Eb8A55020d72daf6091E04e264af9"
          ]
        }
      },
      "conflictType": "None"
    },
    {
      "type": "CONFLICT_HEADER",
      "nonce": 5
    },
    {
      "type": "TRANSACTION",
      "transaction": {
        "id": "multisig_0x126ab4d9e87b5cba98Ddeb75Df703E83500b6B7f_0xfd9a8a8b365004ace135fdd75f5870e7c752921d3881235ddaab9a62a4a6f2bb",
        "timestamp": 1607087029273,
        "txStatus": "AWAITING_CONFIRMATIONS",
        "txInfo": {
          "type": "Custom",
          "to": "0x05c85Ab5B09Eb8A55020d72daf6091E04e264af9",
          "dataSize": "0",
          "value": "0",
          "methodName": null
        },
        "executionInfo": {
          "nonce": 5,
          "confirmationsRequired": 1,
          "confirmationsSubmitted": 0,
          "missingSigners": [
            "0x05c85Ab5B09Eb8A55020d72daf6091E04e264af9"
          ]
        }
      },
      "conflictType": "HasNext"
    },
    {
      "type": "TRANSACTION",
      "transaction": {
        "id": "multisig_0x126ab4d9e87b5cba98Ddeb75Df703E83500b6B7f_0x4398414227cebb41d76d8aa471f6cf77f939c7d3dde789b40c8db669447f1457",
        "timestamp": 1607087029544,
        "txStatus": "AWAITING_CONFIRMATIONS",
        "txInfo": {
          "type": "Custom",
          "to": "0x126ab4d9e87b5cba98Ddeb75Df703E83500b6B7f",
          "dataSize": "32",
          "value": "0",
          "methodName": null
        },
        "executionInfo": {
          "nonce": 5,
          "confirmationsRequired": 1,
          "confirmationsSubmitted": 0,
          "missingSigners": [
            "0x05c85Ab5B09Eb8A55020d72daf6091E04e264af9"
          ]
        }
      },
      "conflictType": "End"
    }
  ]
}
```

</details>
