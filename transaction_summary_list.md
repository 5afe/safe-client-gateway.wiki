# Transaction summary list

The transaction summary endpoint provides a paginated list of summary items. It maps `Multisig`, `Module` and `Ethereum` transactions into `Transfer`, `SettingsChange` and `Custom` types. 

Additionally, this endpoints adds at the end of the last page of data a 4th type `Creation` transaction, with the values of the parameters at the moment of the safe creation.

## Path

`/safes/<safe_address>/transactions`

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
<summary>TransactionInfo (Transfer, SettingsChange, Custom)</summary>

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
```
</details>

<details>
<summary>TransactionInfo::Creation</sumamry>

```rust
pub struct Creation {
    pub creator: String,
    pub transaction_hash: String,
    pub master_copy: Option<String>,
    pub factory: Option<String>,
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

## JSON

### Example: Paginated Transaction Summaries

### Example: Creation Transaction
