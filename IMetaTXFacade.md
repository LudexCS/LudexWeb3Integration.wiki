# Overview
- [[MetaTXAcess|Home#Accesses]] 일반에 대한 Access 인터페이스들을 생성하는 책임을 맡는 인터페이스
- [[IReadonlyFacade]]를 상속, IReadonlyFacade가 생성할 수 있는 Access들을 생성할 수 있음

# Construction
```ts
function createWeb3Facade (chainConfig: ChainConfig, ludexConfig: LudexConfig, signer: Signer, forwarderAddress: Address): IMetaTXFacade
```
IMetaTXFacade의 팩토리 함수

### params
- chainConfig([[ChainConfig|Configs]]): 네트워크의 Config 정보
- ludexConfig([[LudexConfig|Configs]]): Ludex의 컨트랙트 주소 데이터
- signer([[ethers.Signer|https://docs.ethers.org/v6/api/providers/#Signer]]): 전자 지갑에서 제공하는 서명 기능에 대한 인터페이스 객체
- forwarderAddress([[Address|Home#Address]]): 메타트랜잭션의 Forwarding을 수행할 컨트랙트의 주소

# Methods
- metaTXAccessStore(): [[IStoreMetaTXAccess|Store#MetaTXAccess (IStoreMetaTXAccess)]]를 생성
- metaTXAccessPriceTable(): [[IPriceTableMetaTXAccess|PriceTable#MetaTXAccess (IPriceTableMetaTXAccess)]]를 생성
- metaTXAccessLedger(): [[ILedgerMetaTXAccess|Ledger#MetaTXAccess (ILedgerMetaTXAccess)]]를 생성
- metaTXAccessSellerRegistry(): [[ISellerRegistryMetaTXAccess|SellerRegistry#MetaTXAccess (ISellerRegistryMetaTXAccess)]]를 생성
- metaTXAccessItemRegistry(): [[IItemRegistryMetaTXAccess|ItemRegistry#MetaTXAccess (IItemRegistryMetaTXAccess)]]를 생성