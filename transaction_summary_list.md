# Transaction summary list

The transaction summary endpoint provides a paginated list of summary items. It maps `Multisig`, `Module` and `Ethereum` transactions into `Transfer`, `SettingsChange` and `Custom` types. 

Additionally, this endpoints adds at the end of the last page of data a 4th type `Creation` transaction, with the values of the parameters at the moment of the safe creation.

## Path

`/v1/safes/<safe_address>/transactions`

## Query parameters

This should not be handled by the clients, as the paginated data contains both links to `previous` and `next` built for clients to consume directly.

## Models

<details>
    <summary>Page</summary>
    
```rust
pub struct Page<T> {
    pub next: Option<String>,
    pub previous: Option<String>,
    pub results: Vec<T>,
}
```
</details>

<details>
    <summary>TransactionSummary</summary>

```rust
pub struct TransactionSummary {
    pub id: String,
    pub timestamp: i64,
    pub tx_status: TransactionStatus,
    pub tx_info: TransactionInfo, // Polymorphic: Transfer, SettingsChange, Custom, Creation
    pub execution_info: Option<ExecutionInfo>,
    pub safe_app_info: Option<SafeAppInfo>
}
```
</details>

<details>
<summary>TransactionStatus</summary>

```rust
pub enum TransactionStatus {
    AwaitingConfirmations,
    AwaitingExecution,
    Cancelled,
    Failed,
    Success,
}
```
</details>

<details>
<summary>ExecutionInfo</summary>

```rust
pub struct ExecutionInfo {
    pub nonce: u64,
    pub confirmations_required: u64,
    pub confirmations_submitted: u64,
}
```
</details>

<details>
<summary>TransactionInfo (Transfer, SettingsChange, Custom, Creation)</summary>

```rust
pub enum TransactionInfo {
    Transfer(Transfer),
    SettingsChange(SettingsChange),
    Custom(Custom),
    Creation(Creation),
    Unknown,
}

pub struct Transfer {
    pub sender: String,
    pub sender_info: Option<AddressInfo>,
    pub recipient: String,
    pub recipient_info: Option<AddressInfo>,
    pub direction: TransferDirection,
    pub transfer_info: TransferInfo, // Polymorphic: Erc20, Erc721, Ether
}

pub struct SettingsChange {
    pub data_decoded: DataDecoded,
    pub settings_info: Option<SettingsInfo>
}

pub struct Custom {
    pub to: String,
    pub data_size: String,
    pub value: String,
    pub method_name: Option<String>,
    pub action_count: Option<usize>,
    pub to_info: Option<AddressInfo>,
    pub is_cancellation: bool,
}

pub struct Creation {
 pub creator: String,
    pub creator_info: Option<AddressInfo>,
    pub transaction_hash: String,
    pub implementation: Option<String>,
    pub implementation_info: Option<AddressInfo>,
    pub factory: Option<String>,
    pub factory_info: Option<AddressInfo>,
}
```
</details>

<details>
<summary>TransferInfo (ERC20, ERC721, Ether)</summary>

```rust
pub enum TransferInfo {
    Erc20(Erc20Transfer),
    Erc721(Erc721Transfer),
    Ether(EtherTransfer),
}

pub struct Erc20Transfer {
    pub token_address: String,
    pub token_name: Option<String>,
    pub token_symbol: Option<String>,
    pub logo_uri: Option<String>,
    pub decimals: Option<u64>,
    pub value: String,
}

pub struct Erc721Transfer {
    pub token_address: String,
    pub token_id: String,
    pub token_name: Option<String>,
    pub token_symbol: Option<String>,
    pub logo_uri: Option<String>,
}

pub struct EtherTransfer {
    pub value: String,
}
```
</details>


<details>
<summary>SettingsInfo</summary>

```rust
pub enum SettingsInfo {
    SetFallbackHandler {
        handler: String,
        handler_info: Option<AddressInfo>,
    },
    AddOwner {
        owner: String,
        owner_info: Option<AddressInfo>,
        threshold: u64,
    },
    RemoveOwner {
        owner: String,
        owner_info: Option<AddressInfo>,
        threshold: u64,
    },
    SwapOwner {
        old_owner: String,
        old_owner_info: Option<AddressInfo>,
        new_owner: String,
        new_owner_info: Option<AddressInfo>,
    },
    ChangeThreshold { threshold: u64 },
    ChangeImplementation {
        implementation: String,
        implementation_info: Option<AddressInfo>,
    },
    EnableModule {
        module: String,
        module_info: Option<AddressInfo>,
    },
    DisableModule {
        module: String,
        module_info: Option<AddressInfo>,
    },
}
```
</details>

<details>
<summary>SafeAppInfo</summary>

