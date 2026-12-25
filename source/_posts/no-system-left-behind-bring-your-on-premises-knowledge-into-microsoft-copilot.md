---
title: "システムを置き去りにしない: オンプレミスのナレッジを Microsoft Copilot に取り込む"
date: 2026-12-25 11:22
tags:
  - Microsoft Copilot
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "1.0.0"
  source_url: https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/no-system-left-behind-bring-your-on-premises-knowledge-into-microsoft-copilot/4579444
---
※ この記事は、[No system left behind: bring your on-premises knowledge into Microsoft Copilot](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/no-system-left-behind-bring-your-on-premises-knowledge-into-microsoft-copilot/4579444) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

## Copilot コネクタがファイアウォール内のシステムにアクセスする仕組み

AI の有用性は、参照できるナレッジに左右されます。多くの大規模組織では、ナレッジのかなりの部分がクラウドへ移行していません。エンジニアリング チームはセルフホスト型の Confluence wiki に製品ドキュメントを保存しています。財務、品質、法務チームはそれぞれ独自のネットワーク ファイル共有を運用し、長年蓄積された手順、契約、監査記録を保存しています。基幹業務データは SQL Server と Oracle データベースにあり、すべてのリリース履歴は Jira Data Center に保存されています。

これは特殊な例ではありません。Gartner は、2027 年までに組織の 90% がハイブリッドクラウド アプローチを採用すると予測しています[1](https://www.gartner.com/en/newsroom/press-releases/2024-11-19-gartner-forecasts-worldwide-public-cloud-end-user-spending-to-total-723-billion-dollars-in-2025)。ほとんどの大企業にとって、最も価値が高いナレッジの大部分は今後もオンプレミスに保存されます。しかし、アクセスできない AI アシスタントでは、それらのナレッジを活用できません。

Microsoft のコミットメントはシンプルです。Microsoft Copilot は、レガシー システムや、日常的に依存しているオンプレミス システムを含め、ビジネスにとって重要なすべてのエンタープライズ システムで利用できる必要があります。No system left behind。

## オンプレミスを選ぶ理由と、それを尊重する理由

システムをオンプレミスに保持するのは、単なる慣習が理由であることはほとんどありません。これは意図的な選択であり、通常は正当な理由があります。

- **規制と監査:** 銀行、医療機関、防衛関連企業、公共機関は、データの保存場所やインフラストラクチャにアクセスできる人を定めるデータ所在や監査ルールに従っています。
- **セキュリティと制御:** 一部の環境はインターネットから隔離されているか、設計上機密扱いされています。また、最も機密性の高い知的財産を独自のファイアウォール内に保持している環境もあります。2025 Thales Cloud Security Study では、IT とセキュリティの専門家の 55% が、オンプレミス環境よりクラウド環境の方がセキュリティを確保するのが複雑だと回答しました[2](https://cpl.thalesgroup.com/about-us/newsroom/thales-2025-cloud-security-study-reveals-ai-tool-sprawl-security-gap)。
- **長年のカスタマイズ:** カスタム ワークフロー、フィールド、プラグイン、統合は、再設計しなければ移行できません。
- **時間とコスト:** 大規模かつ基幹業務に関わるシステムの移行には、何年もの期間、予算、再教育が必要です。また、移行中に業務を停止することはできません。

多くのエンジニアリング組織や IT 組織にとって、Jira Data Center はすべてのリリース、インシデント、変更要求を記録するシステムです。広範にカスタマイズされ、コンプライアンスや変更管理のプロセスに組み込まれていることがよくあります。チームは自ら運用することで、欠陥履歴、セキュリティ チケット、リリース データを独自の境界内に保存しています。しかし、ソフトウェア ベンダーの多くが、新しい AI 機能をクラウド版だけで提供するようになっています。そのため、セルフマネージドのお客様は、ベンダーのタイムラインに合わせて移行するか、AI を利用しないかという厳しい選択を迫られています。

Microsoft はそのような選択を強いるものではないと考えています。Copilot コネクタは、システムが現在ある場所に対応します。コンテンツはソース システムに残り、アクセス許可も引き継がれ、すべての接続はネットワーク内部から開始します。システムをどこで実行するかはお客様が決定します。

## ナレッジは複数の場所に存在する

グローバルなエンジニアリングおよび製造企業を例にします。数千のコンポーネントに関する製品ドキュメントは、複数の国にいるエンジニアリング チームが管理する Confluence Data Center に保存されています。Confluence オンプレミス コネクタを使用すると、エンジニアは Copilot にコンポーネントの承認済み素材やテスト履歴を確認し、現在の仕様ページに基づいた回答とソースへのリンクを取得できます。

また、各部門が独自のファイル共有を運用する Fortune 500 の消費財企業も考えてみます。財務部門は締め処理チェックリストやポリシーを、サプライ チェーン部門はサプライヤー契約を、品質部門は検査手順を、マーケティング部門はブランド ガイドラインを保存しています。各共有には、長年にわたって設定された独自のアクセス許可があります。File share コネクタを使用すると、Copilot はこれらの情報を 1 つの回答にまとめられます。利用者には、共有ですでに開けるファイルだけが表示されます。

すべてでパターンは同じです。回答は存在しますが、多くの場合、一般的なエンタープライズ AI がアクセスできないシステムに存在します。そのため、クエリできない状態になります。Copilot を使用すると、オンプレミス コネクタでそのシステムへアクセスできるようになります。

## チームがすでに使用するシステムから回答を取得する

組織内のすべてのチームは、エンジニアリング仕様、品質手順、財務ポリシー、リリース履歴など、オンプレミスに存在するナレッジに依存しています。オンプレミス Copilot コネクタを使用すると、利用者は Copilot に平易な言葉で質問し、ソースへのリンク付きで、すでに閲覧権限があるコンテンツだけに基づいた 1 つの回答を取得できます。移行プロジェクトも、データの保存場所の変更も、IT が管理する新しいサイロも必要ありません。

Microsoft は、エンタープライズで最も利用されているオンプレミス システム向けに、構築済みの Copilot コネクタを提供しています。

| System | チームが確認する内容 | Copilot コネクタ |
|---|---|---|
| Windows ネットワーク ファイル共有 | NTFS と共有アクセス許可を適用した文書、スプレッドシート、プレゼンテーション、PDF | File share |
| Confluence Server または Data Center | wiki のページとスペース | Confluence on-premises |
| Jira Server または Data Center | Issue、コメント、プロジェクト履歴 | Jira Data Center |
| SharePoint Server | オンプレミス ファーム上のサイト、ページ、文書 | SharePoint Server |
| Microsoft SQL Server および Oracle | 行レベルのアクセス許可を適用してクエリで選択したレコード | Microsoft SQL Server、Oracle SQL |
| 内部 Web サイト | イントラネットと内部 Web ページ | Enterprise websites (on-premises) |
| GitHub Enterprise Server、GitLab Self-Managed | Issue、pull request または merge request、プロジェクト ナレッジ | GitHub Server、GitLab Server |

完全な一覧は [Copilot Connectors Gallery](https://learn.microsoft.com/microsoft-365/copilot/connectors/connectors-gallery)で確認できます。

## 仕組み

すべてのオンプレミス コネクタは、ネットワーク内のサーバーにインストールする Windows サービスである Microsoft Graph コネクタ エージェントを通じて実行されます。スループットを最大化するには、データ ソースの近くにエージェントを配置するのが適しています。エージェントは、システムと Microsoft 365 の間にあるセキュリティで保護されたブリッジです。

**これが意味すること**

- **アクセス許可が尊重されます。** オンプレミス システムのアクセス制御 (ACL) は Copilot に引き継がれるため、利用者はソース システムですでに開けるコンテンツだけを確認できます。
- **データは Microsoft 365 テナントの境界内でセキュリティを保たれます。** インデックス化されたコンテンツはテナントに保存され、Microsoft 365 データの残りと同じセキュリティ、コンプライアンス、プライバシーの確約によって保護されます。
- **ファイアウォールに穴を開ける必要はありません。** エージェントはアウトバウンドの暗号化接続だけを行うため、インバウンド ポートを開いたり、内部システムをインターネットに公開したりしません。

*図 1. オンプレミス システムが Microsoft Copilot に接続する方法の概要。*

1. データ ソースにアクセスできる Windows サーバーにエージェントをインストールし、Microsoft 365 テナントに登録します。
2. Microsoft 365 管理センターで接続を作成し、エージェントを選択し、エージェントがソースを読み取るために使用する資格情報を指定します。
3. エージェントはソースからコンテンツとアクセス許可を読み取り、テナント内の Microsoft Graph インデックスに送信します。ファイル サーバーからファイルを移動またはコピーすることはありません。検索に必要なテキストとメタデータを抽出し、各アイテムのアクセス許可とともに送信します。
4. Copilot Chat、Copilot Search、エージェントはこのコンテンツを利用でき、利用者はソース システムで閲覧が許可されたコンテンツだけを確認できます。

すべての接続は HTTPS を通じてネットワーク内部から開始します。インバウンド ファイアウォール ポートを開いたり、内部システムをインターネットに公開したりしません。アウトバウンド トラフィックを制限している場合は、Microsoft Learn に記載された信頼済み Microsoft エンドポイントと IP アドレス範囲の短い一覧を許可します[3](https://learn.microsoft.com/microsoft-365/copilot/connectors/connector-agent#recommended-configuration)[4](https://learn.microsoft.com/microsoft-365/enterprise/microsoft-365-endpoints)。

この設計は重要です。一部のエンタープライズ AI ツールは、ファイアウォールをクラウドへ開くか、環境へプライベート ネットワーク リンクを構築することで、オンプレミス システムにアクセスします。Copilot コネクタを使用する場合、ネットワーク外の環境が接続を開始することはありません。

## セキュリティと制御はお客様自身が維持する

オンプレミス コンテンツを Copilot に取り込んでも、制御を失うわけではありません。

- 接続はアウトバウンド専用で HTTPS を通じて暗号化され、信頼済み Microsoft エンドポイントだけを使用するため、インバウンド ファイアウォール ポートを開かず、内部システムをパブリック インターネットに公開しません。
- アクセス許可は引き継がれます。Copilot はソース システムのアクセス制御を尊重します。ファイル共有の NTFS アクセス許可、Confluence のスペース アクセス許可、データベースの行レベルルールなどが対象です。
- コネクタのコンテンツは Microsoft 365 テナントのリージョンに保存され、Microsoft Graph を通じてアクセスしたプロンプト、応答、データは基盤モデルのトレーニングには使用されません。
- 展開は管理者が制御します。管理者は作成する接続を選択し、全員に利用可能にする前に特定のユーザーやグループで各接続をパイロットできます。

## 試してみる: チーム向けプロンプト

オンプレミス ソースを接続したら、利用者は Copilot に平易な言葉で質問できます。ソース名は組織の名前に置き換えてください。

| チーム | 必要な情報 | プロンプト例 |
|---|---|---|
| エンジニアリング | 製品 wiki の仕様を検索 | _承認済みの素材とテスト要件は X200 ハウジングについて何ですか。Confluence 製品ドキュメントを使用し、ソース ページをリンクしてください。_ |
| 品質 | 手順のバージョンを比較 | _Quality ファイル共有にあるサプライヤー検査手順の 2025 年版と 2026 年版で、何が変更されましたか。_ |
| サポート | 過去の Issue から学習 | _この顧客エスカレーションと類似する Jira Issue を見つけ、それぞれの解決方法を要約してください。_ |
| 財務 | 操作前にポリシーを確認 | _Finance ファイル共有にある旅行および経費ポリシーでは、海外出張の承認について何と記載されていますか。_ |
| 全員 | イントラネットから簡単な回答を取得 | _ラボ予約システムへのアクセスをリクエストするにはどうすればよいですか。社内 IT ヘルプサイトを確認してください。_ |

*プロンプトは例です。結果は接続されたソース、各接続の構成、アクセス許可によって異なります。*

## 始める

1. 接続するオンプレミス システムについて、Copilot コネクタ ギャラリーを確認します。
2. Microsoft Graph コネクタ エージェントを、それらのシステムにアクセスできる Windows サーバーにインストールします。[このリンク](https://aka.ms/gca)を使用して GCA をダウンロードしてインストールします。
3. アウトバウンド トラフィックを制限している場合は、エージェント ドキュメントに記載された Microsoft エンドポイントを許可します。
4. Microsoft 365 管理センターで各接続を作成し、エージェントを選択してデータ ソースに対して認証します。

Microsoft Learn の詳細:

- [Microsoft Copilot コネクタの概要](https://learn.microsoft.com/microsoft-365/copilot/connectors/overview)
- [Microsoft Graph コネクタ エージェント](https://learn.microsoft.com/microsoft-365/copilot/connectors/connector-agent)
- [Copilot コネクタ ギャラリー](https://learn.microsoft.com/microsoft-365/copilot/connectors/connectors-gallery)
- [Microsoft Copilot のデータ、プライバシー、セキュリティ](https://learn.microsoft.com/microsoft-365/copilot/microsoft-365-copilot-privacy)

組織のナレッジは長年かけて蓄積され、その多くはオンプレミスにあります。Copilot コネクタを使用すると、Microsoft Copilot 内でそれらを連携させられます。No system left behind.

## 参照

1. Gartner、「Gartner Forecasts Worldwide Public Cloud End-User Spending to Total $723 Billion in 2025」、プレスリリース、2024 年 11 月 19 日: [https://www.gartner.com/en/newsroom/press-releases/2024-11-19-gartner-forecasts-worldwide-public-cloud-end-user-spending-to-total-723-billion-dollars-in-2025](https://www.gartner.com/en/newsroom/press-releases/2024-11-19-gartner-forecasts-worldwide-public-cloud-end-user-spending-to-total-723-billion-dollars-in-2025)
2. Thales、2025 Cloud Security Study、2025 年 6 月 30 日: [https://cpl.thalesgroup.com/about-us/newsroom/thales-2025-cloud-security-study-reveals-ai-tool-sprawl-security-gap](https://cpl.thalesgroup.com/about-us/newsroom/thales-2025-cloud-security-study-reveals-ai-tool-sprawl-security-gap)
3. Microsoft Learn、Microsoft Graph コネクタ エージェント (ネットワーク要件): [https://learn.microsoft.com/microsoft-365/copilot/connectors/connector-agent](https://learn.microsoft.com/microsoft-365/copilot/connectors/connector-agent#recommended-configuration)
4. Microsoft Learn、Microsoft 365 URL と IP アドレス範囲: [https://learn.microsoft.com/microsoft-365/enterprise/microsoft-365-endpoints](https://learn.microsoft.com/microsoft-365/enterprise/microsoft-365-endpoints)
