- best practice for errors in golang chaincode: https://hyperledger-fabric.readthedocs.io/en/release-1.4/error-handling.html
  - [2.0] align `shim.NewLogger` removal [FAB-15366](https://jira.hyperledger.org/browse/FAB-15366)
- [2.0] dependency on fabric-core is now split to 
    ```
      "github.com/hyperledger/fabric-chaincode-go"
      "github.com/hyperledger/fabric-protos-go"
    ```
- `github.com/hyperledger/fabric/core/chaincode/shim/ext/entities` is removed in [FAB-16213](https://jira.hyperledger.org/browse/FAB-16213)
- `lscc.go` depends on fabric core, but it is deprecated and giving way to `_lifecycle`
    ```
    github.com/hyperledger/fabric/core/common/ccprovider
    ```
