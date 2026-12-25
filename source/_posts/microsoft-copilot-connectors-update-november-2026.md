---
title: "Microsoft Copilot コネクタの更新: 2026 年 11 月"
date: 2026-12-25 11:25
cover: cover.png
tags:
  - Microsoft Copilot
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "6.0.0"
  source_url: https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/microsoft-copilot-connectors-update-november-2026/4580344
---
※ この記事は、[Microsoft Copilot Connectors Update: November 2026](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/microsoft-copilot-connectors-update-november-2026/4580344) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

組織の重要な業務は、CRM、IT サービス管理、プロジェクト管理ツール、調査データベース、基幹業務システムにまたがっています。Microsoft Copilot コネクタは、利用者がすでに持つアクセス許可に基づいて、重要なコンテンツを Microsoft Copilot に取り込みます。

今月のコネクタには、新しい機能が追加されました。Work IQ で利用できるほか、あらゆる agent から利用可能になります。また、質問への回答だけでなく操作も実行できます。さらに、よく利用されるエンタープライズ システムとして、Copilotforce を通じた Salesforce と ServiceNow が追加されました。管理者は、利用者に表示するコネクタをより細かく制御できます。

前月の更新については、[Microsoft Copilot コネクタの更新: 2026 年 10 月](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/microsoft-copilot-connectors-update-october-2026/4572240)を参照してください。

## 11 月の概要

- **Work IQ のコネクタ:** コネクタを一度セットアップすると、Microsoft Copilot 全体と、Microsoft Foundry、Copilot Studio、GitHub Copilot、ChatGPT、Claude、独自の harness など、任意の agent runtime の Work IQ API で利用できます。
- **操作を実行するコネクタ:** コネクタの書き込み操作が、Copilot Chat と Cowork で一般提供されました。Copilot に接続済みアプリのレコードを作成、更新、削除するよう依頼できます。各操作は実行前に利用者が確認し、承認します。
- **Copilotforce が利用可能:** Salesforce を Microsoft 365 Copilot で利用できる機能がパブリック プレビューになりました。事前構築済みの営業スキルが 39 を超え、Copilot Chat と Cowork でライブ CRM データを利用できます。
- **IT サービス管理向け ServiceNow:** 新しい管理者公開コネクタにより、リアルタイムのインシデントとリクエストを Copilot と Cowork に取り込み、利用者が操作できます。
- **400 を超えるコネクタ:** カタログには Salesforce、Snowflake、Jira、Databricks、Sage、ServiceNow、Moody's、Azure DevOps、Box、LSEG、FactSet など、多くのサード パーティ コネクタが含まれます。[Copilot Plugin Catalog](https://www.microsoft.com/en-us/copilot/features/plugins/explore)で確認できます。
- **Chat ユーザー向け Plugin store:** すべての Chat ユーザーは、Plugin store からコネクタを直接検索、取得、認証できます。
- **法務・ソフトウェア コネクタの追加:** 22 件の新しいコネクタに加え、PubMed と ClinicalTrials.gov の回答精度が向上しました。
- **管理者の制御強化:** 新しいコネクタは既定で無効にでき、一括ブロック、グローバル ステージング、コネクタごとのロールアウト、可視性制御、メール通知を利用できます。
- **開発者とセキュリティ チーム向け:** パラメーター化された MCP サーバー URL、MCP サーバー向け固定エグレス IP、Chat、Word、Excel、PowerPoint、Cowork にまたがるサインインを提供します。

## 利用者と agent が作業するあらゆる場所でコネクタを利用

### Work IQ のコネクタ

Copilot コネクタは、Work IQ と Microsoft IQ を Microsoft 365 の外へ拡張します。カスタム agent は、Microsoft 365 の職場コンテキストと、接続済みエンタープライズ システムのビジネス データおよびワークフローを組み合わせられます。

- **セットアップは一度だけ、どこでも利用可能:** 利用者はソースを一度接続するだけで、Microsoft 365 Copilot の各利用画面と、Microsoft Foundry、Copilot Studio、GitHub Copilot、ChatGPT、Claude、カスタム harness など、任意の agent runtime の Work IQ API で利用できます。各 runtime ごとに別のコネクタ設定やサインインは不要です。管理者は Microsoft 365 管理センターと Agent 365 の一か所で管理できます。
- **同期コネクタとフェデレーション コネクタの両方:** MCP、A2A、RESTを含むすべての Work IQ インターフェイスで利用できます。Work IQ APIには 2 種類のツールがあります。コネクタは両方に対応します。
- **Copilot tools:** Microsoft 365 Copilot を呼び出して、合成された回答や agent 対応コンテキストを取得します。回答には、接続済みエンタープライズ ソースの情報が含まれます。
- **Discovery and entity-operation tools:** ソース システムのデータを直接読み書きして、agent がワークフローを完了できるよう支援します。コネクタの機能は、スキーマとエンティティツールに対応します。

