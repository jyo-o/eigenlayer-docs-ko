
Rewards는 AVS가 AVS 보호에 참여한 Staker와 Operator에게 분배하는 token이다.

## Rewards v2와 v2.1

Rewards v2 (operator directed rewards)는 [EigenLayer Improvement Proposal-001: Rewards v2](https://github.com/eigenfoundation/ELIPs/blob/main/ELIPs/ELIP-001.md)를 구현한다.
Rewards v2.1 (operator directed Operator Set rewards)은 동일한 operator directed 모델을 사용하지만 AVS 전체가 아닌 특정 Operator Set으로 범위가 한정된다.

operator directed rewards (v2)와 operator directed Operator Set rewards (v2.1)를 사용하면 AVS는 커스텀 로직으로 특정 Operator에게 [성과 기반 rewards를 향하게 할 수 있다](../../developers/howto/build/submit-rewards-submissions.md). Operator directed Rewards는 AVS가 정한 작업 완료, 품질, 기타 파라미터를 기반으로 rewards를 분배할 수 있게 해 유연하고 맞춤화된 인센티브를 가능하게 한다.

## Rewards v2.2 개요

Rewards v2.2 (unique stake와 total stake Operator Set rewards)는 [ELIP-014](https://github.com/eigenfoundation/ELIPs/blob/main/ELIPs/ELIP-014.md)를 구현하며:
* Unique stake rewards는 Operator Set 내 allocated unique stake (`magnitude / max_magnitude`)에 따라 분배한다.
* Total stake rewards는 Operator Set 내 total delegated stake에 따라 분배한다.

Rewards v2.2는 자동 가중치 분배를 가능하게 하며, 소급 및 미래 지향 submission 모두 지원한다(최대 2년).

## Rewards split (보상 분배)

Operator는 AVS Rewards에 대한 [per-AVS fee rate를 설정](../../operators/howto/configurerewards/set-rewards-split.md)할 수 있으며, 0%에서 100%까지 임의의 값으로 지정 가능하다. 기본 split은 10%이다.
per-AVS 가변 split을 설정하면 Operator는 자신의 경제적 필요와 AVS 수요의 복잡성·다양성에 맞춰 fee 구조를 정렬할 수 있다.
Operator fee는 Operator Set 단위로 더 세밀하게 조정할 수 있다.

## Rewards submission, 계산, 분배

## Rewards v2.2 개요

[EigenLayer Improvement Proposal-014: Rewards v2.2](https://github.com/eigenfoundation/ELIPs/blob/main/ELIPs/ELIP-014.md)는 다음을 가능하게 하는 rewards 메커니즘을 추가한다:

* Unique stake weighted rewards

  AVS는 Operator Sets에 allocated된 unique stake에 따라 rewards를 분배할 수 있다. 소급 및 미래 약속을 모두 지원한다(최대 2년).

* Total stake weighted rewards

  AVS는 Operator Sets의 total delegated stake에 따라 rewards를 분배할 수 있다. 소급 및 미래 약속을 모두 지원한다(최대 2년).

Rewards v2.2 메커니즘은 예측 가능한 다중 기간 인센티브 구조를 가능하게 한다.

## Submission, 계산, 분배

Rewards는 다음과 같이 제출, 계산, 분배된다:

1. [AVS가 Operator와 Staker에게 rewards submission을 제출한다](../../developers/howto/build/submit-rewards-submissions.md).
2. Rewards updater가 offchain에서 Rewards를 계산하고 이를 merkle root로 통합해 onchain에 게시한다.
3. [Operator와 Staker가 자신에게 할당된 Rewards를 claim한다](rewards-claiming).

## Rewards 계산

Rewards는 offchain 프로세스로 계산된다. mainnet에서는 매주, testnet에서는 매일 모든 earner의 누적 rewards를 나타내는 Merkle root(distribution root)가 게시된다. 게시 후 Merkle proof로 claim 가능해지기까지 testnet은 추가 2시간, mainnet은 1주일의 지연이 있다. rewards 분배의 결정론적 계산에 대한 자세한 내용은 [Rewards Calculation technical documentation](https://github.com/Layr-Labs/sidecar/blob/master/docs/docs/sidecar/rewards/calculation.md)을 참조한다.

게시된 distribution root는 누적 적립금을 담고 있다. 즉, Staker와 Operator는 모든 root마다 claim할 필요 없이 가장 최근 root에 대해 claim하면 아직 claim되지 않은 분량이 모두 claim된다.
