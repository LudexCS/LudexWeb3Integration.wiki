# Overview
- [[ReadonlyAccess|Home#Accesses]] 일반에 대한 컨트랙트 인터페이스들의 생성 책임을 맡는 인터페이스

# Construction
```ts
function createWeb2Facade (chainConfig: ChainConfig, ludexConfig: LudexConfig, provider: JsonRpcProvider): IReadonlyFacade
```
IReadonlyFacade의 팩토리 함수

### params
- chainConfig([[ChainConfig|Configs]]): 네트워크 Config 값
- ludexConfig([[LudexConfig|Configs]]): Ludex 컨트랙트 주소 정보
- provider?([[ethers.JsonRpcProvider|https://docs.ethers.org/v6/api/providers/jsonrpc/#JsonRpcProvider]]): RPC 서비스의 인터페이스 객체, null일 경우 chainConfig의 값의 rpcUrls[0]을 통해 자동 생성

# Methods
- readonlyAccessPriceTable(): [[IPriceTableReadonlyAccess|PriceTable#ReadonlyAccess (IPriceTableReadonlyAccess)]]를 생성
- readonlyAccessLedger(): [[ILedgerReadonlyAccess|Ledger#ReadonlyAccess (ILedgerReadonlyAccess)]]를 생성
- readonlyAccessSellerRegistry(): [[ISellerRegistryReadonlyAccess|SellerRegistry#ReadonlyAccess (ISellerRegistryReadonlyAccess)]]를 생성
- readonlyAccessItemRegistry(): [[IItemRegistryReadonlyAccess|ItemRegistry#ReadonlyAccess (IItemRegistryReadonlyAccess)]]를 생성