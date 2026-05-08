
## AVS란?

AVS는 offchain 작업이 cryptoeconomic 보장으로 검증·집행 가능한 onchain 약속으로 이어지는 서비스다.

AVS는 offchain과 onchain 구성 요소를 가지며, onchain 구성 요소는 EigenLayer contract와 상호작용한다.

AVS를 빌드한다는 것은 곧 cryptoeconomic 루프를 빌드한다는 의미다:
1. Operator가 약속을 한다
2. 그 약속은 검증 가능하다
3. 올바른 행위는 보상받는다
4. 부정 행위는 입증되고 처벌될 수 있다
5. 부정 행위로 손해를 입은 당사자는 보상받을 수 있다

## EigenLayer가 제공하는 것

EigenLayer는 cryptoeconomic 루프를 구현하기 위한 onchain 프로토콜 구성 요소를 제공한다.

| Action                                           | EigenLayer Component                                   |
|--------------------------------------------------|--------------------------------------------------------|
| Operator가 약속을 한다                       | Operator Set에 가입하고 stake를 allocate                |
| 그 약속이 검증 가능하다                 | CertificateVerifier와 Operator Stake Table           |
| 올바른 행위가 보상받는다                     | Rewards 프레임워크                                      |
| 부정 행위가 입증되고 처벌된다          | Slashing 메커니즘과 ejection 같은 기타 페널티 |
| 부정 행위로 손해 입은 당사자가 보상받는다 | Redistribution                                         |


또한 EigenLayer는 멀티체인 배포와 키 관리를 위한 onchain 인프라를 제공한다.

| Action                                        | EigenLayer Component                                   |
|-----------------------------------------------|--------------------------------------------------------|
| 여러 체인에 배포                  | Multichain Verification 프레임워크                      |
| 안전한 키 회전, 폐기, 복구 | User Access Management (UAM)                           |
