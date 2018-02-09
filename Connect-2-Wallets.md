# Connect 2 Wallets
This process explains how 2 wallets are creating a connection.
1. `Wallet A` creates a new `DID` with `Did.createAndStoreMyDid`
2. `Wallet A` creates a `ConnectionRequest`, which is a `HashMap` with keys: `did` and `nonce`.
    1. `did` is the newly created `DID`.
    2. `nonce` is a cryptographically ensured random number.
3. `Wallet A` sends a connection request to the Indy Ledger.
    1. Request contains the `DID` and `Verification Key` of the newly created `DID`
    2. Request is built with `Legder.buildNymRequest`.
    3. Request is signed and submitted with `Legder.signAndSubmitRequest`
4. `Wallet A` sends the `ConnectionRequest` to `Wallet B` *off-chain*.

***

1. `Wallet B` receives the `ConnectionRequest` (aka. `ConnectionRequest-Received`) from `Wallet A` *off-chain*. 
2. This `ConnectionRequest` contains:
    1. The `DID` newly created by `Wallet A`
    2. The `Verification Key` created by `Wallet A` 
    3. The `Nonce` created by `Wallet A`
3. `Wallet B` creates a new `DID` with `Did.createAndStoreMyDid`
4. `Wallet B` retrieves the `ConnectionRequest-Ledger` with the given `DID` from the Indy Legder.
5. `Wallet B` retrieves the `Verification Key` from the `ConnectionRequest-Ledger`.
6. `Wallet B` creates a `ConnectionResponse`, which is a ` HashMap` with keys: `did`, `verkey`, and `nonce`.
    1. `did` is the `DID` of `Wallet A`.
    2. `verkey` is the `Verification Key` received from `ConnectionRequest-Received` **NOT** from the `ConnectionRequest-Ledger`
    3. `nonce` is the `Nonce` retrieved from the `ConnectionRequest-Ledger`
7. `Wallet B` sends the `ConnectionResponse` to `Wallet A` using `Crypto.anonCrypt`
8. `Wallet B` receives a `EncryptedResponse` as return value from the last step.
9. `Wallet B` decrypts the `EncryptedResponse` using `Crypto.anonDecrypt`
10. `Wallet B` checks that the `Nonce` in `EncryptedResponse` is equal to `Nonce` in `ConnectionRequest-Received`
11. If yes, `Wallet B` sends a connection response with
    1. The `Verification Key` received from `ConnectionRequest-Received`
    2. The `DID` newly created by `Wallet B`
    3. The `Verification Key` newly created by `Wallet B`
    4. The `EncryptedResponse` received as return value. 