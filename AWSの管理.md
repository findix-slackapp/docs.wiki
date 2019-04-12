# AWS CodeStarの管理
## メンバーの追加
［チーム］＞［チームメンバーを追加する］で追加
* ロールは寄稿者（Contributor）
* リモートアクセスは許可
### ユーザープロファイルへのパブリックキーの追加
1. 鍵を生成

`$ ssh-keygen`

2. AWS CodeStarにパブリックキーを設定
1で生成したパブリックキー（~/.ssh/id_rsa.pub）の内容を［チーム］＞「パブリック SSH キーを変更」で自分のパブリックキーを設定

参照：https://docs.aws.amazon.com/ja_jp/codestar/latest/userguide/how-to-add-ec2-key.html
## EC2に接続
`$ ssh ec2-user@［パブリックDNS］`


# コスト管理
[Cost Explorer](https://docs.aws.amazon.com/ja_jp/awsaccountbilling/latest/aboutv2/cost-explorer-what-is.html)でOK。 

ただし、プロジェクト単位に管理したい場合は、[コスト配分タグ](https://docs.aws.amazon.com/ja_jp/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)を使う必要がありそう。その場合、組織のマスターアカウントが必要になるので企画本部に相談。

