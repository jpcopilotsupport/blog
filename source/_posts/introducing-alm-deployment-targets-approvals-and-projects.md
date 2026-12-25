---
title: "ALM のデプロイ ターゲット、承認、プロジェクトを導入"
date: 2026-12-25 11:39
cover: cover.png
tags:
  - Copilot Development
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "3.0.0"
  source_url: https://techcommunity.microsoft.com/blog/copilot-managed-runtime-blog/introducing-alm-deployment-targets-approvals-and-projects/4582420
---
※ この記事は、[Introducing ALM deployment targets, approvals, and projects](https://techcommunity.microsoft.com/blog/copilot-managed-runtime-blog/introducing-alm-deployment-targets-approvals-and-projects/4582420) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

Copilot Managed Runtime (CMR) は、チームが作成したアプリを、IT 部門が信頼できる管理されたアプリへ移行する基盤を提供します。本番環境でアプリが使用されている場合、開発チームは本番環境の利用者に影響を与えずに次のバージョンを安全にリリースする必要があります。本記事では、CMR のソフトウェア開発ライフサイクル (SDLC) を管理しやすくする、いくつかの新しい Application Lifecycle Management (ALM) 機能を紹介します。

- **デプロイ ターゲット:** 本番環境へ変更を反映する前に、アプリの隔離されたインスタンスで変更をテストできます。
- **承認:** 本番環境で人によるレビューと承認が必要な場合に使用します。
- 新しい**デプロイ履歴**の利用画面: デプロイされたすべてのバージョンを表示および管理できます。

すべての機能は、企業規模の ALM を管理する業界標準の Git を基盤とします。

これらの機能に対応するため、およびリポジトリで複数のアプリをサポートする準備として、単一アプリを**プロジェクト**へ移行することを発表します。設定情報を更新してプロジェクト機能を利用するには、設定更新の一度限りの簡単なアップグレードが必要です。また、プロジェクトのデザイン タイム アクセスにおける Owner、Contributor、Reader の**役割**を明確に定義しました。

CMR ALM をシンプル、透明、信頼性の高いものとして維持することを目指しています。本戦略の一部として、開発、テスト、本番環境を同じ環境ガバナンス境界内でサポートします。今回のリリースで、この構想を実現します。また、環境間で作業することにも優れた理由があり、来年さらに詳細を共有する予定です。

これらの機能は、最新バージョンの CMR CLI で利用できます。Copilot の各利用画面では来年初めに利用可能になる予定です。CLI を今すぐ更新してください。`https://aka.ms/cmr/install-cli`

**ms -v** を実行し、バージョン 1.2.0 以降であることを確認してください。組織によっては利用開始を遅らせる場合があります。

## デプロイ ターゲット

現在、選択肢は 2 つです。dev preview で作成したアプリを実行するか、既存の利用者すべてに影響を与える可能性のある本番環境へデプロイするかです。その間の選択肢はありません。

**ms project add target --name "test"** コマンドを使用すると、prod に加えて、名前付きの test デプロイ ターゲットを追加できます。両者はほぼ同じですが、アプリのプレイ URL の末尾に **/target/test** が付きます。既定では、接続参照を含むすべてのリソースが本番環境と同じになるため、本番環境とほぼ同じ利用体験を得られます。各デプロイ ターゲットには、テスト実行に参加するユーザーを制御するための個別のユーザー一覧があります。

デプロイ ターゲットは既定で同じバックエンド リソースを使用しますが、デプロイ ターゲットごとに上書きできます。たとえば、本番アプリで本番データベースへの接続参照を使用し、テスト デプロイ ターゲットではテスト データベースに別の接続参照を使用できます。これは、**ms app override data-source** CLI コマンドで簡単に設定できます。

現在は固定の test ターゲットのみを提供していますが、将来は複数のデプロイ ターゲットをサポートする予定です。複数の Git ブランチにまたがる実験、的確なバグ修正など、あらゆる目的に対して安定したデプロイを作成できます。

## デプロイ承認

エンド ユーザーに変更が届く前に、別のユーザーが変更を確認することは一般的な方法です。CMR では、本番環境に対する人によるレビューを必須にできるようになりました。これによりコードの変更を慎重に確認でき、人および agent の貢献者が変更を本番環境へ直接反映できなくなります。

プロジェクト所有者は、**ms project add approval** コマンドで承認者を追加します。承認者には、個別のユーザーまたはグループを指定できます。設定後は、すべての本番環境へのデプロイで承認者の判断を待ちます。承認者は公開される正確なコミットを確認します。テスト ターゲットへのデプロイには承認が不要なため、開発者は迅速に作業を進めながら、本番環境を保護できます。

承認者一覧からは 1 人だけ対応すれば十分です。承認者にはメールで通知されます。その後、[Web ポータル](https://managedapps.cloud.microsoft/Operations)または CLI の **ms deployment approve** と **ms deployment reject** コマンドで承認または却下できます。ポータルには、承認が必要かどうかにかかわらず、**すべてのデプロイ履歴**が記録されます。承認が必要な場合は判断とコメントも記録されるため、管理者とプロジェクト チームが明確な記録を確認できます。承認は、プラットフォーム管理リポジトリと GitHub ホスト型リポジトリのどちらでも有効にできます。

## プロジェクト

プロジェクトは CMR の将来の基盤となります。現在は単一のアプリをサポートしていますが、近日中に複数のアプリ、agent、workflow を同じプロジェクトで連携させられるようになります。ディレクトリ内のファイルの観点では、次のようになります。

現在: 単一アプリ

プロジェクトへアップグレード後: 単一アプリ

来年: マルチアプリ

```text
MyApp
    ms.config.json
    … app source files …

MyProject
    ms.project.config.json
    ms.app.config.json
    … app source files …

MyProject
    ms.project.config.json

    App1
        ms.app.config.json
        … App1 source files …

    App2
        ms.app.config.json
        … App2 source files …
```

現時点での変更は、**ms.config.json** が **ms.project.config.json** と **ms.app.config.json** に分割されたことだけです。また、GUID を設定ファイルからプロジェクト サービス メタデータへ移す機会も活用しています。これにより、近い将来追加されるプロジェクトの環境間移動やコピーなどの機能が容易になります。

現在必要な作業は、アプリのリポジトリで **ms config upgrade** コマンドを実行することです。このコマンドで上記の変換を行います。変更をコミットしてプッシュしてください。

上位レベルで作業するための新しい **ms project** コマンドがあります。ほとんどのプロジェクトは現在 1 つのアプリを保持しているため、下位互換性の観点から、多くの **ms app** コマンドを **ms project** コマンドの代わりに使用できます。ただし、プロジェクトに単一のアプリしか含まれない場合のみです。2 つ目のアプリを追加した場合は、プロジェクトのセマンティクスを考慮し、プロジェクト コマンドを使用する必要があります。

## Owner、Contributor、Reader

プロジェクトの作業と承認を支援するため、デザイン タイムの役割を 3 つ定義しました。

- **Reader:** プロジェクト リポジトリ、詳細、リリース履歴への読み取り専用アクセス。Contributor または Owner ではない承認者向けです。
- **Contributor:** プロジェクト リポジトリへの書き込みアクセスを持ち、デプロイを開始できます。
- **Owner:** プロジェクト リポジトリへの書き込みアクセスを持ち、役割の割り当てやデプロイ ターゲットを含め、プロジェクトを管理できます。

役割は、プロジェクト Owner が **ms project assign** コマンドを使用して割り当てます。1 人のユーザーまたはセキュリティ グループに、複数の役割を同時に割り当てられます。

## 次のステップ

フィードバックをお待ちしています。ご意見は <https://aka.ms/cmr/feedback> に投稿してください。

詳細

- **プロジェクトの概要:** <https://learn.microsoft.com/copilot/managed-runtime/projects/overview>
- **プロジェクトの作成と管理:** <https://learn.microsoft.com/copilot/managed-runtime/projects/create-manage-projects>
- **承認の管理:** <https://learn.microsoft.com/copilot/managed-runtime/projects/deployment-approvals>
- **デプロイ履歴と承認を表示する Web ポータル:** <https://managedapps.cloud.microsoft/Operations>