```rust
pub struct SafeAppInfo {
    pub name: String,
    pub url: String,
    pub logo_url: String,
}
```
</details>

## JSON

### Example: Paginated Transaction Summaries
<details>
<summary>Sample 1: pagination and Multisig Transactions mapped to SettingsChange and Custom</summary>

```json
{
  "next": "http://localhost:8000/v1/safes/0x1230B3d59858296A31053C1b8562Ecf89A2f888b/transactions?next=limit%3D20%26offset%3D20",
  "previous": null,
  "results": [
    {
      "id": "multisig_0x0ef685fb7984d7314c1368497e1b0c73016066bec41f966d32f18354b88fbd46",
      "timestamp": 1596792600322,
      "txStatus": "AWAITING_CONFIRMATIONS",
      "txInfo": {
        "type": "SettingsChange",
        "dataDecoded": {
          "method": "changeThreshold",
          "parameters": [
            {
              "name": "_threshold",
              "type": "uint256",
              "value": "2"
            }
          ]
        }
      },
      "executionInfo": {
        "nonce": 180,
        "confirmationsRequired": 3,
        "confirmationsSubmitted": 1
      }
    },
    {
      "id": "multisig_0xe1da4ef7552069404077a1c2d1c007629b263ed614fbeea426572c7dfe8a5771",
      "timestamp": 1596791774000,
      "txStatus": "SUCCESS",
      "txInfo": {
        "type": "Custom",
        "to": "0xB522a9f781924eD250A11C54105E51840B138AdD",
        "dataSize": "548",
        "value": "0"
      },
      "executionInfo": {
        "nonce": 179,
        "confirmationsRequired": 3,
        "confirmationsSubmitted": 3
      }
    },
//...
  ]
}
```
</details>

<details>
<summary>Sample 2: Mapping Ethereum Transaction to Transfer</summary>

```json
//...
    {
      "id": "ethereum_0x1230B3d59858296A31053C1b8562Ecf89A2f888b_6953673_0x1d90bdba3cd41f91",
      "timestamp": 1596460694000,
      "txStatus": "SUCCESS",
      "txInfo": {
        "type": "Transfer",
        "sender": "0x938bae50a210b80EA233112800Cd5Bc2e7644300",
        "recipient": "0x1230B3d59858296A31053C1b8562Ecf89A2f888b",
        "direction": "INCOMING",
        "transferInfo": {
          "type": "ERC20",
          "tokenAddress": "0xc778417E063141139Fce010982780140Aa0cD5Ab",
          "tokenName": "Wrapped Ether",
          "tokenSymbol": "WETH",
          "logoUri": "https://gnosis-safe-token-logos.s3.amazonaws.com/0xc778417E063141139Fce010982780140Aa0cD5Ab.png",
          "decimals": 18,
          "value": "50000000000000"
        }
      },
      "executionInfo": null
    },
    {
      "id": "ethereum_0x1230B3d59858296A31053C1b8562Ecf89A2f888b_6953665_0x7decf385a08ac07a",
      "timestamp": 1596460574000,
      "txStatus": "SUCCESS",
      "txInfo": {
        "type": "Transfer",
        "sender": "0x938bae50a210b80EA233112800Cd5Bc2e7644300",
        "recipient": "0x1230B3d59858296A31053C1b8562Ecf89A2f888b",
        "direction": "INCOMING",
        "transferInfo": {
          "type": "ERC20",
          "tokenAddress": "0xc778417E063141139Fce010982780140Aa0cD5Ab",
          "tokenName": "Wrapped Ether",
          "tokenSymbol": "WETH",
          "logoUri": "https://gnosis-safe-token-logos.s3.amazonaws.com/0xc778417E063141139Fce010982780140Aa0cD5Ab.png",
          "decimals": 18,
          "value": "500000000000000"
        }
      },
      "executionInfo": null
    },
//...
```
</details>

### Example: Creation Transaction

<details>
<summary>Sample 1</summary>

```json
{ 
//...
    "results": [
//...
        {
        "id": "creation_0x1230B3d59858296A31053C1b8562Ecf89A2f888b",
        "timestamp": 1591631390000,
        "txStatus": "SUCCESS",
        "txInfo": {
            "type": "Creation",
            "creator": "0xF2CeA96575d6b10f51d9aF3b10e3e4E5738aa6bd",
            "transactionHash": "0xea4e3d32d5fe40d486a9d8bd9e426a9ec22c979829f4016c70382d7148ffebf0",
            "masterCopy": "0x34CfAC646f301356fAa8B21e94227e3583Fe3F5F",
            "factory": "0x76E2cFc1F5Fa8F6a5b3fC4c8F4788F0116861F9B"
        },
        "executionInfo": null
        }
  ]
}
```
</details>
