# IAMユーザーの追加
IAMコンソールから追加する。手順は、[こちら](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/id_users_create.html#id_users_create_console)。
* ユーザ名：メールアドレスを設定する。
* AWSアクセスの種類：**AWSマネジメントコンソールへのアクセス**（パスワードを使用）を選択。
    * パスワード関係のオプションはデフォルトのまま
* アクセス権限：**Developers**グループを選択。
* タグ：なし


# AWS CodeStarの管理
## メンバーの追加
［チーム］＞［チームメンバーを追加する］で追加
* ロールは寄稿者（Contributor）
* リモートアクセスは許可
## アクセスキーの作成
[IAM] ＞ [ユーザー] ＞ [ユーザー選択] ＞ [認証情報] ＞ [アクセスキーの作成]
## 認証情報の設定
https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/cli-configure-files.html
## ユーザープロファイルへのパブリックキーの追加
1. 鍵を生成

`$ ssh-keygen`

2. AWS CodeStarにパブリックキーを設定
1で生成したパブリックキー（~/.ssh/id_rsa.pub）の内容を［チーム］＞「パブリック SSH キーを変更」で自分のパブリックキーを設定

参照：https://docs.aws.amazon.com/ja_jp/codestar/latest/userguide/how-to-add-ec2-key.html
## EC2に接続
`$ ssh ec2-user@［パブリックDNS］`
## CodeDeployに失敗したときの対処方法
1. EC2に接続して詳細なログ「/var/log/aws/codedeploy-agent/codedeploy-agent.log」を確認する
2. 原因不明な場合以下を試してみる

> Stop the code deploy agent - sudo service codedeploy-agent stop

> clear all deployments under /opt/codedeploy-agent/deployment-root

> Restart the code deploy agent - sudo service codedeploy-agent start

# ログをCloudWatchに連携
## EC2にCloudWatch Agentをインストール
`$ sudo yum install -y awslogs`
## リージョンを設定
`$ sudo vi /etc/awslogs/awscli.conf`
```
[plugins]
cwlogs = cwlogs
[default]
region = ap-northeast-1
```
## 収集するログの設定を追加
`$ sudo vi /etc/awslogs/awslogs.conf`
```
[/var/log/slackbot-stdout.log]
log_group_name = chiemi/slackbot-stdout-log
log_stream_name = {instance_id}-slackbot-stdout-log
file = /var/log/slackbot-stdout.log
datetime_format = [%a %b %d %H:%M:%S %Y]
initial_position = start_of_file
buffer_duration = 5000
```
[CloudWatch Logs エージェントのリファレンス](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/logs/AgentReference.html)

# コスト管理
[Cost Explorer](https://docs.aws.amazon.com/ja_jp/awsaccountbilling/latest/aboutv2/cost-explorer-what-is.html)でOK。 

ただし、プロジェクト単位に管理したい場合は、[コスト配分タグ](https://docs.aws.amazon.com/ja_jp/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)を使う必要がありそう。その場合、組織のマスターアカウントが必要になるので企画本部に相談。

