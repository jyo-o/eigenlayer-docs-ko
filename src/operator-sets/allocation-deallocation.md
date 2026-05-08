
## Allocations (할당)

Allocation은 magnitude 단위로 이루어지며 다음 조건에서만 가능하다:
* 유효한 [Operator Sets](operator-sets-concept)에 대해.
* non-slashable [magnitude](strategies-and-magnitudes)에서.

Allocation은 Operator의 [`ALLOCATION_DELAY`](../../reference/safety-delays-reference.md)가 경과한 뒤에 비로소 적용된다(즉, allocation이 pending 상태가 아닌 뒤). Allocation은 다음에서 만들 수 없다:
* 기존의 queued allocation
* 이미 Operator Set에 allocate된 magnitude
* pending deallocation.

## Deallocations (할당 해제)

Deallocation은 allocation과 유사하며 Operator의 [`DEALLOCATION_DELAY`](../../reference/safety-delays-reference.md)가 경과해야 적용된다(즉,
deallocation이 pending 상태가 아닌 뒤). 지연이 끝나면 해당 stake는 non-slashable이 된다. 이 지연은:
* AVS가 [Unique Stake](../slashing/unique-stake.md)에 대한 자신의 view를 갱신하여 Operator의 줄어든 allocation을 반영할 수 있게 한다.
* 과거 task가 여전히 slashable로 유지되는 적절한 지연을 보장한다.

Queued된 deallocation은 취소할 수 없다. Operator가 AVS에 등록되어 있지 않거나, deallocate되는 strategy가 해당 Operator Set의 일부가 아닌 경우에는 deallocation이 즉시 처리된다(즉, `DELLOCATION_DELAY`가 적용되지 않는다).

Operator가 deregister하면 deregistration 후 `DEALLOCATION_DELAY` 기간 동안 그 Operator는 여전히 slashable 상태로 남는다.
Deregistration 후에도 그 Operator Set에 대한 allocation은 그대로 존재하며, Operator가 다시 등록하면 해당 Operator
Set의 allocation은 즉시 다시 slashable이 된다. 즉, deregistration은 deallocation을 queue하지 않는다.

각 Operator/Strategy 쌍은 Operator Set당 한 번에 하나의 pending allocation 또는 deallocation 트랜잭션만 가질 수 있다.
하나의 트랜잭션은 여러 allocation을 동시에 수정할 수 있다.
