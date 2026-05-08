
:::note
[ELIP-006 Redistributable Slashing](https://github.com/eigenfoundation/ELIPs/blob/main/ELIPs/ELIP-006.md)이 Redistributable Operator Sets를 도입했으며 현재 mainnet에서 사용 가능하다.
:::

Redistribution은 AVS가 slash된 자금을 소각하는 대신 다른 용도로 재활용할 수 있게 한다. 대출 및 보험 프로토콜과 같은 사용 사례에서는 redistribution이 핵심 역할을 한다. 이는 약속이 깨졌거나 조건이 바뀌었을 때(예: 청산이나 사용자 보상)
자금을 재배치할 수 있게 한다. Redistribution은 대출, 보험, 위험 헤지, 또는 폭넓게는 손해를 입은 당사자에게 보상하거나 위험을 분담해야 하는 약속을 다루는 AVS 사용 사례에 특히 유익할 수 있다.

Redistribution은 slashing을 확장해, AVS가 약속 위반에 대해 Operator를 처벌할 뿐 아니라 slash된 자금을 자신의 사용 사례에 맞게 전략적으로 재배치할 수 있게 한다. 여기에는 손해를 입은 당사자 보상이나 신뢰성 있는 Operator에 대한 보상이 포함될 수 있다.

Redistribution은 AVS, Operator, Staker 모두에게 opt-in 전용이다. AVS는 redistributable Operator Sets를 만들어 redistribution 활성화 여부를 선택하고, Operator는 redistribution 조건 수용 여부를 선택하며, Staker는
redistributable Operator Sets에 allocate된 Operator에게 delegation할지 여부를 결정한다.

일반적으로 redistribution이 활성화되면 사용자 자금을 slash할 동기가 생긴다. Redistributable Operator Sets는
더 높은 rewards를 제공할 수 있지만, 이는 증가한 slashing 위험과 함께 고려되어야 한다.

:::note
EigenLayer에 stake된 모든 ERC-20 자산(Liquid Staking Tokens(LST) 포함)과 AVS token은 redistribute될 수 있다. Native ETH와 EIGEN은 아직 redistribution 대상이 아니다.
:::

## 보안 영향과 위험

:::important
redistributable slashing에서는 손상된 AVS 또는 Operator 키가 단순한 소각이 아니라 사용자 자금 절도로 이어질 수 있다. 이는 모든 참여자가 이해해야 할 위험의 큰 증가를 의미한다.
:::

### AVS 및 서비스 빌더 대상

**키 관리 요건:**
- `redistributionRecipient`는 AVS가 통제하는 역할이자 가장 높은 보안 표준이 적용되는 signing key로 다루어야 한다.
- AVS slashing key와 `redistributionRecipient`에 모두 접근하게 된 공격자는 특정 Operator Set에 allocate된 Operator와 Staker의 stake 전부를 빼낼 수 있다.
- 이런 종류의 공격은 AVS의 평판과 커뮤니티의 지속적 신뢰에 심각한 영향을 미친다.

**설계 고려 사항:**
- redistribution이 AVS에게 slashing 관련 절도로부터 이익을 얻을 수 있게 하므로, 모든 당사자의 인센티브를 고려한 추가적 설계 신중함이 필요하다.
- AVS는 견고한 거버넌스 메커니즘, fraud proof, slashing 설계의 탈중앙화를 구현해야 한다. AVS가 개별 slashing에 대해 견고한 가독성과 절차를 만들 것을 권장한다.
- AVS 구현 버그, 부적절한 slashing, 또는 사기 상황에서 slashing을 회피하거나 취소할 수 있도록 설계에 지연과 veto 기간을 포함한다.
- allocation magnitude와 [slashing 중 정밀도 손실](../../developers/howto/build/slashing/precision-rounding-considerations.md) 없이 slash 가능한 하한에 대한 가이드라인을 둔다.

### Operator 대상

**책임 증가:**
- Operator는 redistributable AVS를 운영할 때 키 관리와 운영 보안에 특별한 집중을 보장해야 한다. signing key 분실은 equivocation 또는 악의적 certificate 서명을 통해 추가적인 slashing에 그 Operator를 노출시킬 수 있다.
- 손상된 Operator key는 악의적 행위자가 악의적 AVS에 등록해 allocate된 Staker 자금을 slash하고 redistribute하게 할 수 있다. 이 위험은 [`ALLOCATION_DELAY`](../../reference/safety-delays-reference.md)로 완화될 수 있는데, 이는 Staker가 손상된 Operator로부터 undelegate할 기회를 제공한다. [`ALLOCATION_DELAY`](../../reference/safety-delays-reference.md)는 Operator가 설정하며, Staker는 delegation 결정 시 이를 고려해야 한다.
- 이런 공격은 Operator에게 잠재적으로 회복 불가능한 평판 손상과 Staker의 불신을 야기한다.

**가시성 변경:**
- redistributing Operator Sets에 참여하는 Operator는 Staker의 위험 평가를 돕기 위해 `Redistributable` 메타데이터로 표시된다.
- 이 프로파일 변화는 Operator의 stake 유치 능력에 영향을 줄 수 있지만, 더 높은 reward 기회에 접근할 수도 있게 한다.

### Staker 대상

**공격 시나리오:**
Staker는 다양한 공격 벡터로부터 증가한 위험에 직면한다:

1. **악의적 AVS 거버넌스**: AVS의 거버넌스나 slashing 기능이 손상되면 공격자가 Operator-delegated 자금을 빼낼 수 있다.
2. **손상된 Operator**: Operator가 손상되면, 자체적으로 악의적 AVS를 세워 사용자 자금을 훔칠 수 있다.
3. **공모**: Operator와 AVS가 공모해 부당하게 자금을 slash하고 redistribute할 수 있다.

**위험 평가 가이드라인:**
- delegation 시 Operator의 평판과 정당성을 신중히 평가한다.
- redistributable slashing을 사용하는 AVS의 거버넌스 구조와 보안 관행을 고려한다.
- redistributable Operator Sets가 더 높은 rewards를 제공할 수 있지만 비례적으로 더 높은 위험을 동반한다는 점을 이해한다.
- 자신이 delegation한 Operator의 다양한 Operator Sets allocation을 정기적으로 모니터링한다.

## 변경 불가 보장

증가한 위험에 대해 일정 보호를 제공하기 위해, redistributable Operator Sets는 다음과 같은 immutable 속성을 가진다:

**고정된 Redistribution Recipient:**
- `redistributionRecipient` 주소는 Operator Set 생성 후 변경할 수 없다.
- AVS는 상위 proxy나 pass-through contract를 사용할 수 있지만, EigenLayer의 immutability 덕분에 AVS는 거버넌스 통제, timelock, 또는 immutability를 통해 추가 보장을 제공할 수 있다.

**변경 불가능한 Redistribution 능력:**
- Operator Set은 생성 시점에 redistributable로 구성되어야 한다.
- 표준 Operator Sets는 redistributable로 전환될 수 없다.
- Redistributable Operator Sets는 redistribution 속성을 제거할 수 없다.
- 이는 Operator Set 수명 전체에 걸쳐 예측 가능한 위험 프로파일을 제공한다.

**향상된 메타데이터:**
- 모든 redistributable Operator Sets와 참여 Operator는 onchain 메타데이터와 EigenLayer 앱에서 명확하게 표시된다.
- 이는 모든 참여자에게 위험 가독성을 향상시킨다.

추가 정보:

* slashing 시 상호작용과 순서는 [Slashing Overview](slashing-concept.md) 참조.
* redistributable slashing 사용 시 키 관리는 [Key Management for Redistributable Slashing](../../developers/concepts/slashing/key-management-redistributable-slashing.md) 참조.
* redistributable slashing의 보안 및 위험 평가는 [Security for Redistributable Slashing](../../developers/howto/build/slashing/security-redistributable-slashing.md)와 [Risk Assessment for Redistributable Slashing](../../developers/howto/build/slashing/risk-assessment-redistributable-slashing.md) 참조.
* redistributable slashing 구현은 [Create Operator Sets](../../developers/howto/build/operator-sets/create-operator-sets.md) 참조.
* redistributable Operator Sets에 대한 Operator opt-in은 [Allocate and Register to Operator Set](../../operators/howto/operator-sets.md) 참조.
