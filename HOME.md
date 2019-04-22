# ようこそ✨ SlackAppプロジェクトへ
## このWikiは？
SlackAppプロジェクトの全体ルールなどを記述します。プロジェクトに参加したら、まずはこちらをご覧ください。🙏 

## プロジェクトの目的は？
このプロジェクトの目的は、以下のとおりです。
1. Slackのアプリ開発をとおしてDevOpsな開発スタイルを体験する。
    - [DevOpsとは？](https://aws.amazon.com/jp/devops/what-is-devops/)
1. Slackのアプリ開発をとおして新しいスキルを習得する。
    - Pytyon、AI（チャットボット）、、etc
1. 開発したSlackのアプリで、社内のSlack上のコミュニケーションを盛り上げる。:tada:

## プロジェクトのルールは？
このプロジェクトの全体的なルールは、以下のとおりです。
- プロジェクト横断ルールは、[docsリポジトリ](https://github.com/findix-slackapp/docs)のWikiに書く。（このWiki。）
- 各リポジトリ固有のルールは、そのリポジトリのWikiに書く。
- 誰が何をやる（やった）か分かるように、なにかを（依頼）するときはチケット（card、issue、pullrequest）を作成し履歴を残す。
- プロジェクト横断チケットは、[こちらのKANBAN](https://github.com/orgs/findix-slackapp/projects/1)で管理する。
- 各リポジトリ固有のチケットは、そのリポジトリのKANBANで管理する。

## プロジェクトに参加して、まずやることは？
プロジェクトに参加した**メンバー**は、まずは以下を行ってください。作業完了報告はSlackの#prj-slackappチャンネルで。
1. GitHubの準備
    1. **メンバー**が、GitHubのアカウントを作理、アカウント名を**管理者**に伝える。
    1. **管理者**が、そのメンバーをfindix-slackappに招待する。
    1. **管理者**が、そのメンバーをfindix-slackappのallチームに追加する。
1. AWSの準備
    1. **管理者**が、AWSのIAMユーザーを追加し招待メールを送る。手順は[[こちら|https://github.com/findix-slackapp/docs/wiki/AWS%E3%81%AE%E7%AE%A1%E7%90%86#iam%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%81%AE%E8%BF%BD%E5%8A%A0]]。
    1. **管理者**が、AWSのCodeStarの各プロジェクトに、そのIAMユーザーを追加する。手順は[[こちら|https://github.com/findix-slackapp/docs/wiki/AWS%E3%81%AE%E7%AE%A1%E7%90%86#aws-codestar%E3%81%AE%E7%AE%A1%E7%90%86]]。
    1. **メンバー**が、招待メールに従いAWSにログインする。
1. 開発環境の構築
    1. **メンバー**が、ローカルの開発環境を構築する。手順は[[こちら|ローカル開発環境構築]]。
1. HelloWorldの改修
    1. **メンバー**が、試しにHelloWorldボットをエンハンスしてみる。手順は[[こちら|改修手順]]。

## 備忘録
以下、必要に応じて参照ください。
- [[AWSまわりの管理ルール|AWSの管理]] 
