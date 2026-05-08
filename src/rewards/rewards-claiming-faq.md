


### 언제 rewards를 claim할 수 있는가?

root가 게시된 뒤, rewards는 activation delay 이후 claim 가능하다. mainnet에서는 1주일, testnet에서는 2시간이다.

### Operator에게 가는 rewards 비율은?

Operator는 고정된 10% 비율을 받지만, 이는 향후 release에서 가변으로 바뀔 예정이다.

### Testnet에서 reward 분배와 claiming을 어떻게 테스트하는가?

#### 1. Programmatic incentives (프로그래매틱 인센티브)
Programmatic incentives를 적립하려면 [Incentives Council이 incentives를 향하게 하는 fee-paying AVS](pi-split.md)의 operator에게 delegation해야 한다.

#### 2. AVS로부터의 Rewards
AVS의 testnet rewards를 적립하려면 active rewards가 있는 하나 이상의 AVS에 등록된 Operator에게 delegation해야 한다.

**Faucet AVS:**
FaucetAVS는 operator 등록 외에 별도 요건 없이 stake된 WETH에 WETH를 분배하기 위해 만들어진 AVS다.

**EigenDA:**
EigenDA는 [EigenDA에 능동적으로 참여하는 operator](../../../eigenda/operator-guides/requirements/requirements-overview.md)에게 rewards를 분배한다. Operator가 batch에 서명하지 못하거나 임계 요건을 충족하지 못하면 ejection될 수 있다. Rewards 적립 대상:
- EIGEN Quorum 참여
- ETH Quorum 참여 (LsETH, ETHx, rETH, osETH, cbETH, ankrETH, stETH, WETH, sfrxETH, mETH, EigenPods의 Beacon Chain ETH 포함).


### Reward 분배는 operator의 작업량, Operator의 총 delegated stake, 또는 둘 다에 기반하는가?

현재 rewards 계산은 작업량이 stake에 직접 비례한다고 가정한다. 따라서 rewards는 stake에 비례해 분배된다. Operator가 기대된 task를 수행하지 않는다면 AVS는 그 operator를 eject하거나 "churn"해야 한다(우리의 middleware contract에 예시가 있다).

### AVS Rewards는 AVS에 Stake/Operate(opt-in)할 때 사용된 것과 같은 ERC20 token으로 분배되는가?

AVS는 [RewardSubmission](https://github.com/Layr-Labs/eigenlayer-contracts/blob/main/docs/core/RewardsCoordinator.md#createavsrewardssubmission)에서 자신이 선택한 어떤 ERC-20 token이든 분배할 수 있다. 이 reward token은 Restaker, Operator, AVS가 원래 stake/delegate/opt-in한 Strategy(자산) 목록과 다를 수 있다.

예를 들어 Restaker가 Operator에게 stETH(lido eth)를 delegate할 수 있다. Operator는 stETH strategy로 어떤 AVS에 opt-in할 수 있다. 그리고 일주일 뒤에 그 AVS는 USDC로 rewards를 지급할 수 있다. 어떤 ERC20 token으로 어떤 Strategy에 reward할지는 전적으로 AVS가 결정한다.

### APR은 어떻게 계산되는가?

UI는 특정 strategy에 대해 최대 7일 평균 APR을 보여준다. 2일의 계산 지연 때문에, 사용자가 적격 자산을 restake하고 rewards를 적립하는 Operator에게 delegation한 뒤 2일이 지나야 APR이나 rewards 적립을 확인할 수 있다. APR은 다음 식으로 계산된다:

$$
\frac{E_{\text{earned}, s}}{\sum_{7 \ \text{days}}E_{\text staked, s}}*365\ \text{days}
$$

즉, $$ E_{\text{earned}, s} $$는 restaking strategy $$ s $$에서 지난 7일 동안 적립된 모든 reward token의 ETH 가치다.
$$ E_{\text staked, s} $$는 reward가 적립되지 않은 날을 제외한 특정 날에 restaked strategy $$ s $$에 stake된 token의 ETH 가치다.

ETH 가치는 Coingecko에서 가져온 최신 price feed로 계산된다. Coingecko에서 공개 가격을 제공하지 않는 reward token은 계산에 포함되지 않는다. Coingecko에서 공개 가격을 제공하지 않는 staked token에 대해서는 APR이 계산되지 않는다.

### Operator에게 claimable한 rewards가 없는 이유는?

Operator가 reward submission의 자격을 갖추려면 reward 기간의 일부 동안 AVS에 등록되어 있어야 한다. Operator가 이 조건을 충족하지 않는데도 rewards가 그 Operator에게 제출된 경우, 그 rewards는
AVS 주소로 환불된다. AVS로서 rewards를 claim하려면 AVS의 claimer를 설정해야 하며, 이는 [`ServiceManagerBase`](https://github.com/Layr-Labs/eigenlayer-middleware/blob/2afed9dd5bdd874d8c41604453efceca93abbfbc/docs/ServiceManagerBase.md#L1) contract의 [`setClaimerFor`](https://github.com/Layr-Labs/eigenlayer-middleware/blob/5e2056601c69f39f29c3fe39edf9013852e83bf3/src/ServiceManagerBase.sol#L216)을 사용하거나 [EigenLayer CLI를 사용](../../operators/howto/configurerewards/set-rewards-claimer.md)해 처리할 수 있다.