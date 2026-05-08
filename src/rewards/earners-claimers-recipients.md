
Earner는 EigenLayer 생태계 내에서 Rewards를 적립하는 주소이며, Staker, Operator, 또는 환불의 경우 AVS 주소다. Earner는 rewards를 적립하지만, rewards를 claim하는 것은 별도의 단계이며 Claimer에게 위임될 수 있다.

Claimer는 Earner를 대신하여 rewards를 claim하도록 권한을 부여받은 주소다. 기본적으로 Earner 자신이 자신의 Claimer다.
Earner는 자신을 대신해 Rewards claim을 관리할 Claimer 주소를 지정할 수 있다. Earner가 Claimer를 설정하면, 새 Claimer는
아직 claim되지 않은 모든 과거 Rewards를 claim할 수 있게 된다. Claimer는 rewards를 받을 reward recipient 주소를 설정할 수 있다.
EigenLayer CLI나 앱을 사용할 때 기본 reward recipient는 Earner다.

요약하면:

* Earner는 rewards를 적립하지만 반드시 claim하는 주체는 아니다.
* Claimer는 rewards를 claim하지만 반드시 받는 주체는 아니다.
* Reward recipient가 rewards를 받는다(즉, ERC20 token 분배의 최종 도착지).