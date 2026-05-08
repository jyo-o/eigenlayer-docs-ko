
appointee는 특정 contract의 특정 함수에 대해 다른 account처럼 동작하며, account에 세분화된 접근 제어를 부여한다.

admin(또는 admin이 설정되지 않은 경우 account)은 appointee에게 지정된 contract의 특정 함수 접근 권한을 부여할 수 있다.
appointee는 여러 함수나 contract에 대한 접근 권한을 받을 수 있다.

키 rotation을 수행하려면, admin이 동일한 권한 집합을 가진 새 appointee 주소를 만들고 기존 appointee 주소의 접근을 취소한다.
아래 그림은 appointee 주소를 어떻게 rotate할 수 있는지 보여준다.

<img src="../assets/uam/uam-rotate-appointees.svg" width="100%"
style=" margin: '50px'">
</img>

appointee의 권한은 개별적으로 추가하고 제거해야 한다. 특정 appointee의 권한을 일괄 추가, 특정 appointee의 모든 권한을 일괄 제거,
특정 함수에 appointee를 일괄 추가, 또는 특정 함수의 모든 appointee를 제거하는 함수는 없다.

appointee 추가 및 제거 방법은 다음을 참조한다:
* Developer: [Add and Remove Appointees](../../developers/howto/build/uam/dev-add-remove-appointees.md)
* Operator: [Add and Remove Appointees](../../operators/howto/uam/op-add-remove-appointees.md)


