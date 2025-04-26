# ReadonlyAccess (IItemRegistryReadonlyAccess)
- [[IReadonlyFacade]], [[IMetaTXFacade]], [[IAdminFacade]], [[IServiceFacade]]에서 생성 가능

## sellerOf
```ts
async function sellerOf(itemID: bigint): Promise<undefined|Address>
```
아이템의 판매자의 주소를 확인하는 함수

### params
- itemID: 아이템의 ID, 32bit 정수

### returns
- undefined|Address: 아이템이 등록되지 않은 경우 undefined, 아이템이 등록된 경우 판매자의 주소

## ancestorsOf
```ts
async function ancestorsOf(itemID: bigint, hierarchy: number): Promise<Array<bigint>>
```
아이템이 영향을 받고 있는 아이템들을 확인하는 함수

### params
- itemID: 아이템의 ID, 32bit 정수
- hierarchy: 계보를 얼마나 거슬러 올라갈 지를 정하는 값, 예를 들어 이 값이 2이면, 위의 2세대까지를 확인

### returns
- Array<bigint>: 확인된 아이템들의 ID(32bit 정수)의 배열

## descendentsOf
```ts
async function descendentsOf (itemID: bigint, hierarchy: number): Promise<Array<bigint>>
```

### params
- itemID: 아이템의 ID, 32bit 정수
- hierarchy: 계보를 얼마나 거슬러 올라갈 지를 정하는 값, 예를 들어 이 값이 2이면, 아래의 2세대까지를 확인

### returns
- Array<bigint>: 확인된 아이템들의 ID(32bit 정수)의 배열

# MetaTXAccess (IItemRegistryMetaTXAccess)
- ReadonlyAccess의 기능을 상속
- [[IMetaTXFacade]]에서 생성 가능

# AdminAccess (IItemRegistryAdminAccess)
- ReadonlyAccess의 기능을 상속
- [[IAdminFacade]], [[IServiceFacade]]에서 생성 가능

## suspendItemSale 
```ts
async function suspendItemSale (itemID: bigint): Promise<Array<bigint>>
```
특정 아이템의 판매를 중단하는 함수

### params
- itemID: 아이템의 ID, 32bit 정수

### returns
- Array<bigint>: 해당 중단 결정으로 인해 함께 중단된 아이템들의 ID(32bit 정수) 배열

## resumeItemSale
```ts
async function resumeItemSale (itemID: bigint): Promise<Array<bigint>>
```
판매가 중단되었던 아이템의 판매를 재개하는 함수

### params
- itemID: 아이템의 ID, 32bit 정수

### returns
- Array<bigint>: 해당 재개 결정으로 인해 함께 판매 재개된 아이템들의 ID(32bit 정수) 배열

# ServiceAccess (IItemRegistryServiceAccess)
- AdminAccess의 기능 상속
- [[IServiceFacade]]에서 생성 가능

## registerItem 
```ts
async function registerItem (itemName: string, seller: Address, parents: Array<bigint>): Promise<bigint>
```

### params
- itemName: 등록할 아이템의 이름
- seller: 판매자의 계좌 주소 (Address)
- parents: 등록할 아이템이 영향 받은 아이템들의 이름

### returns
- bigint: 등록된 아이템의 ID, 32bit 정수