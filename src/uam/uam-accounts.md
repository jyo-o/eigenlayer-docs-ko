
account는 appointee가 설정되지 않은 경우 EigenLayer 코어 contract와 상호작용하는 Ethereum 주소다.

Operator의 경우, account 주소는 [DelegationManager](https://github.com/Layr-Labs/eigenlayer-contracts/blob/main/docs/core/DelegationManager.md) 코어 contract의 [`registerAsOperator`](https://github.com/Layr-Labs/eigenlayer-contracts/blob/main/docs/core/DelegationManager.md#registerasoperator)
함수에 의해 초기화된다. Operator의 경우 이 주소는 [DelegationManager](https://github.com/Layr-Labs/eigenlayer-contracts/blob/main/docs/core/DelegationManager.md) 코어 contract의 `operatorShares` 매핑에서 share를 보유하는 operator다.

AVS의 경우, account 주소는 [AllocationManager](https://github.com/Layr-Labs/eigenlayer-contracts/blob/main/docs/core/AllocationManager.md) 코어 contract의 [`updateAVSMetadataURI`](https://github.com/Layr-Labs/eigenlayer-contracts/blob/main/docs/core/AllocationManager.md#updateavsmetadatauri) 함수에 의해 초기화된다. AVS의 경우 이 주소는
[AllocationManager](https://github.com/Layr-Labs/eigenlayer-contracts/blob/main/docs/core/AllocationManager.md) 코어 contract에서 그 주소 아래에 Operator Sets가 만들어지는 주소다.

admin key가 추가되고 rotate되더라도 원래 account 주소는 연결된 Operator ID 또는 AVS ID로 유지된다.

:::caution
admin이 추가되기 전에는 account가 자신의 admin이다. admin이 추가되면 기본적으로 account는 더 이상 admin이 아니다.
account가 admin을 추가하면서도 자신을 admin으로 계속 두려면, 추가 admin을 추가하기 전에 account를 admin 목록에 추가해야 한다.
:::
