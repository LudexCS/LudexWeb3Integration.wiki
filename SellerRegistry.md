# ReadonlyAccess (ISellerRegistryReadonlyAccess)
- [[IReadonlyFacade]], [[IMetaTXFacade]], [[IAdminFacade]], [[IServiceFacade]]에서 생성 가능

## isActiveSeller
```ts
async function isActiveSeller (seller: Address): Promise<boolean>
```
판매자로서 등록된 주소인지를 확인하는 함수
### params
- seller: 확인할 주소 (Address)

### returns
- boolean: 등록된 주소라면 true, 아니라면 false

## checkAcceptPaymentChannel
```ts
async function checkAcceptPaymentChannel (seller: Address, token: Address): Promise<boolean>
```
판매자가 특정 주소를 지불 채널로 승인했는지 확인하는 함수

### params
- seller: 확인할 주소 (Address)
- token: 토큰 컨트랙트의 주소 (Address)

### returns
- boolean: 승인한 채널이라면 true, 아니라면 false

# MetaTXAccess (ISellerRegistryMetaTXAccess)
- ReadonlyAccess의 기능 상속
- [[IMetaTXFacade]]에서 생성 가능

## registerSellerRequest
```ts
async function registerSellerRequest (paymentChannels: Array<Address>): Promise<RelayRequest<boolean>>
```
판매자 정보 등록 요청을 생성하는 함수

### params
- paymentChannels: 지불 채널로 승인하는 토큰 컨트랙트들의 주소의 배열

### returns
- RelayRequest<boolean>: 성공할 경우 true, 실패할 경우 false를 반환할 것을 요청하는 RelayRequest

## addPaymentChannelRequest
```ts
async addPaymentChannelsRequest (paymentChannels: Array<Address>): Promise<RelayRequest<void>>
```
새로운 지불 채널들의 추가 요청을 생성하는 함수

### params
- paymentChannels: 지불 채널로 승인하는 토큰 컨트랙트들의 주소의 배열

### returns
- RelayRequest<void>: 보낼 요청

## removePaymentChannelRequest
```ts
async function removePaymentChannelRequest (paymentChannels: Array<Address>): Promise<RelayRequest<void>>
```
지불 채널들의 제거 요청을 생성하는 함수

### params
- paymentChannels: 삭제할 지불 채널 토큰 컨트랙트들의 주소의 배열

### returns
- RelayRequest<void>: 보낼 요청

# AdminAccess (ISellerRegistryAdminAccess)
- ReadonlyAccess의 기능을 상속
- [[IAdminFacade]]에서 생성 가능

# ServiceAccess (ISellerRegistryServiceAccess)
- ReadonlyAccess의 기능을 상속
- [[IServiceFacade]]에서 생성 가능