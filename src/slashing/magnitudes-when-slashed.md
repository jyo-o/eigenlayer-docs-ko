
:::tip
EigenLayer의 slashing이 처음이라면, 이 주제로 넘어가기 전에 [Operator Sets](../operator-sets/operator-sets-concept.md)와
[Strategies and Magnitudes](../operator-sets/strategies-and-magnitudes.md)에 익숙해지도록 한다.
:::

slashing을 구현할 때 AVS는 다음을 명시한다:
* 개별 Operator
* [Operator Set](../operator-sets/operator-sets-concept.md)
* [Strategy 목록](../operator-sets/strategies-and-magnitudes)
* [비율 목록 (`wads` 또는 "parts per `1e18`" 단위)](../operator-sets/strategies-and-magnitudes)
* 설명.

명시된 모든 Strategy에 대해, 다른 Operator Sets에 대한 명목 allocation은 유지하면서 그 Operator Set에 대한 Operator의 allocation만 해당 비율만큼 slash된다. 명목 allocation을 유지하는 것은 명시된 Operator Set과 Operator의 Total Magnitude 양쪽에서 allocate된 magnitude를 빼는 방식으로 달성된다.

slashing은 그 Operator에게 delegation한 모든 Staker의 해당 Strategy 자금을 비례적으로 줄이며, queued deallocation과 [`WITHDRAWAL_DELAY`](../../reference/safety-delays-reference.md)가 지나지 않은 withdrawal에 묶인 자금도 포함된다. 각 Strategy에 대한 Operator delegation도 줄어든다.
변경 사항은 Staker가 delegation한 Operator의 Total Magnitude를 참조하여 Staker에게 전파된다.

## 예시

allocate된 magnitude는 다음과 같다:

|  | Magnitude | Proportion | EIGEN |
| :---- | :---- | :---- | :---- |
| `AVS_1_EIGEN` | 2,000 | 20% | 40 |
| `AVS_2_EIGEN` | 2,500 | 25% | 50 |
| `EigenDA_EIGEN` | 2,000 | 20% | 40 |
| `Non-slashable` | 3,500 | 35% | 70 |
| `Total`  | 10,000 | 100% | 200 |

`AVS_1`이 Operator Set `AVS_1_EIGEN`에서 Operator를 50% (`wads` 단위로 `5e17`) 줄이는 slashing을 한다:

|  | Magnitude | Proportion | EIGEN |
| :---- | :---- | :---- | :---- |
| `AVS_1_EIGEN` | 1,000 | 11% | 20 |
| `AVS_2_EIGEN` | 2,500 | 28% | 50 |
| `EigenDA_EIGEN` | 2,000 | 22% | 40 |
| `Non-slashable` | 3,500 | 39% | 70 |
| `Total` | 9000 | 100% | 180 |

한 Operator Set에 의한 slashing은 다른 Operator Sets에 allocate된 EIGEN의 magnitude에 영향을 주지 않는다.