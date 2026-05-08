
## EigenLayer란

EigenLayer는 자신의 애플리케이션에 커스텀하고 검증 가능한 offchain 연산을 쉽게 통합하고 싶은 개발자를 위한 프로토콜이다.

애플리케이션 수준에서 EigenLayer는 검증 가능한 offchain 연산을 통합하고 onchain에서 보안화함으로써 onchain 애플리케이션을 확장한다.

프로토콜 수준에서 EigenLayer는 약속을 만들고 강제한다. Operator는 약속을 하는 주체다. 약속은
AVS (Autonomous Verifiable Services)에게 향한다. AVS는 EigenLayer를 사용해 약속을 인코딩하고 강제한다. AVS의 소비자는
Operator가 한 약속에서 이익을 얻는다.

## 왜 EigenLayer 위에 서비스를 빌드하는가

다음을 원할 때:
* 검증 가능한 offchain 연산으로 onchain 애플리케이션을 확장하여 프로그래머빌리티를 키우고 싶다.
* 블록체인이 제공하는 보안의 이점을 누리면서 어떤 애플리케이션, 기능, 서비스든 자유롭게 빌드하고 싶다.
* 가장 쉽고 빠르게 보안에 접근하여 핵심 제품 개발에 집중하고 싶다.

소비자는 신뢰할 수 있는 서비스를 원한다. AVS는 약속을 검증 가능한 형태로 onchain에 가져오고 EigenLayer를 활용해
cryptoeconomic security를 제공함으로써 신뢰를 높인다.

## EigenLayer 위에 빌드할 수 있는 서비스 종류

다음에 대한 약속이 포함된 서비스:
* 부여된 task 수행 (예: 연산, coprocessor, DA blob 저장)
* 역할 수임 (예: 보험, RPC 유지보수, keeper)
* 의사 결정 (예: 거버넌스, intersubjective oracle)
* 이벤트 참여 (예: 게임)
* 제약 동의 (예: proposer commitments, fast finality, 비표준 DeFi 포지션의 저비용 구현)

## 어떻게 시작하는가

서비스가 task 기반이라면 task 기반 AVS 템플릿이 포함된 DevKit으로 시작한다.

다른 종류의 약속에 대해서는 [EigenLayer documentation](../developers/howto/get-started-without-devkit/implement-minimum-onchain-components.md)을 참조한다.
