
Unique Stake는 AVS와 Operator가 EigenLayer에서 stake된 보안과 slashing을 다룰 때 핵심 안전 속성을 유지하도록 보장한다.
Unique Stake는 Operator의 opt-in 방식으로 다양한 [Operator Sets](../operator-sets/operator-sets-concept)에 allocate된다. AVS는 Unique Stake만 slash할 수 있으며,
Unique Stake는 Staker로부터의 Operator delegated stake 비율을 나타낸다. Unique Stake allocation은
하나의 Operator Set에 배타적이며, 그 Operator Set을 만든 AVS만 slash할 수 있다.

Operator와 AVS에 대한 Unique Stake의 이점:
* slashing 위험에 대한 더 큰 통제. slashing 위험이 개별 AVS와 Operator Set으로 격리되며, Operator는 어떤 AVS가 자신의 stake를 얼마나 slash할 수 있는지 통제한다. AVS는 다른 AVS나 그들의 slashing으로부터 위험에 노출되지 않는다.
* 보장된 slashable stake. AVS는 자신의 Operator Sets 전체에서 특정 시점에 slash될 수 있는 Unique Stake의 양을 파악할 수 있다.
* AVS의 permissionless 온보딩. slashing이 개별 AVS에 국지화되므로 공통 veto committee가 필요 없다.
공통 veto committee가 필요 없다는 것은 EigenLayer에서 AVS를 출시하는 것이 permissionless라는 의미다.

## 예시 1

Operator 1은 100 stake된 ETH의 delegation을 가지고 있다. Operator 1은 그 ETH의 일부를 여러 AVS의 Operator Sets에서
Unique Stake로 allocate한다. allocate된 85 ETH는 각 Operator Set에 대해 그 AVS만 slash할 수 있다. 즉, AVS 2, 3, 4가
각각 자신의 Operator Sets 3, 4, 5, 6을 slash할 수 있다.

<img src="../assets/operator-guides/operator-sets-figure-3.png" width="75%" style=" margin: '50px'">
</img>

## 예시 2

AVS 1은 서로 다른 task를 위한 두 개의 Operator Sets를 가지고 있다. AVS 1은 비싼 연산인 ZK proof 생성을 Operator에게 할당하기 위해 Operator Set 1을 사용하고, 더 저렴한 연산인 그 proof의 검증을 위해 Operator Set 2를 사용한다.

Operator 1은 Operator Set 1에 등록되어 있지만 Unique Stake를 allocate하지 않았다. Operator 2는 자신의 ETH delegation의 10% (10 ETH)를 Operator Set 1에 allocate했다. Operator 2의 10% allocation은 Operator Set 1에서 AVS 1만 slash할 수 있다.
Operator 2는 또한 5% (5 ETH)를 Operator Set 2에 allocate했고, 이는 Operator Set 2에서 AVS 1만 slash할 수 있다.

Operator 3의 20% allocation (20 ETH)을 포함하여 Operator Set 1은 slash할 수 있는 총 30 ETH의 Unique Stake를 가진다.
이 30 ETH의 Unique Stake는 다른 곳에서 slash될 수 없다. Operator Set 2는 총 15 ETH의 Unique Stake allocation을 가진다.
이 15 ETH의 Unique Stake도 다른 곳에서 slash될 수 없다. AVS 1은 더 많은 Unique Stake를 활용하기 위해, reward와 slash 대상이 되는 더 가치 있는 task를 Operator Set 1에 분배할 수 있다.

<img src="../assets/operator-guides/operator-sets-figure-4.png" width="75%" style=" margin: '50px'">
</img>