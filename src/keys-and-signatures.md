
EigenLayer 생태계에서 signature는 작업의 무결성과 진위성을 보장하는 데 핵심적인 역할을 한다.
Signature는 특정 주소가 자신의 private key로 주어진 메시지(예: 문자열 값)에 서명했음을 암호학적으로 확인한다.

:::warning
부실한 키 관리는 operator 손상, 네트워크 중단, 금전적 손실로 이어질 수 있다. 키 관리 모범 사례는
[Institutional Operators](../operators/howto/managekeys/institutional-operators.md)와
[Solo Stakers](../operators/howto/managekeys/solo-operators.md) 문서에서 다룬다.
:::

## Operator Keys (Operator 키)

Operator는 두 종류의 키를 가진다:
* EigenLayer 코어 contract에 인증할 때 사용하는 단일 Operator key.
* AVS용 메시지 서명을 위한 다수의 AVS keys.

:::warning
보안 모범 사례로 Operator는:
* Operator key를 AVS signing key로 재사용하지 않아야 한다.
* Ethereum staker이기도 하다면, EigenLayer 작업에 자신의 Ethereum key를 재사용하지 않아야 한다.
* AVS마다 서로 다른 키를 사용해야 한다.
:::

Operator key는 ECDSA key여야 하며, EigenLayer 등록, Operator 파라미터 변경, staker의 강제 undelegation 등에 사용된다.

EigenLayer 코어 contract와의 상호작용은 항상 [eigenlayer-cli](https://github.com/Layr-Labs/eigenlayer-cli)나 다른 operator 자체 도구를 통해 진행한다.

Operator key는 어떤 AVS 소프트웨어에도 로드하지 않는다. AVS contract 위에서 프로그램적으로 트리거되는 작업을 인증할 때는
Operator key가 아니라 AVS key를 사용한다.

키 관리 모범 사례에 대한 자세한 정보는 [Key Management Best Practices for Node Operators](../operators/howto/managekeys/institutional-operators.md)를 참조한다.

## AVS Signing Keys (AVS 서명 키)

AVS keys는 Operator가 운영하는 AVS 소프트웨어가 AVS용 메시지에 서명하는 데 사용된다. 필요한 AVS key 종류는 AVS가 지정하며, 가장 일반적으로
BN254가 쓰인다.

## BLS와 ECDSA Signature 종류

EigenLayer에서 주로 사용되는 signature 종류는 BLS12-381 (Boneh-Lynn-Shacham), BN254 (Barreto-Naehrig), ECDSA (Elliptic Curve Digital Signature Algorithm)이다.

| Feature                   | BLS12-381                                                              | BN254                                                                 | ECDSA                                                                 |
|:--------------------------|:-----------------------------------------------------------------------|:----------------------------------------------------------------------|:----------------------------------------------------------------------|
| **Signature Size**        | 48 bytes (BLS12-381 curve)                                             | 32 bytes (BN254 curve)                                                | ~64 bytes (secp256k1)                                                 |
| **Key Size**              | 32 bytes                                                               | 32 bytes                                                              | 32 bytes                                                              |
| **Signature Aggregation** | native aggregation 지원. 다수 signature를 단일 연산으로 처리 | native aggregation 지원. 다수 signature를 단일 연산으로 처리 | native하게 aggregate되지 않음. 각 signature를 개별 검증 |
| **Gas Cost in Ethereum**  | 단일 signature는 더 비싸지만 aggregate된 경우 더 저렴 | BLS12-381보다 저렴 | 초기에는 저렴하나 signature가 늘수록 증가 |

Pectra 업그레이드 전까지는 BN254가 더 저렴한 옵션이다. 업그레이드 이후에는 더 안전한 BLS12-381 signature 검증 비용이 줄어들어, 개발자가 이 더 저렴하고 안전한 signature 종류로 마이그레이션하는 것이 가능해진다.

BLS가 제공하는 native aggregation은 다수 operator signature를 하나로 결합해 onchain 저장 요구량, 검증 시간, gas cost를 줄인다. BLS signature는 aggregator 엔터티를 포함하는 다소 복잡한 구현을 요구한다.
저장, 검증 시간, gas cost 절감을 고려하면 프로덕션 시스템에서는 BLS signature 사용을 권장한다.

**Note:** [eigenlayer-middleware v0.2.1](https://github.com/Layr-Labs/eigenlayer-middleware/releases/tag/v0.2.1-mainnet-rewards) 시점 기준, [ECDSAServiceManagerBase contract](https://github.com/Layr-Labs/eigenlayer-middleware/blob/v0.2.1-mainnet-rewards/src/unaudited/ECDSAServiceManagerBase.sol)는 아직 완전한 audit이 끝나지 않았다. 이 상태는 변경될 예정이므로 가장 최근 release를 확인한다.