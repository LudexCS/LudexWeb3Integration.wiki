# ReadonlyAccess (ILedgerReadonlyAccess)
- [[IReadonlyFacade]], [[IMetaTXFacade]], [[IAdminFacade]], [[IServiceFacade]]에서 생성 가능

## getPurchaseID
```ts
async function getPurchaseID(buyer: Address, itemID: bigint, timestamp: Date): Promise<undefined|Date>
```
특정 구매 목록의 ID를 리턴하는 함수

### params
- buyer: 구매자의 주소
- itemID: 구매된 아이템의 ID, 32bit 정수 값
- timestamp: 구매 시의 타임 스탬프 값

### returns
- undefined|bigint: 해당하는 구매 기록이 없는 경우 undefined, 구매 기록이 있는 경우 해당 구매 기록의 NFT ID (256bit 정수)

## proveOwnership
```ts
async function proveOwnership(buyer: Address, itemID: bigint): Promise<boolean>
```
특정 아이템에 대해 특정 주소가 구매 기록을 갖고 있음을 증명하는 함수

### params
- buyer: 구매자의 주소
- itemID: 구매한 아이템의 ID, 32bit 정수 값

### returns
- boolean: 해당 주소가 해당 아이템을 구매한 기록이 있으면 true, 그렇지 않으면 false

## getPurchaseInfo
```ts
async function getPurchaseInfo(tokenID: bigint): Promise<Purchase>
```
특정 구매 기록 ID로부터 구매 기록을 확인하는 함수

### params
- tokenID: 구매 기록의 NFT ID 값. 256bit 정수

### returns
- Purchase: 구매 기록의 정보

# MetaTXAccess (ILedgerMetaTXAccess)
- ReadonlyAccess의 기능을 상속
- [[IMetaTXFacade]]에서 생성 가능

# AdminAccess (ILedgerAdminAccess)
- ReadonlyAccess의 기능을 상속
- [[IAdminFacade]], [[IServiceAccess]]에서 생성 가능

# ServiceAccess (ILedgerServiceAccess)
- AdminAccess의 기능을 상속
- [[IServiceFacade]]에서 생성 가능