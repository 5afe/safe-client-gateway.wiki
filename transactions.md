# Transactions

As presented by the endpoints in this service, we are taking in the types returned by the [transaction service](https://github.com/gnosis/safe-transaction-service-example), which to this data are `Multisig`, `Module` and `Ethereum` transaction types.

The types served by the gate way are `Transfer`, `SettingsChange` and `Custom`. Additionally, we treat the `Creation` transaction as one additional type, as it is meant to be group with the rest of the items in the same UI component in the apps.

* [Summary List](https://github.com/gnosis/safe-client-gateway/wiki/transaction_summary_list)
* [Details](https://github.com/gnosis/safe-client-gateway/wiki/transaction_details)
* [Confirmation](https://github.com/gnosis/safe-client-gateway/wiki/transactions_confirmation)
* [Queued](https://github.com/gnosis/safe-client-gateway/wiki/transactions_queued)
* [History](https://github.com/gnosis/safe-client-gateway/wiki/transactions_history)
