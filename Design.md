# Commit Database

Commit Database is an optional cache layer on top of the blockchains for speeding up the access of Commits. Instead of retrieving the Commits on chain directly, we provide a default Commit Database. You can also create your own by following the interface below.

## Numbers Commit Database

Base URLs
1. Mainnet: `https://node.numbersprotocol.io/api/1.1/wf`
2. Testnet: `https://node.numbersprotocol.io/version-test/api/1.1/wf`

Endpoints
1. `commitdb_update`
    1. Request Commit Database to synchronize the Commits of the given Asset CID.
1. `commitdb_amount`
    1. Get the current Commit amount of the given Asset CID in the Commit Database.
1. `commitdb`
    1. Write on chain Commits into the Commit Database. Only the Commit Database has the permission to call it.