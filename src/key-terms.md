



- **Autonomous Verifiable Services (AVS):** EigenLayer 외부에 구축된 서비스로, Operator 집합에 의한 능동적 검증이 필요한 서비스다. AVS는 자신의 service manager를 배포하여 EigenLayer 코어 contract와 상호작용하고, 이를 통해 Operator의 Operator Sets 등록, slashing, rewards 분배가 가능해진다. 등록되면 Operator는 해당 AVS의 offchain 코드를 실행하기로 동의한 것이다.

- **Allocation / Deallocation:** Operator가 AVS의 Operator Set에 보안을 약속하는 in-protocol 행위다. allocation은 Operator의 delegated stake 일부를 Unique Stake로 지정해 단일 AVS가 slash할 수 있게 만든다. Deallocation은 그 반대 과정이며, AVS가 과거에 발생한 task에 대해 적절히 slash할 수 있도록 추가 시간 지연이 적용된다.

- **AVS Developer:** AVS 서비스를 빌드하는 개발팀이다.
- **Cryptoeconomic security:** 경제적 인센티브와 암호학을 사용해 네트워크의 정상 동작과 보안을 보장하는 보안 모델이다.
- **Delegation:** Staker가 자신의 stake된 token을 선택한 Operator에게 할당하여, 해당 Operator가 그 token의 가치를 AVS 검증에 사용할 권한을 부여하는 과정이다. Operator는 위임된 token에 직접 접근할 수는 없지만, 위임된 token을 AVS의 slashing 대상으로 만들 수는 있다. Delegation 자체는 특정 Operator가 Staker로부터 받은 delegated stake의 합계다.
- **EigenPod:** native restaking을 가능하게 하기 위해 사용자별로 배포되는 contract다.
- **Free-market governance:** EigenLayer는 Staker가 자신의 위험과 보상 분석에 따라 어떤 서비스에 opt-in할지 선택할 수 있게 하는 개방형 시장 메커니즘을 제공한다.
- **Liquid Staking:** 사용자가 ETH를 staking pool에 예치하고 liquid staking token을 받는 서비스다. 이 token은 ETH와 그 staking 수익에 대한 청구권을 나타낸다. Liquid staking token은 DeFi 생태계에서 거래될 수 있으며, 대기 기간 후 기초 ETH 가치로 상환될 수 있다.
- **LST Restaking:** LST 보유자가 Liquid Staking Tokens (LST)를 EigenLayer smart contract로 옮겨 restake하는 방식이다.
- **Magnitude:** Operator의 Operator Sets에 대한 allocation을 추적하기 위한 회계 도구다. AllocationManager에서는 \`wads\`로, CLI에서는 \`bips\`로 표현된다. Magnitude는 특정 Strategy에 대한 Operator의 delegation 비율을 나타낸다. Operator의 Magnitude 합계는 INITIAL\_TOTAL\_MAGNITUDE를 초과할 수 없다.
- **Native Restaking:** Ethereum staker가 withdrawal credentials를 EigenLayer contract로 가리키게 하여 자신이 stake한 ETH를 native하게 restake하는 방식이다.
- **On-chain slashing contract:** EigenLayer 위의 서비스 모듈이 배포한 smart contract로, slashing을 강제하며 모든 부정 행위를 명시하고 처벌한다.
- **Operator:** EigenLayer에 Operator 주소를 등록하여 Staker로부터 delegation을 받고 AVS 인프라를 운영하는 주체다. Operator는 자신의 delegated stake를 AVS가 만든 Operator Sets에 allocate한다.
- **Operator Set:** AVS가 만든 Operator의 분할 단위로, 해당 분할에 예약될 수 있는 stake된 자산으로 AVS의 특정 task 집합을 보호한다.
- **Pooled security via restaking:** 여러 당사자가 자원을 결합하여 시스템에 더 큰 보안을 제공하는 것이다. EigenLayer에서는 Ethereum staker가 EigenLayer 위에 구축된 새 서비스에 opt-in하여 ETH나 Liquid Staking Tokens (LST)를 "restake"할 수 있다.
- **Programmatic Incentives:** EigenLayer 프로토콜이 Staker와 Operator에게 mint하는 EIGEN token이다.
- **Restaker:** EigenLayer 프로토콜에 Native 또는 LST ETH를 restake하는 사용자다.
- **Rewards:** AVS가 참여 보상으로 Staker 및/또는 Operator에게 보내는 token이다.
- **Slashing:** AVS가 부여한 Operator Sets의 task를 부적절하거나 부정확하게 수행했을 때의 페널티다. Slashing은 자금의 소각/손실로 이어진다.
- **Staker:** Eigenlayer에 직접 자산을 공급하는 개별 주소다. 이 주소는 EOA wallet이거나 개인·기관이 통제하는 smart contract일 수 있다.
- **Strategies:** 플랫폼에 restake되는 자산이다.
- **Unique Stake:** 단일 Operator Set에 의해서만 slashable한 자산이다. Unique Stake는 Operator Set 수준에서 정의되는 회계 도구로, AVS와 Operator가 stake된 보안과 EigenLayer의 slashing을 다룰 때 핵심 안전 속성을 유지하도록 보장한다. Unique Stake는 Operator의 opt-in 방식으로 다양한 Operator Sets에 할당된다. Unique Stake는 AVS가 slash할 수 있는, Staker로부터의 Operator delegated stake 비율을 나타낸다.
- **Withdrawal:** safety delays를 거치고 명목 금액에 slashing이 적용된 뒤 자산이 EigenLayer 프로토콜 밖으로 이동하는 과정이다.
