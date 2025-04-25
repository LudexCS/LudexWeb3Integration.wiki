# ReadonlyAccess (IPriceTableReadonlyAccess)
- [[IReadonlyFacade]], [[IMetaTXFacade]], [[IAdminFacade]], [[IServiceFacade]]에서 생성 가능

## getPriceUsd
```ts
async function getPriceUsd(itemID: bigint): Promise<bigint>
```
### description
특정 아이템의 USD 가격을 얻는 함수

### params
- itemID: 아이템의 ID가 되는 32bit 정수 값

### returns
- bigint: 아이템의 USD 값, 하위 18자리는 소수 부분


## getPriceInfoList 
특정 아이템의 토큰 별 주소를 얻는 함수

### params
- itemID: 아이템의 ID가 되는 32bit 정수 값

### returns
- [[PriceInfo]][]: 토큰의 주소와 해당 토큰의 가격이 담긴 데이터의 배열

# MetaTXAccess (IPriceTableMetaTXAccess)
- ReadonlyAccess의 기능을 상속
- [[IMetaTXFacade]]에서 생성 가능

# AdminAccess (IPriceTableAdminAccess)
- ReadonlyAccess의 기능을 상속
- [[IAdminFacade]], [[IServiceFacade]]에서 생성 가능

## changeExchangeRate
```ts
async function changeExchangeRate(token: Address, usdToToken: bigint)
```
지불 채널로 사용되는 토큰에 대해 USD 당 토큰의 환전율을 변경하는 함수

### params
- token: 지불 채널로 사용되는 토큰 컨트랙트의 주소 (Address)
- usdToToken: 새로이 입력할 해당 토큰의 1 USD 당 토큰 양, 하위 18자리는 소수 부분


### returns
- bigint: 이전에 사용되던 해당 토큰의 1 USD 당 토큰 양, 하위 18자리는 소수 부분

## addPaymentChannel
```ts
async function addPaymentChannel(token: Address, usdToToken: bigint)
```
새로운 지불 채널 용 토큰 컨트랙트를 추가하는 함수

### params
- token: 새로이 지불 채널로 활용될 토큰 컨트랙트의 주소 (Address)
- usdToToken: 추가될 토큰의 1 USD 당 토큰 양, 하위 18자리는 소수 부분

## removePaymentChannel
```ts
async function removePaymentChannel(token: Address, usdToToken: bigint)
```
기존에 존재하던 지불 채널을 제거하는 함수

### params
- token: 제거할 지불 채널 토큰 컨트랙트의 주소 (Address)

### returns
- boolean: 지불 채널을 찾아서 삭제했다면 true, 지불 채널이 등록된 바 없다면 false

# ServiceAccess (IPriceTableServiceAccess)
- AdminAccess의 기능을 상속
- [[IServiceFacade]]에서 생성 가능