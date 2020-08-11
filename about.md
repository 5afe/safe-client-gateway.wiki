# About

The about endpoint provides information of the environmental variables set for the instance of `safe-client-gateway`. This would allow to identify on which commit and version the last deployment happened and to which safe transaction service backend environment the current instance of the gateway is pointing to.

## Path

`/about`


## Query parameters

There are no query parameters for this endpoint

## Models

<details>
<summary>About</summary>

```rust
pub struct About {
    pub transaction_service_base_url: String, // base URL string used for backend requests
    pub name: String, // crate name
    pub version: String, // env variable VERSION, defaults to crate version
    pub build_number: Option<String>, // TBD, probably commit count of master
}
```
</details>

## JSON

<details>
<summary>Sample 1</summary>

```json
{
  "transactionServiceBaseUrl": "https://safe-transaction.staging.gnosisdev.com/api/v1",
  "name": "safe-client-gateway",
  "version": "0.2.0-9-g17dcd40",
  "buildNumber": "48"
}
```
</details>
