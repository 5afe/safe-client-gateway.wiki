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
