# ChainConfig

- 블록체인 네트워크와 관련한 정보를 담는 Config 용 타입

## Fields
- chainId: 네트워크의 chain id
- chainName: 네트워크의 이름
- rpcUrls: 사용할 수 있는 rpc 포트들의 링크 주소 목록
- blockExplorerUrls: 블록 탐색기 주소 목록
- nativeCurrency: 해당 네트워크에서 사용하는 코인의 정보
    - name: 코인 이름
    - symbol: 코인의 심볼
    - decimals: 소수점 자리수, Solidity는 소수가 존재하지 않으므로, 해당 값의 digit만큼을 소수점 밑의 자리 취급


# LudexConfig

- Ludex 플랫폼에서 배포한 스마트 컨트랙트들의 주소를 담는 Config 용 타입