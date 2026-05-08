
:::important
Operator에게 delegation된 stake는 slashable이 될 수 있으며, mainnet에서 redistributable slashing이 활성화되면, Operator가 redistributable Operator Set에 allocate할 경우 이전에 delegation된 stake가 redistributable이 될 수 있다. Staker는 Operator에게 한 기존 및 미래의 delegation과 그 Operator의 slashable allocation에 대한 자신의 위험 허용도를 충분히 이해하고 확인할 책임이 있다. 또한 Staker는 자신이 선택한 Operator가 다양한 Operator Sets에 걸쳐 allocation을 갱신함에 따라 그 allocation을 지속적으로 모니터링할 책임이 있다.

redistribution을 사용하는 AVS와 그 AVS를 운영하는 Operator는 onchain과 EigenLayer 앱에서 적절한 메타데이터로 표시된다.
:::

Safety delay는 빠른 stake 이동을 막기 위해 allocate 또는 deallocate 시 적용된다. Safety delay는:
* 안정성을 보장한다. stake가 allocate 또는 deallocate될 때 점진적 전환을 보장하여 AVS가 Operator 보안 변화에 적응할 수 있게 한다.
* slashing으로 인한 위험을 줄인다. deallocation 후에도 일정 기간 stake된 자산이 위험 상태로 유지되도록 하여, slashing 페널티를 회피하기 위해 slashing 직전에 stake를 인출하는 것을 막는다.
* rewards만 챙기는 stake cycling을 막는다. AVS 보안에 대한 약속 기간을 보장한다.

:::note
[ELIP-006 Redistributable Slashing](https://github.com/eigenfoundation/ELIPs/blob/main/ELIPs/ELIP-006.md)은 `StrategyManager` 인터페이스를 통해 redistributable 자금에 대한 즉시 outflow를 도입했다. Redistributable Slashing은 현재
mainnet에서 사용 가능하다.
:::

자금이 slash될 때 `StrategyManager` 내에서 두 단계 접근을 통해 처리된다. 먼저 slash된 share가 `StrategyManager` 저장소에서 "burnable 또는 redistributable" share로 표시된다. 그다음 `clearBurnOrRedistributableShares`에 대한 permissionless 호출을 통해, 자금은 소각되거나 redistribution recipient에게 직접 이체된다. 이 비원자적 접근은 slashing이 결코 실패하지 않는다는 보장을 유지하면서, 지연 없이 즉시 redistribution을 가능하게 한다.

제공되는 safety delay에 대한 자세한 정보는 [Safety Delays reference](../../reference/safety-delays-reference)를 참조한다.
