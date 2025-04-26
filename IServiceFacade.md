# Overview
- [[ServiceAccess|Home#Accesses]] 일반에 대한 Access 인터페이스들을 생성하는 책임을 맡는 인터페이스
- [[IReadonlyFacade]]를 상속, IReadonlyFacade가 생성할 수 있는 Access들을 생성할 수 있음
- [[IAdminFacade]]를 상속, IAdminFacade가 생성할 수 있는 Access들을 생성할 수 있음

# Construction
```ts
function createServiceFacade(chainConfig: ChainConfig, ludexConfig: LudexConfig, signer: Signer): IAdminFacade
```
IServiceFacade의 팩토리 함수

### params
- chainConfig([[ChainConfig|Configs]]): 네트워크의 Config 정보
- ludexConfig([[LudexConfig|Configs]]): Ludex의 컨트랙트 주소 데이터
- signer([[ethers.Signer|https://docs.ethers.org/v6/api/providers/#Signer]]): 전자 지갑에서 제공하는 서명 기능에 대한 인터페이스 객체, 서버에서 사용하는 전자 지갑 주소(Admin 계정)

# Methods
- serviceAccessPriceTable(): [[IPriceTableServiceAccess|PriceTable#ServiceAccess-IPriceTableServiceAccess]]를 생성
- serviceAccessLedger(): [[ILedgerServiceAccess|Ledger#ServiceAccess-ILedgerServiceAccess]]를 생성
- serviceAccessSellerRegistry(): [[ISellerRegistryServiceAccess|SellerRegistry#ServiceAccess-ISellerRegistryServiceAccess]]를 생성
- serviceAccessItemRegistry(): [[IItemRegistryServiceAccess|ItemRegistry#ServiceAccess-IItemRegistryServiceAccess]]를 생성