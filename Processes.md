This page describes general processes like wallet creation, onboarding, schema creation and requesting, are described.

## Onboarding
Onboarding describes creating a connection between 2 Wallets. The flow is as follows:
1. `Wallet A` creates a new DID with `indy.sdk.did.Did.createAndStoreMyDid`
2. `Wallet A` creates a Connection Request, which is a HashMap with keys: `did` and `nonce`.