
## EigenLayer란?


새로운 Web3 서비스를 구축하는 데는 cryptoeconomic security를 부트스트래핑하고 신뢰할 수 있는 Operator 네트워크를 구성해야 하는 큰 과제가 따른다. 한편 Web3 생태계에는 rewards를 얻고 싶어 하는 자산 보유자들과 새로운 가치 창출 서비스로 사업을 확장하려는 숙련된 Operator들이 풍부하다. EigenLayer는 이 간극을 메워 인센티브를 정렬하고 빌더와 커뮤니티 양쪽의 잠재력을 끌어낸다.

EigenLayer는 Ethereum 위에 구축된 프로토콜로, Restaking이라는 새로운 primitive를 도입한다. 이는 Restaker, Operator, Autonomous Verifiable Services (AVS)를 한데 묶는 "신뢰의 마켓플레이스"를 Web3 빌더에게 제공한다. 사용자는 Native ETH, Liquid Staking Tokens (LST), EIGEN token 또는 임의의 ERC20 token 등의 자산을 EigenLayer smart contract에 stake할 수 있으며, 이를 통해 Ethereum의 cryptoeconomic security를 네트워크의 추가 애플리케이션으로 확장한다. 이는 신생 프로젝트가 자체 네트워크 보안을 구축하는 비용 큰 과정을 반복하지 않고도 Ethereum의 견고한 보안 보장을 누릴 수 있게 해 혁신을 촉진한다.

AVS는 Operator가 실행하는 코드의 정상적이거나 공정한 실행 같은 경제적 약속을 최종 사용자에게 제공할 수단을 가진다. [Rewards v2 upgrade](https://github.com/eigenfoundation/ELIPs/blob/main/ELIPs/ELIP-001.md#eigenlayer-improvement-proposal-001-rewards-v2)는 AVS의 서비스가 정상적으로 운영될 때 Operator와 Staker에게 rewards를 지급할 수 있게 한다(당근). [Slashing and Operator Sets](https://github.com/eigenfoundation/ELIPs/blob/main/ELIPs/ELIP-002.md) 업그레이드는 서비스 정상 운영 약속이 깨졌을 때 AVS가 stake를 slash할 수 있게 한다(채찍).

## 왜 EigenLayer로 빌드하는가?

Ethereum은 분산 애플리케이션의 안전한 기반이며 smart contract 앱 인프라로서 최고 수준의 위치를 확보했다. 그러나 많은 Web3 빌더는 Ethereum의 연산 능력을 넘어 자신들의 커뮤니티에 보안성이 보장된 offchain 서비스를 제공하고 싶어 한다. EigenLayer는 Ethereum 위의 추가 레이어로 작동하여, 개발자가 자체 블록체인 네트워크와 서비스를 만드는 비용·복잡성·자원 부담 없이 이 기반 위에서 빌드할 수 있게 한다.

EigenLayer는 새로운 Web3 서비스를 즉시 운영하고 검증할 준비가 된 Operator 네트워크와 restake된 자산을 한데 모아 부트스트래핑 문제를 해결한다. 모든 Web3 빌더가 자본을 모으고, cryptoeconomic security를 구축하고, Operator를 온보딩하는 일을 각자 할 필요 없이, EigenLayer는 Cryptoeconomic Security as a Service를 제공한다. 이 접근은 빌더가 핵심 차별화 요소에 집중하게 해, 보안 프레임워크를 처음부터 만드는 부담 없이 혁신을 가속화한다.

EigenLayer 위에 AVS를 빌드하는 주요 이점:

- Restaking을 통한 보안: Ethereum의 staking 메커니즘을 활용해 서비스를 보호한다.
- 프로젝트 고유 가치에 집중: 처음부터 경제적 보안을 축적하는 데 시간과 자원을 덜 쓴다.
- Operator 네트워크 부트스트래핑: 경험 많은 Operator의 큰 네트워크에 빠르게 접근한다.
- 탈중앙화와 신뢰: 신뢰 최소화된 분산 인프라 위에 빌드한다.
- Composability: 더 넓은 Ethereum 생태계와 매끄럽게 통합된다.

## EigenLayer 아키텍처 개요

EigenLayer 프로토콜의 핵심 구성 요소:

- **Restaking**은 Staker가 Native ETH 또는 Liquid Staking Tokens (LST)를 restake하여 EigenLayer 생태계의 서비스(Autonomous Verifiable Services, AVS)에 보안을 제공할 수 있게 한다.
- **Autonomous Verifiable Services (AVS)**는 EigenLayer 프로토콜 위에 구축되어 Ethereum의 공유 보안을 활용하는 서비스다. AVS는 사용자와 더 넓은 Web3 생태계에 서비스를 제공한다.
- **Operator**는 EigenLayer 위에 구축된 AVS의 소프트웨어를 실행하고 검증 task를 수행하는 주체다. EigenLayer에 등록하여 Staker로부터 delegation을 받고, EigenLayer 위에 구축된 다양한 서비스(AVS)에 opt-in한다.
- **Delegation**은 Staker가 자신의 restake된 ETH 또는 LST를 Operator에게 위임하거나, 직접 검증 서비스를 운영해 사실상 Operator가 되는 과정이다. 이 과정은 양측의 double opt-in을 거쳐 상호 합의를 보장한다.
- EigenLayer **Rewards**는 AVS가 자신의 AVS에 opt-in한 Staker와 Operator에게 rewards 분배를 할 수 있게 한다. AVS는 핵심 프로토콜 contract인 RewardsCoordinator에 RewardsSubmissions을 보낸다.
- **Slashing**은 AVS가 부여한 Operator Sets의 task를 부적절하거나 부정확하게 수행했을 때의 페널티다. Slashing은 자금의 소각/손실로 이어진다.

<img src="assets/overview/eigenlayer-arch-v2.png" width="75%"
    style=" margin: '50px'">
</img>

## 다음 단계

EigenLayer 시작하기:
- [Restake on EigenLayer](../restakers/concepts/overview)
- [Register as an Operator](../operators/howto/registeroperators/operator-installation.md)
- [Build an AVS](../developers/concepts/avs-developer-guide)
- 생태계 참여: [Telegram](https://t.me/EigenCloudSupp), [Twitter](https://x.com/eigencloud)

