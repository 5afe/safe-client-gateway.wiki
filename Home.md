# Welcome to the safe-client-gateway wiki!

This is some provisional documentation kept for as long as we don't have the capacity to use swagger properly

## Endpoints
### Transaction summary list endpoint

Provides a paginated list of transactions' summaries.

- `/v1/safes/{safe_address}/transactions`

_Optional query param:_ `next` (apps will receive pages with the links generated; they should simply request with the url provided in the `Page` object)

#### Models
```rust
pub struct Page<T> {
    pub next: Option<String>,
    pub previous: Option<String>,
    pub results: Vec<T>,
}

pub struct TransactionSummary {
    pub id: String,
    pub timestamp: i64,
    pub tx_status: TransactionStatus,
    pub tx_info: TransactionInfo, // Polymorphic: Transfer, SettingsChange, Custom, Creation
    pub execution_info: Option<ExecutionInfo>,
}

pub struct ExecutionInfo {
    pub nonce: u64,
    pub confirmations_required: u64,
    pub confirmations_submitted: u64,
}

pub enum TransactionInfo {
    Transfer(Transfer),
    SettingsChange(SettingsChange),
    Custom(Custom),
    Creation(Creation),
    Unknown,
}

pub struct Transfer {
    pub sender: String,
    pub recipient: String,
    pub direction: TransferDirection,
    pub transfer_info: TransferInfo, // Polymorphic: Erc20, Erc721, Ether
}

pub struct SettingsChange {
    pub data_decoded: DataDecoded
}

pub struct Custom {
    pub to: String,
    pub data_size: String,
    pub value: String,
}

pub struct Creation {
    pub creator: String,
    pub transaction_hash: String,
    pub master_copy: Option<String>,
    pub factory: Option<String>,
}
```

### Transaction details
Provides transactions details a given `transaction_id`
- `/v1/transactions/{transaction_id}`

#### Models: 

```rust
pub struct TransactionDetails {
    pub executed_at: Option<i64>,
    pub tx_status: TransactionStatus,
    pub tx_info: TransactionInfo, // see above
    pub tx_data: Option<TransactionData>,
    pub detailed_execution_info: Option<DetailedExecutionInfo>, // Polymorphic: Multisig, Module
    pub tx_hash: Option<String>,
}

pub struct TransactionData {
    pub hex_data: Option<String>,
    pub data_decoded: Option<DataDecoded>, // matches the structure of the Transaction service API
    pub to: String,
    pub value: Option<String>,
    pub operation: Operation,
}

pub struct ModuleExecutionDetails {
    pub address: String,
}

pub struct MultisigExecutionDetails {
    pub submitted_at: i64,
    pub nonce: u64,
    pub safe_tx_hash: String,
    pub signers: Vec<String>,
    pub confirmations_required: u64,
    pub confirmations: Vec<MultisigConfirmation>,
}

pub struct MultisigConfirmation {
    pub signer: String,
    pub signature: Option<String>,
}
```

### About

Provides information regarding this service.
- `/about`

#### Model
```rust
pub struct About {
    pub transaction_service_base_url: String, // base URL string used for backend requests
    pub name: String, // crate name
    pub version: String, // env variable VERSION, defaults to crate version
    pub build_number: Option<String>, // TBD, probably commit count of master
}
```