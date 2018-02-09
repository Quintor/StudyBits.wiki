This process explains how 2 wallets are creating a connection.
1. `Wallet A` creates a new `DID` with `Did.createAndStoreMyDid`
1. `Wallet A` creates a `ConnectionRequest`, which is a `HashMap` with keys: `did` and `nonce`.
    1. `did` is the newly created `DID`.
    1. `nonce` is a cryptographically ensured random number.
1. `Wallet A` sends a connection request to the Indy Ledger.
    1. Request contains the `DID` and `Verification Key` of the newly created `DID`
    1. Request is built with `Legder.buildNymRequest`.
    1. Request is signed and submitted with `Legder.signAndSubmitRequest`
1. `Wallet A` sends the `ConnectionRequest` to `Wallet B` *off-chain*.

***

1. `Wallet B` receives the `ConnectionRequest(-Received)` from `Wallet A` *off-chain*. 
1. This `ConnectionRequest-Received` contains the `DID`, `Verification Key`, and `Nonce` created by `Wallet A`.
1. `Wallet B` creates a new `DID` with `Did.createAndStoreMyDid`
1. `Wallet B` retrieves the `ConnectionRequest(-Ledger)` with the `DID` of `ConnectionRequest-Received` from the Indy Legder.
1. `Wallet B` retrieves the `Verification Key` from the `ConnectionRequest-Ledger`.
1. `Wallet B` creates a `ConnectionResponse`, which is a ` HashMap` with keys: `did`, `verkey`, and `nonce`.
    1. `did` is the `DID` of `Wallet A`.
    1. `verkey` is the `Verification Key` received from `ConnectionRequest-Received` **NOT** from the `ConnectionRequest-Ledger`
    1. `nonce` is the `Nonce` retrieved from the `ConnectionRequest-Ledger`
1. `Wallet B` sends the `ConnectionResponse` to `Wallet A` using `Crypto.anonCrypt`
1. `Wallet B` receives a `EncryptedResponse` as return value from the last step.
1. `Wallet B` decrypts the `EncryptedResponse` using `Crypto.anonDecrypt`
1. `Wallet B` checks that the `Nonce` in `EncryptedResponse` is equal to `Nonce` in `ConnectionRequest-Received`
1. If yes, `Wallet B` sends a connection response with
    1. The `Verification Key` received from `ConnectionRequest-Received`
    1. The `DID` newly created by `Wallet B`
    1. The `Verification Key` newly created by `Wallet B`
    1. The `EncryptedResponse` received as return value. 
1. If no, `Wallet B` doesn't send the connection response.