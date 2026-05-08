
> DevKit으로 빌드를 시작하려면 [여기](https://github.com/Layr-Labs/devkit-cli)를 클릭한다.

task 기반 프레임워크인 Hourglass는 task 기반 AVS를 운영하기 위한 onchain 및 offchain 인프라를 제공한다.
Hourglass를 사용하면 offchain coprocessor AVS를 활용해 smart contract를 확장할 수 있다.

DevKit은 개발자가 Hourglass 프레임워크로 빌드한 AVS를 최소한의 마찰로 빌드, 테스트, 배포할 수 있게 해주는 CLI 툴킷이다.

## DevKit이 제공하는 것

DevKit은 EigenCloud를 위한 통합 first-party CLI 툴킷이다. DevKit은 한 시간 안에 작동하는 제품을 만들 수 있도록 도와준다. Foundry와 비슷하지만, 검증 가능한 offchain 서비스 빌드용이다.

DevKit이 제공하는 것:
* 개발을 단순화하는 명령어들:
    * 프로젝트 스캐폴딩 명령어.
    * Ethereum 노드, task 인프라, Operator 시뮬레이션 등 필요한 모든 것을 컨테이너화한 상태로 즉시 띄우는 로컬 devnet 명령어.
* 즉시 작동하는 견고한 기본값.
* 빠른 반복을 위한 local-first 개발.
* proof-of-concept에서 testnet, mainnet 배포까지 명확한 경로.

## Hourglass가 제공하는 것

Hourglass는 task 기반 AVS 프레임워크다. Hourglass는 task 기반 AVS 빌드를 위한 onchain 및 offchain 인프라를 제공한다.
Hourglass 프레임워크를 사용하면 task 기반 AVS를 빌드, 배포, 유지보수하는 과정이 단순해진다.

Hourglass가 제공하는 것:
* 다음을 가능하게 하는 onchain 인프라:
    * onchain task 관리
    * Operator 등록 및 관리
    * Operator certificate 검증
* offchain task 관리와 offchain 결과의 onchain 게시를 가능하게 하는 offchain 인프라.

DevKit과 Hourglass 아키텍처에 대한 자세한 정보는 [DevKit](https://github.com/Layr-Labs/devkit-cli) 및 [Hourglass](https://github.com/Layr-Labs/hourglass-monorepo) 저장소를 참조한다.