**例:** _GitHub Copilot の営業ブリーフィング agent が Work IQ plugin を使用し、Outlook の顧客メール、Salesforce の CRM 商談、Jira のサポート Issue を収集します。リスクをフラグし、フォローアップを提案します。_

詳細: [Connectors in Work IQ APIs](https://learn.microsoft.com/microsoft-365/copilot/connectors/connectors-in-work-iq-apis)

## 分析情報から操作へ: コネクタの書き込み機能

Copilot に質問するだけでなく、作業を実行できるようになりました。**コネクタの書き込み操作は、数百の Microsoft、パートナー、顧客提供コネクタを通じて、Copilot Chat と Cowork で一般提供されています。**

チャットを離れることなく、接続済みアプリでレコードを作成、更新、削除するよう、平易な言葉で Copilot に依頼できます。Copilot が操作案を提示し、利用者が確認して承認すると、Copilot が操作を完了します。

**利用できる操作例:**

- **会議を次のアクションへ:** Teams の会議文字起こしを CRM アクティビティとフォローアップ タスクに変換します。合意した機能を全員が退出する前に Jira の作業項目にします。
- **メールを追跡可能な作業へ:** 毎朝の Outlook エスカレーションを、整理され要約されたラベル付きの製品 Issue にします。
- **下書きをデザインとレコードへ:** 作成した文書を Canva の告知グラフィックにします。承認済みの Excel ワークブックの行を、接続済み会計システムのレコードにします。
- **ドキュメントを最新に保つ:** Copilot Chat から業務の進行に合わせて Notion ドキュメントとデータベースを更新します。

詳細: [Turn Copilot insights into action with connector write capabilities](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/turn-copilot-insights-into-action-with-connector-write-capabilities/4571160)

## スポットライト: Copilot で利用できる Salesforce と ServiceNow

### Copilotforce: Microsoft 365 Copilot の Salesforce (パブリック プレビュー)

Microsoft Igniteで発表された Copilotforce パートナーシップの一環として、**Salesforce in Copilot** は、事前構築済みの営業スキルを 38 件以上備えたパブリック プレビューの pluginです。ライブ CRM データを Copilot Chat と Cowork に取り込みます。

- **仕組み:** コネクタは Salesforce beta MCP サーバーを使用します。このサーバーは Salesforce Headless Toolkit の一部です。Copilot は固定リストに依存せず、実行時に利用可能な Salesforce 操作を検出します。
- **営業担当者ができること:** 顧客コンテキストの取得、商談の分析と優先順位付け、会議の準備を行います。Teams の会話、Outlook メール、共有ドキュメントに基づく CRM 操作を実行します。
- **業務を完了するスキル:** ガイド付きワークフローは、アカウント計画、パイプライン レビュー、更新契約の分析、アウトリーチの下書きを対象とします。Salesforce レコードは会話内のインタラクティブなウィジェットとして表示できます。
- **既定でセキュリティを確保:** コネクタはフィールドレベル セキュリティやテリトリー ベースのアクセスを含む Salesforce のアクセス制御を尊重します。すべての操作はサインイン中の Salesforce ユーザーとして実行されるため、利用者は Salesforceですでに実行できない操作をコネクタ経由では実行できません。Salesforce は監査証跡にユーザーごとの操作を記録します。
- **カスタム構築は不要:** Microsoft と Salesforce がコネクタ、スキル、品質評価を共同で保守するため、独自の統合を構築または保守する必要はありません。

詳細: [Microsoft and Salesforce Announce Copilotforce](https://news.microsoft.com/source/2026/11/17/microsoft-and-salesforce-announce-copilotforce-bringing-trusted-customer-context-and-action-into-microsoft-ai-experiences/)、[Salesforce and Microsoft Announce Copilotforce](https://www.salesforce.com/news/stories/copilotforce-announcement/)。詳しくは [Salesforce connector (preview) - Copilotforce](https://learn.microsoft.com/microsoft-365/copilot/connectors/salesforce-admin-published-federated-connector)を参照してください。

<div class="medius-embed mceNonEditable" style="width: 100%; aspect-ratio: 16 / 9; height: auto; border: 0;" data-medius-session-guid="ed377e75-8add-4fad-b63f-94b79fe1b3d8" data-medius-variant="nc">Medius 動画を読み込んでいます…</div>

## ServiceNow: Microsoft 365 Copilot と Cowork の IT サービス管理向け MCP コネクタ

ServiceNow は **管理者公開コネクタ**として利用できます。インスタンスの ServiceNow ITSM MCP サーバーを使用し、OAuth 2.0 (クライアント ID とシークレット)でセットアップします。

- **リアルタイムの回答:** 平易な言葉で、インシデントの状況確認、類似インシデントの検索、問題担当者の確認、自分のチケット状況の確認ができます。すべての回答は ServiceNow レコードへのリンクを含みます。
- **操作の実行:** 作業メモとコメントの追加、インシデントの再割り当て、自分が所有するインシデントのエスカレーションまたは解決ができます。従業員は、ナレッジ ベースを確認して重複を検索するガイド付きフローで、新しいインシデントやカタログ リクエストを作成できます。
- **Work IQ との連携:** Copilot は ServiceNow インシデントと、関連する Teams チャット、Outlook メール、会議を組み合わせられます。たとえば、障害に関する Teams チャットを要約し、開いているインシデントと照合し、作業メモを追加できます。すべてを 1 つの会話で実行できます。
- **簡単なセットアップ:** 管理者は Microsoft 365 管理センター (Copilot > Connectors)で ServiceNow を選択し、インスタンスの MCP URL と OAuth 詳細を入力します。Microsoft はコネクタ定義、品質評価、セキュリティ レビュー、ドキュメントなどを準備します。
- **制御されたロールアウト:** 管理者は対象ユーザーとして、選択したユーザーまたはグループ、または組織全体を選択できます。コネクタは作成から 30 分以内に Copilot でテストできます。
- **セキュリティ バイ デザイン:** データはユーザー認証、ソース システムのアクセス許可、Microsoft 365 管理者ガバナンスによって保護されます。
- **同期との組み合わせ:** ServiceNow の同期コネクタ (Knowledge、Catalog、Tickets)はコンテンツを Microsoft Graph にインデックス化します。Microsoft 365 全体で検索されるナレッジ記事やカタログ アイテムに適しています。ライブ コネクタは利用者が質問した時点で ITSM データを取得するため、リアルタイムで変更されることが多い、または制限されたデータに適しています。両方のコネクタを使用すると、同期されたナレッジ ベースから「VPN のセットアップ方法」を確認し、ライブ ITSM データから「開いているインシデントの状況」を確認できます。管理者は同じ管理センターで両方を管理します。

詳細: [Admin-published federated connectors](https://learn.microsoft.com/microsoft-365/copilot/connectors/admin-published-federated-connectors)

[Federated connectors overview](https://learn.microsoft.com/microsoft-365/copilot/connectors/)、[Manage federated connector availability](https://learn.microsoft.com/microsoft-365/copilot/connectors/manage-federated-connectors)

[ServiceNow Knowledge connector overview](https://learn.microsoft.com/microsoft-365/copilot/connectors/service-now-knowledge)、[ServiceNow - Connectors | Microsoft Learn](https://learn.microsoft.com/connectors/service-now/)

### その他の管理者公開コネクタ

管理者公開コネクタは、組織ごとに独自の MCP エンドポイントやサインイン設定を持つ製品向けです。管理者は Microsoft またはパートナーが提供するテンプレートから開始し、組織固有の情報を追加して利用者へ公開します。ServiceNow に加え、新しい管理者公開コネクタには **Benchling** と **Icertis** が含まれます。

## 新しいドメインと充実した回答

**法務・ソフトウェア コネクタの追加と研究回答の改善:** **22 件の新しいコネクタが一般提供されています。** このうち法務向けが 17 件、ソフトウェア向けが 5 件です。新しいヘルスケアとライフ サイエンス向けコネクタには、**Biomni Lab、emem、TextPro**があります。主要な研究ソースの回答も改善しました。**ClinicalTrials.gov** は各試験にリンクされた論文を取得できるようになりました。**PubMed** はレコードへのリンクを返せるようになりました。回答品質は、**ClinicalTrials.gov は 71.0% から 89.5% に、PubMed は 84.1% から 86.4% に**向上しました。

## 開発者とセキュリティ チーム向け

- **パラメーター化された MCP サーバー URL:** コネクタは固定エンドポイントではなく、利用者が選択したリージョン、クラスター、展開環境などのオプションに基づいて MCP サーバー URL を解決できるようになりました。コネクタ開発者は、サポートされるパラメーターと対応する MCP エンドポイント、認証設定を定義します。利用者は Microsoft 365 Copilot、Cowork、Word、Excel、PowerPoint で接続をセットアップする際に適切な値を選択します。プラットフォームは URL を解決し、正しいサインイン フローを開始して接続を確立します。**NetDocuments** や **Cognite** などのパートナーは、エンドポイントごとに個別のコネクタを作成する代わりに、1 つのコネクタで複数の展開環境をサポートできるようになりました。
- **固定エグレス IP で MCP サーバーへのアクセスを制限:** ファイアウォールが既知の IP アドレスからのトラフィックだけを受け入れる場合、Copilotへの接続が簡単になります。Microsoft 365 Copilot Chat は、フェデレーション コネクタの MCP tool に対して固定の公開済みアウトバウンド (エグレス) IP アドレス セットを使用します。これらのアドレスをファイアウォールの許可リストに追加すると、Copilot のトラフィックだけが MCP サーバーへアクセスできます。詳細: [Static IP addresses for MCP and federated connectors](https://learn.microsoft.com/microsoft-365/copilot/connectors/federated-connectors-network-requirements)
- **Chat、Word、Excel、PowerPoint、Cowork で一度サインイン:** コネクタのサインインは、Copilot Chat、Word、Excel、PowerPoint、Coworkにまたがって保持されるため、利用体験ごとに再認証する必要はありません。共有認証サービスを使用するコネクタは急速に増え、カタログには現在 **63 件のコネクタ**が掲載されています。これらのコネクタでは、Client ID Metadata Document (CIMD) のサポートを近日提供予定です。

## 管理者向け: コネクタを目的に合わせて管理

管理者は、利用者に提供するコネクタをどのように制御するかについて、正確でシンプルな管理を求めていました。今回、各レベルで新しい制御機能が追加されます。

- **新しいコネクタは既定で無効、一括ブロック対応:** 管理者は **Agent > 設定 > Agent and plugin access**からすべての agent と plugin を一括でブロックし、選択したコネクタだけを有効にできます。後日公開されるコネクタにも同じ設定が適用されます。
- **グローバル制御が Microsoft 公開コネクタを対象に拡張:** plugin のグローバル オン/オフ制御は、パートナー コネクタだけでなく、Microsoft が公開するコネクタにも適用されます。
- **特定のユーザーだけにコネクタ アクセスを制限:** 管理者はテナント全体のステージング境界を設定し、コネクタにアクセスできるユーザーを制御できます。詳細: [Agent settings in Microsoft 365 admin center](https://learn.microsoft.com/microsoft-agent-365/admin/agent-settings?view=o365-worldwide)
- **個別コネクタのステージングと可視性:** 管理者はテナント内で各コネクタの可視性を設定し、個別コネクタを限られた対象へ先にロールアウトできます。詳細: [Manage federated connector availability](https://learn.microsoft.com/microsoft-365/copilot/connectors/manage-federated-connectors)
- **カスタム コネクタの説明が充実:** 管理者は Microsoft 365 管理センターで組み込み skill を使用してコネクタの説明を生成するか、自分で説明を追加できるようになりました。説明が明確になると、Copilot が適切なコネクタを選び、回答品質が向上します。
- **新しいメール通知:** 管理者には、下書きのまま残っている接続のリマインダーと、コネクタのロールアウト対象が拡大したときの通知が送られます。両方ともプレビューで利用できます。
- **オンプレミス コネクタの増分 ID クロール:** **Microsoft Graph コネクタ エージェント 4.0.7**を使用すると、**Jira Data Center** と **Confluence on-premises** の ID の変更が発生後すぐに Microsoft 365 Copilot に反映されます。完全クロールを待たずにアクセス許可を最新に保てます。この機能はプライベート プレビューで、一般提供は予定されています。

## 始める

- プラグインのパブリック カタログを参照: [Copilot Plugin Catalog](https://www.microsoft.com/en-us/copilot/features/plugins/explore)
- 前月の更新を確認: [Microsoft Copilot コネクタの更新: 2026 年 10 月](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/microsoft-copilot-connectors-update-october-2026/4572240)
- Copilot コネクタについて詳しく確認: [Microsoft 365 Copilot コネクタのドキュメント](https://learn.microsoft.com/microsoft-365/copilot/connectors/)

フィードバックをお寄せください。これらの更新についてのご意見や、次に必要な機能をコメントで共有してください。フォローアップの質問がある場合はコメントを追加してください。チームから回答があります。
