---
title: "Ignite 2026 の振り返り: チームと連携する AI エージェントを構築する"
date: 2026-12-25 11:34
tags:
  - Copilot in Teams
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "1.0.0"
  source_url: https://devblogs.microsoft.com/microsoft365dev/ignite-2026-recap-building-ai-agents-that-work-with-your-team/
---
※ この記事は、[Ignite 2026 recap: building AI agents that work with your team](https://devblogs.microsoft.com/microsoft365dev/ignite-2026-recap-building-ai-agents-that-work-with-your-team/) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

Microsoft Ignite 2026 で、Teams Agent Platform チームの Natalie、Umang、Ricky は、AI エージェントが Microsoft Teams 内でチームメイトとして連携するときに開発者が構築できる機能を紹介しました。チームが意思決定を行い、業務を遂行する会話の中で利用できます。発表内容の一覧については、[Ignite feature release blog](https://devblogs.microsoft.com/microsoft365dev/new-capabilities-for-building-digital-teammates-in-microsoft-teams/)を参照してください。

### 会話に参加するエージェント

多くの AI エージェントは、1 人の利用者とアシスタントが会話するように設計されています。一方、業務はチャネル、会議、共有ドキュメントで行われます。Teams は、開発者がこれらの場所でエージェントを構築するためのプラットフォームを提供します。エージェントはディスカッションを追跡し、適切なスレッドで返信し、リアクションでリクエストを確認し、ソースを引用し、レビューや承認が必要なユーザーに個別メッセージを送信できます。

セッションでは、バグを調査するチームが Teams チャネルから直接 GitHub Copilot に支援を依頼するデモを紹介しました。エージェントはディスカッションを読み取り、接続されたリポジトリで原因を特定し、コードを修正し、テストを実行し、プルリクエストを作成し、進捗状況を同じスレッドに投稿しました。

### テキストを超える: Teams のインタラクティブな利用体験

別のデモでは、製品発売の準備をするチームを紹介しました。エージェントは各市場の発売準備状況を評価し、ミュンヘンの在庫は必要量の 57% しかないとフラグを付けました。チームは Seattle から在庫を移動する案を検討しました。エージェントは発売計画を作成し、チームの残りのメンバーに共有する前に、個別にレビューできるようにしました。

この利用体験では、パブリック プレビューの[HTML ウィジェット](https://learn.microsoft.com/microsoftteams/platform/html-widgets/send-html-widgets)を使用しています。チャート、地図、表、インタラクティブなコントロールを Teams の会話に取り込めます。エージェントはデータとビジネス ロジックを提供し、ウィジェットを利用して利用者が操作できます。

### 業務を理解するエージェント

有用なチームメイトには、現在の会話以外で起きていることを把握する必要があります。あるデモでは、財務監査エージェントが Work IQ を使用し、チャット、チャネル、会議にまたがる未処理の支払い問題を追跡し、承認用の委員会プレゼンテーションを更新しました。

また、agentic usersについても説明しました。agentic users はエージェントに Microsoft Entra ID を付与します。agentic users は会社のディレクトリに表示され、独自のメールボックスを持ち、Microsoft 365 全体で作業できるほか、管理者がアクセスを管理し、操作を監視できます。

### 独自のデジタル チームメイトを構築する

Ricky Castaneda は、セッションの最後にエージェントをライブで構築しました。GitHub Copilot、Teams SDK、Teams CLI を使用し、Zava Helper を作成して、新しい[Socket Mode プレビュー](https://learn.microsoft.com/microsoftteams/platform/developer-announcements)で Teams に接続しました。パブリック HTTPS エンドポイントを設定する必要はありませんでした。セッションの終了時には、Teams チャネルで実行され、会話を要約し、Adaptive Card でアクション項目を追跡し、タスクを更新した利用者に個別確認を送信しました。

## 継続的に構築する

Teams SDK、CLI、サンプル、ドキュメントは次の場所で確認できます。 [teams.dev](https://developer.microsoft.com/microsoft-teams)

質問したり、構築中の内容を共有したりするには、Teams Agent Developers コミュニティへ参加してください。 [aka.ms/Teams/DevCommunity](http://aka.ms/Teams/DevCommunity)

[Microsoft Reactor](https://developer.microsoft.com/reactor/series/S-1736/)でオンライン Dev Camp の録画を視聴し、Microsoft Teams で共同作業する AI チームメイトの構築方法を確認できます。
