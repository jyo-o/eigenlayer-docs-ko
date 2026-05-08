
:::note
[ELIP-006 Redistributable Slashing](https://github.com/eigenfoundation/ELIPs/blob/main/ELIPs/ELIP-006.md)이 Redistributable Operator Sets를 도입했으며 현재 mainnet에서 사용 가능하다.
:::

Slashing은 Operator의 약속 위반을 억제하기 위해 AVS가 정하는 페널티의 한 종류다. 약속 위반에는
AVS가 [Operator Sets](../operator-sets/operator-sets-concept)에서 부여한 task를 부적절하거나 부정확하게 수행하는 것이 포함될 수 있다.
Slashing은 자금의 소각 또는 redistribution으로 이어진다. AVS는 Operator의 [Unique Stake](unique-stake.md) 중 단일 Operator Set에 allocate된 분만 slash할 수 있다.

AVS는 다음 조건이 충족되면 [Strategy](../operator-sets/strategies-and-magnitudes)별로 allocate된 Unique Stake 총량까지 Operator를 slash할 수 있다:
* Operator가 AVS가 slash하려는 Operator Set에 등록되어 있어야 한다.
* Operator Set이 allocate된 strategy를 포함하도록 구성되어 있어야 한다.
* 적용 가능한 모든 safety delay와 시간 지연이 경과했어야 한다.

:::important
EigenLayer 프로토콜은 최대한 유연한 slashing 함수를 제공한다. 즉, AVS는 자신의 Operator Sets 중 어느 곳에서든 그 AVS에 stake를 delegation한 Operator를 어떤 사유로든 slash할 수 있다. AVS는 자신의 프로토콜을 어떤 이유로든 slash하도록 설계할 유연성을 가진다. Slashing이 객관적으로 귀속 가능(즉, onchain에서 증명 가능)할 필요는 없지만, AVS가 slashing 설계와 개별 slashing 이벤트에 대해 견고한 가독성과 절차를 만들 것을 권장한다. Operator는 AVS에 stake를 delegation하기 전에 그 AVS의 slashing 조건과 위험을 충분히 이해할 책임이 있다. 일단 delegation되면 그 자금은 해당 AVS가 정한 조건에 따라 slashable이 될 수 있기 때문이다.

Redistributable Operator Sets에서는, Staker가 자신이 delegation한 Operator가 운영하는 AVS를 신중히 살피고 위험-보상 트레이드오프를 고려해야 한다. Redistributable Operator Sets는 더 높은 rewards를 제공할 수 있지만, 이는 증가한 slashing 위험과 함께 고려되어야 한다.
:::

## Slashing 시퀀스

slashing 동안의 Staker, Operator, AVS, 코어 contract 간 상호작용은 다음 시퀀스 다이어그램으로 표현된다.

```mermaid
sequenceDiagram
    title Redistribution & Burn Flow

    participant AVS as AVS
    participant ALM as Allocation Manager
    participant DM as Delegation Manager
    participant SM as Strategy Manager
    participant STR as Strategy Contract
    participant RR as Redistribution Recipient

    Note over AVS,RR: Slashing Initiation
    AVS->>ALM: slashOperator<br>(avs, slashParams)
    ALM-->>DM: *Internal* <br>slashOperatorShares<br>(operator, strategies,<br> prevMaxMags, newMaxMags)
    Note over DM,SM: Share Management
    DM-->>SM: *Internal*<br>increaseBurnOrRedistributableShares<br>(operatorSet, slashId, strategy, addedSharesToBurn)
    
    Note over SM,RR: Direct Fund Distribution
    SM->>SM: clearBurnOrRedistributableShares(operatorSet, slashId)
    SM-->>STR: *Internal*<br>withdraw<br>(recipient, token, underlyingAmount)
    STR-->>RR: *Internal*<br>transfer<br>(token, underlyingAmount)
    Note right of RR: Final protocol fund outflow
```

## slash된 자금의 소각 또는 redistribution

자금이 AVS에 의해 slash되면, 표준(non-redistributable) Operator Sets에서는 소각되고 redistributable Operator Sets에서는 redistribute된다.

소각 또는 redistribution 전에, slash된 share는 `StrategyManager` 저장소에서 burnable 또는 redistributable share로 증가된다.
다른 호출에서 slash된 share가 변환되고 자금이 `redistributionRecipient`에게 직접 이체된다(또는 표준 Operator Set을 사용하는 경우 소각된다). 이는 `StrategyManager`의 `clearBurnOrRedistributeShares` 함수에 대한 permissionless 호출을 통해 이루어진다.

이 두 단계 흐름은 token 이체 또는 자금을 프로토콜에서 빼는 다른 상위 문제가 실패할 수 있는 경우에도 slash가 실패하지 않는다는 보장을 유지하기 위해 비원자적이다. redistributable share를 추가한 이 흐름은 비원자적 접근으로 유지되면서, redistribution recipient에게 지연 없이 직접 분배가 가능하다. AVS는 multi-call로 직접 `clearBurnOrRedistributeShares`를 호출할 수도 있고, slash 후에 자금이 프로토콜에 남지 않도록 일정 시간 후 cron job이 `clearBurnOrRedistributeShares`를 호출하기도 한다.

slash 분배가 처리되면 slash된 자금은 EigenLayer 프로토콜을 떠난다:
* 소각될 때 ERC-20은 dead 주소 0x00...00e16e4로 보내진다. dead 주소는 다양한 LRT 프로토콜과의 적절한 회계를 보장하기 위해 사용된다. AVS는 slash된 자금 소각을 위해 별도 행동을 할 필요가 없다.
* redistribute된 자금의 경우, slash된 자금은 redistributable Operator Set이 만들어질 때 명시된 `redistributionRecipient`로 직접 이체된다.

### Native ETH 및 EIGEN Redistribution 제한

:::warning
Native ETH는 redistribute될 수 없으며 slash 시 소각 전용 slashing과 마찬가지로 EigenPod contract에 영구적으로 잠긴다.
:::

Native ETH와 EIGEN은 redistributable slashing에서 제외된다.

* Native ETH는 현재 Ethereum beacon chain의 기술적 제약과 적시 validator 종료 문제로 제외되어 있다. 이 기능 활성화 옵션이 검토되고 있다.
* EIGEN은 지연된 프로토콜 outflow가 필요하기 때문에 현재 redistributable slashing에서 사용할 수 없다. 이는 intersubjective fault에서의 사용을 지원하기 위함이다.

**현재 동작:**
Native ETH가 slash되면 EigenPod contract에 영구적으로 잠겨 validator operator가 접근할 수 없게 된다.

소각된 natively restaked ETH는 EigenPod contract에 잠겨 영구적으로 접근 불가능하다. Ethereum Pectra 업그레이드는
EigenPod contract에 영구적으로 잠그는 대신 dead 주소로 보내 natively restaked ETH를 소각하는 EigenLayer 업그레이드의 개발을 가능하게 할 것으로 예상된다.

:::note
EigenLayer에 stake된 ERC-20 자산(Liquid Staking Tokens(LST) 포함)과 AVS token만 redistribute될 수 있다. EIGEN은 출시 시 redistribution에서 제외된다.
:::

## AVS 개발자 대상

추가 정보:
* AVS 보안 모델과 slashing은 [AVS Security Models](../../developers/concepts/avs-security-models.md) 참조.
* slashing 설계 고려 사항은 [Design Operator Sets](../../developers/howto/build/operator-sets/design-operator-set.md)와 [Design Slashing Conditions](../../developers/howto/build/slashing/slashing-veto-committee-design.md) 참조.
* slashing 구현은 [Implement Slashing](../../developers/howto/build/slashing/implement-slashing.md) 참조.

## Operator 대상

Operator Sets에 allocate하는 방법은 [Allocate and Register to Operator Set](../../operators/howto/operator-sets.md) 참조. 