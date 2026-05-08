
:::important
Operator에게 delegation된 stake는 slashable이 될 수 있으며, mainnet에서 [redistributable slashing](redistribution.md)이 활성화되면 이전에 delegation된 stake가
redistributable이 될 수 있다. Staker는 Operator에게 한 기존 및 미래의 delegation과 Operator의 slashable allocation에 대한 자신의 위험 허용도를 충분히 이해하고 확인할 책임이 있다. 또한
Staker는 자신이 선택한 Operator가 다양한 Operator Sets에 걸쳐 allocation을 갱신함에 따라 그 allocation을 지속적으로 모니터링할 책임이 있다.
:::

:::note
[ELIP-006 Redistributable Slashing](https://github.com/eigenfoundation/ELIPs/blob/main/ELIPs/ELIP-006.md)이 Redistributable Operator Sets를 도입했으며 현재 mainnet에서 사용 가능하다.
:::

AVS는 slashable한 [Unique Stake](unique-stake.md)를 포함할 수 있는 [Operator Sets](../operator-sets/operator-sets-concept.md)를 만들거나 Redistributable Operator Sets를 만들고, Operator는
자신의 delegated stake를 Operator Sets에 allocate할 수 있다. Staker가 이전에 Operator에게 stake를 delegation했다면, Operator가 Operator Set에 opt-in하고 Unique Stake를 allocate하는 순간 그 delegated stake는 slashable이 된다. slash된 자금은 소각되거나
redistribute될 수 있다.

Staker를 위한 safety delay에 대한 자세한 정보는 [Safety Delays reference](../../reference/safety-delays-reference.md)를 참조한다.
