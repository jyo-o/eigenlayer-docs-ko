
:::note

[ELIP-002 Slashing via Unique Stake & Operator Sets](https://github.com/eigenfoundation/ELIPs/blob/main/ELIPs/ELIP-002.md)가 Operator Sets를 도입했다.

:::

Magnitude는 Operator의 [Operator Sets](operator-sets-concept)에 대한 allocation을 추적하는 회계 도구다. Magnitude는 특정 Strategy에 대한 Operator의 delegation 비율을 나타낸다.

Strategy는 Staker가 예치한 자산을 추적하는 회계 도구다. Strategy는 EigenLayer에서 보안의 표현이다.
예를 들어, 하나의 strategy가 특정 token을 나타낼 수 있다.

각 Strategy에 대해:
* Operator는 프로토콜이 정한 Total Magnitude 1x10^18 (`INITIAL_TOTAL_MAGNITUDE`)에서 시작한다.
* Operator의 모든 Magnitude 합계는 `INITIAL_TOTAL_MAGNITUDE`를 초과할 수 없다.
* AVS에 의한 slashing 이벤트를 반영하기 위해 프로토콜은 slash된 Operator의 Strategy 총 magnitude를 일관되게 감소시킨다.

Operator Set에 Unique Stake로 할당된 Operator delegation 비율은 그 Operator Set에 allocate된 magnitude를 Operator의 Total Magnitude로 나눈 값과 같다. Magnitude allocation의 합이 Total Magnitude를 절대 초과하지 않는다는 사실이 Unique Stake의 속성을 보장한다. 즉, 두 Operator Sets가 동일한 stake를 slash할 수 없음을 보장한다.

## 예시

아래 표는 EIGEN Strategy에 대한 Operator Magnitude allocation 예시다. Operator Set별로 slashable 및 non-slashable stake를 나타낸다.

가독성을 위해 1x1018 대신 10,000을 total magnitude로 사용한다.

|  | Magnitude | Proportion | EIGEN |
| :---- | :---- | :---- | :---- |
| `AVS_1_EIGEN` | 3,000 | 30% | 30 |
| `AVS_2_EIGEN` | 2,500 | 25% | 25 |
| `EigenDA_EIGEN` | 2,000 | 20% | 20 |
| `Non-slashable` | 2,500 | 25% | 25 |
| `Total` | 10,000 | 100% | 100 |

Operator가 AVS_1_EIGEN에 대해 10 EIGEN을 deallocate한다. 결과는 다음과 같으며 non-slashable stake가 증가한다.

|  | Magnitude | Proportion | EIGEN |
| :---- | :---- | :---- | :---- |
| `AVS_1_EIGEN` | 2,000 | 20% | 20 |
| `AVS_2_EIGEN` | 2,500 | 25% | 25 |
| `EigenDA_EIGEN` | 2,000 | 20% | 20 |
| `Non-slashable` | 3,500 | 35% | 35 |
| `Total`  | 10,000 | 100% | 100 |

해당 Operator에게 delegation한 Staker가 100 EIGEN을 예치한다. 결과는 다음과 같으며 Magnitude와 proportion은 그대로 유지되고 각 Operator Set의 EIGEN이 증가한다.

|  | Magnitude | Proportion | EIGEN |
| :---- | :---- | :---- | :---- |
| `AVS_1_EIGEN` | 2,000 | 20% | 40 |
| `AVS_2_EIGEN` | 2,500 | 25% | 50 |
| `EigenDA_EIGEN` | 2,000 | 20% | 40 |
| `Non-slashable` | 3,500 | 35% | 70 |
| `Total`  | 10,000 | 100% | 200 |

slash 발생 시 magnitude가 어떻게 줄어드는지에 대한 정보는 [Magnitudes when Slashed](../slashing/magnitudes-when-slashed.md)를 참조한다.