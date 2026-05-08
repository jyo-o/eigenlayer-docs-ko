
rewards를 claim하는 절차는 AVS Rewards와 Programmatic Incentives 양쪽이 동일하다. 즉, AVS Rewards와 Programmatic
Incentives 모두 EigenLayer 앱과 EigenLayer CLI에서 claimable rewards로 표시된다.

게시된 distribution root는 누적 적립금을 담고 있다. 즉, Staker와 Operator는 모든 root에 대해 일일이 claim할 필요가 없으며, 가장 최근 root에 대해 claim하면 아직 claim되지 않은 분량 전부가 claim된다.

rewards 설정 및 claim에 대한 정보는 다음을 참조한다:
* [Set Rewards Claimer](../../operators/howto/configurerewards/set-rewards-claimer.md)
* [Set Rewards Split](../../operators/howto/configurerewards/set-rewards-split.md)
* [Set PI Split](../../operators/howto/configurerewards/set-pi-split.md)
* [Claim Rewards using the CLI](../../operators/howto/claimrewards/claim-rewards-cli.mdx)
* [Claim Rewards using the App](../../restakers/restaking-guides/claim-rewards-app.md)
* [Batch Claim Rewards](../../operators/howto/claimrewards/batch-claim-rewards.md)
