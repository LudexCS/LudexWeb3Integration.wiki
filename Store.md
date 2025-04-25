# ReadonlyAccess
- 제공하는 함수 없음

# MetaTXAccess (IStoreMetaTXAccess)

## purchaseItemRequest
```ts
async function purchaseItem(itemID: bigint): Promise<RelayRequest<bigint>>
```
### params
- itemID: bigint, 아이템의 ID가 되는 32bit 정수 값

### returns
- [[RelayRequest]]<bigint>: 구매 내역에 해당하는 NFT 토큰의 ID(256 비트 정수 값)의 요청을 담는 객체

# AdminAccess
- 제공하는 함수 없음

# ServiceAccess
- 제공하는 함수 없음