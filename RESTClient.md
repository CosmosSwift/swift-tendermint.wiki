# RESTClient

``` swift
public struct RESTClient
```

## Initializers

### `init(url:httpClient:)`

``` swift
public init(url: String, httpClient: HTTPClient)
```

### `init(url:eventLoopGroupProvider:)`

``` swift
public init(url: String, eventLoopGroupProvider: HTTPClient.EventLoopGroupProvider)
```

## Properties

### `client`

``` swift
let client: HTTPClient
```

### `jsonRpcVersion`

``` swift
let jsonRpcVersion = "2.0"
```

### `httpClientType`

``` swift
let httpClientType = "Swift ABCI Http client"
```

### `nextId`

``` swift
var nextId: Int
```

## Methods

### `abciInfo(id:)`

``` swift
public func abciInfo(id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<ABCIInfoResponse>>
```

### `abciQueryMapToData(parameters:id:)`

``` swift
public func abciQueryMapToData<ParameterPayload: Codable, ResponsePayload>(parameters: RequestQuery<ParameterPayload>, id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<ABCIQueryResponse<ResponsePayload>>>
```

### `block(params:id:)`

``` swift
public func block(params: RESTHeightParameters, id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<BlockResponse>>
```

### `blockByHash(params:id:)`

``` swift
public func blockByHash(params: RESTBlockByHashParameters, id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<BlockResponse>>
```

### `blockchainInfo(params:id:)`

``` swift
public func blockchainInfo(params: RESTBlockchainInfoParameters, id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<BlockchainInfoResponse>>
```

### `blockResults(params:id:)`

``` swift
public func blockResults(params: RESTHeightParameters, id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<BlockResultsResponse>>
```

### `broadcastEvidence(params:id:)`

``` swift
public func broadcastEvidence<Evidence: EvidenceProtocol>(params: RESTBroadcastEvidenceParameters<Evidence>, id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<BroadcastEvidenceResponse>>
```

### `broadcastTransactionAsync(params:id:)`

``` swift
public func broadcastTransactionAsync(params: RESTBroadcastTransactionParameters, id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<BroadcastTransactionResponse>>
```

### `broadcastTransactionCommit(params:id:)`

``` swift
public func broadcastTransactionCommit(params: RESTBroadcastTransactionParameters, id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<BroadcastTransactionCommitResponse>>
```

### `broadcastTransactionSync(params:id:)`

``` swift
public func broadcastTransactionSync(params: RESTBroadcastTransactionParameters, id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<BroadcastTransactionResponse>>
```

### `checkTransaction(params:id:)`

``` swift
public func checkTransaction(params: RESTBroadcastTransactionParameters, id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<CheckTransactionResponse>>
```

### `commit(params:id:)`

``` swift
public func commit(params: RESTHeightParameters, id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<CommitResponse>>
```

### `consensusParameters(params:id:)`

``` swift
public func consensusParameters(params: RESTHeightParameters, id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<ConsensusParametersResponse>>
```

### `consensusState(id:)`

``` swift
public func consensusState(id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<ConsensusStateResponse>>
```

### `dumpConsensusState(id:)`

``` swift
public func dumpConsensusState(id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<DumpConsensusStateResponse>>
```

### `genesis(id:)`

``` swift
public func genesis<AppState>(id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<GenesisResponse<AppState>>>
```

### `health(id:)`

``` swift
public func health(id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<HealthResponse>>
```

### `netInfo(id:)`

``` swift
public func netInfo(id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<NetInfoResponse>>
```

### `numUnconfirmedTransactions(id:)`

``` swift
public func numUnconfirmedTransactions(id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<UnconfirmedTransactionsResponse>>
```

### `status(id:)`

``` swift
public func status<PublicKey: PublicKeyProtocol>(id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<StatusResponse<PublicKey>>>
```

### `subscribe(params:id:)`

``` swift
public func subscribe(params: RESTSubscribeParameters, id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<SubscribeResponse>>
```

### `transaction(params:id:)`

``` swift
public func transaction(params: RESTTransactionParameters, id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<TransactionResponse>>
```

### `transactionSearch(params:id:)`

``` swift
public func transactionSearch(params: RESTTransactionSearchParameters, id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<TransactionSearchResponse>>
```

### `unconfirmedTransactions(params:id:)`

``` swift
public func unconfirmedTransactions(params: RESTUnconfirmedTransactionsParameters, id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<UnconfirmedTransactionsResponse>>
```

### `unsubscribe(params:id:)`

``` swift
public func unsubscribe(params: RESTUnsubscribeParameters, id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<UnsubscribeResponse>>
```

### `unsubscribeAll(id:)`

``` swift
public func unsubscribeAll(id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<UnsubscribeResponse>>
```

### `validators(params:id:)`

``` swift
public func validators<PublicKey: PublicKeyProtocol>(params: RESTValidatorsParameters, id: Int = RESTClient.nextId) -> EventLoopFuture<RESTResponse<ValidatorsResponse<PublicKey>>>
```
