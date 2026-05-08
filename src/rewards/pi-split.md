
[Programmatic Incentives](https://docs.eigenfoundation.org/programmatic-incentives/programmatic-incentives-faq)는 EigenLayer 프로토콜이 Staker와 Operator에게 mint하는 EIGEN token이다.
Programmatic Incentives는 Rewards와 동일한 방식으로 claim되며, Operator는 Programmatic Incentives에 대한 가변 split을 설정할 수 있다.

Incentives는 [ELIP-12](https://github.com/eigenfoundation/ELIPs/blob/main/ELIPs/ELIP-012.md)에 명시된 바와 같이 [Incentives Council](https://forum.eigenlayer.xyz/t/incentives-committee-update-1/14786)이 fee-paying AVS로 향하게 한다.

2026년 3월 기준:
* 모든 ETH incentives는 [EigenDA](../../../eigenda/core-concepts/overview.md)로 향한다.
* Staker로서 programmatic incentives를 받으려면 EigenDA를 지원하는 Operator에게 delegation한다.
* Operator로서 programmatic incentives를 받으려면 EigenDA를 운영한다.

향후 다른 fee-paying AVS도 지급된 rewards에 비례해 ETH incentives를 받을 자격이 있을 수 있다.

기본적으로 Operator는 Programmatic Incentives에서 10% split을 받는다. 나머지 Programmatic Incentives는 그 Operator에게 delegation한 Staker가 claim할 수 있다. Programmatic Incentive 분배는 delegated stake에 비례한다.

기본 Programmatic Incentives split을 변경하는 방법은 [Set Programmatic Incentives Split](../../operators/howto/configurerewards/set-pi-split)을 참조한다.
