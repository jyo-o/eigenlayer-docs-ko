
Operator는 Rewards를 구현한 AVS의 Operator Sets에 opt-in함으로써 rewards를 적립한다. 기본적으로 Operator는 Rewards에서 10% split을
받는다. 나머지 reward는 그 Operator에게 delegation한 Staker가 claim할 수 있다. Rewards는 다음에 비례한다:

* stake의 양.
* AVS가 rewards submission에서 strategy에 부여한 상대적 가중치.
* reward submission의 적격 기간 동안 Staker가 Operator에게 delegation한 일수.

기본 rewards split을 변경하는 방법은 [Set Rewards Split](../../operators/howto/configurerewards/set-rewards-split.md)을 참조한다.