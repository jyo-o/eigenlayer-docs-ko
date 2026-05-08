
admin은 자신을 임명한 원래 account를 대신해 admin 추가/제거를 포함한 모든 작업을 수행할 수 있다. 추가 admin을 만드는 것은
Operator의 키 rotation을 가능하게 하거나, cold key에 보관하는 백업 admin을 만들 수 있게 한다. 아래 그림은 appointee의 접근 권한을 유지한 채로 admin 주소를 어떻게 rotate할 수 있는지 보여준다.

<img src="../assets/uam/admin-key-rotation.svg" width="100%"
style=" margin: '50px'">
</img>

account에는 항상 최소 한 명의 admin이 있어야 한다. 한 번도 admin이 설정된 적이 없다면 초기 account 주소가 admin 역할을 한다.
superadmin 역할은 없다.

admin에게 함수나 contract의 부분 집합에 대한 접근만 부여할 수는 없다. admin은 admin에서 제거되지 않는 한 항상 전체 접근 권한을 가진다.
특정 admin에 대해 특정 함수나 contract 접근 권한만 제거할 수 없다.

admin 추가 및 제거 방법은 다음을 참조한다:
* Operator: [Add and Remove Admins](../../operators/howto/uam/op-add-remove-admins.md)
* Developer: [Add and Remove Admins](../../developers/howto/build/uam/dev-add-remove-admins.md)
