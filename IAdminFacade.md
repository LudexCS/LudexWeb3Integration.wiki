# Overview
- [[AdminAcess|Home#Accesses]] 일반에 대한 Access 인터페이스들을 생성하는 책임을 맡는 인터페이스
- [[IReadonlyFacade]]를 상속, IReadonlyFacade가 생성할 수 있는 Access들을 생성할 수 있음

# Construction
```ts
function createWeb3Facade (chainConfig: ChainConfig, ludexConfig: LudexConfig, signer: Signer): IAdminFacade
```
IAdminFacade의 팩토리 함수

### params
- chainConfig([[ChainConfig|Configs]]): 네트워크의 Config 정보
- ludexConfig([[LudexConfig|Configs]]): Ludex의 컨트랙트 주소 데이터
- signer([[ethers.Signer|https://docs.ethers.org/v6/api/providers/#Signer]]): 전자 지갑에서 제공하는 서명 기능에 대한 인터페이스 객체, Admin 계정에서 사용하는 전자 지갑 주소

# Methods
- adminAccessPriceTable(): [[IPriceTableAdminAccess|PriceTable#AdminAccess (IPriceTableAdminAccess)]]를 생성
- adminAccessLedger(): [[ILedgerAdminAccess|Ledger#AdminAccess (ILedgerAdminAccess)]]를 생성
- adminAccessSellerRegistry(): [[ISellerRegistryAdminAccess|SellerRegistry#AdminAccess (ISellerRegistryAdminAccess)]]를 생성
- adminAccessItemRegistry(): [[IItemRegistryAdminAccess|ItemRegistry#AdminAccess (IItemRegistryAdminAccess)]]를 생성