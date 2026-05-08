
:::note
[ELIP-006 Redistributable Slashing](https://github.com/eigenfoundation/ELIPs/blob/main/ELIPs/ELIP-006.md)이 Redistributable Operator Sets를 도입했으며, 현재 mainnet에서 사용할 수 있다.

Slashing and Operator Sets release 이전에는 Operator가 rewards를 얻기 위해 AVSDirectory에서 AVS에 등록했다.
기존 AVS는 [Operator Sets로 testnet에서 마이그레이션](../../developers/howto/build/operator-sets/migrate-to-operatorsets.md)하기를 권장한다.

:::

Operator Sets는 어떤 Operator가 AVS를 보호하고 rewards를 받을지를 결정한다. 각 AVS는 Operator가 opt-in할 수 있는 하나 이상의 Operator Sets를 정의한다. Opt-in한 Operator는 그 서비스를 보호할 책임을 지는 Operator 집합을 형성한다.
AVS의 Operator Set에 opt-in함으로써 Operator는 잠재적인 AVS rewards에 접근할 수 있게 되고 AVS의 slashing 위험에 노출된다.

AVS는 고유한 비즈니스 로직, 하드웨어 프로파일, liveness 보장, stake 구성에 따라 Operator를 Operator Sets로 묶는다. Operator는 Operator Sets를 사용해 [Unique Stake](../slashing/unique-stake.md)를 allocate하고 deallocate한다. AVS는 자신이 제공하는 서비스를 수행할 task를 Operator Sets에 할당하기 위해 Operator Sets를 사용하며, redistributable Operator Sets의 경우에는 redistribution recipient를 지정한다.
Redistribution recipient는 AVS가 통제하는 역할이며 Operator Set이 만들어진 뒤에는 변경할 수 없다.

Operator는 Operator Set에 opt-in하고 stake를 allocate하기 전에 AVS의 slashing 조건과 slashing 위험을 충분히 이해할 책임이 있다. 일단 allocate된 자금은 해당 AVS가 정한 어떤 조건에 따라서도 slashable이 될 수 있기 때문이다. 일반적으로 redistribution이 활성화된 경우 slash할 동기가 더 크다.
Redistributable Operator Sets는 더 높은 rewards를 제공할 수 있지만, 이는 증가한 slashing 위험과 함께 고려되어야 한다.

## AVS 개발자 대상

Operator Sets 설계에 대한 정보는 [Design Operator Sets](../../developers/howto/build/operator-sets/design-operator-set.md)를 참조한다.

## Operator 대상

Operator Sets에 allocate하는 방법은 [Allocate and Register to Operator Set](../../operators/howto/operator-sets.md)을 참조한다.
