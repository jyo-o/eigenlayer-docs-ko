
:::note
UAM은 [ELIP-003: User Access Management (UAM)](https://github.com/eigenfoundation/ELIPs/blob/main/ELIPs/ELIP-003.md)을 구현한다.
:::

User Access Management (UAM)은 Operator와 AVS Developer를 위한 EigenLayer 프로토콜 기능으로, 안전한 키 rotation,
revocation, recovery를 가능하게 한다. UAM은 admin key가 다음을 할 수 있게 한다:
* 특정 함수를 새 주소(EOA 또는 smart contract)에 위임.
* 필요에 따라 할당 또는 rotation.

[PermissionController core contract](https://github.com/Layr-Labs/eigenlayer-contracts/blob/main/docs/permissions/PermissionController.md)는 UAM을 구현하며 세 가지 역할을 정의한다:
* [Accounts](uam-accounts.md)
* [Admins](uam-admins.md)
* [Appointees](uam-appointees.md)

:::note
UAM은 Staker가 사용할 수 없다.
:::