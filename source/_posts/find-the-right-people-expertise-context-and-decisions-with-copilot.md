---
title: "Copilotで適切な人、専門知識、コンテキスト、意思決定を見つける"
date: 2026-12-25 11:36
cover: cover.png
tags:
  - Microsoft Copilot
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "1.0.0"
  source_url: https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/find-the-right-people-expertise-context-and-decisions-with-copilot/4582460
---
※ この記事は、[Find the Right People, Expertise, Context, and Decisions with Copilot](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/find-the-right-people-expertise-context-and-decisions-with-copilot/4582460) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

チームがすでに利用しているアプリ全体で、会話、会議、人に関する情報を Microsoft Copilot で統合します。

休暇から 1 週間ぶりに戻ったところを想像してください。プロジェクトは週末までに完了する必要があり、最初の質問はシンプルです。「予定どおり進んでいますか。」

しかし、回答は簡単ではありません。休暇中にチャットが溜まり、スレッドは未解決のまま、会議があなたの不在で行われました。意思決定が行われ、計画が変更され、新しい担当者が加わりました。信頼できる回答をする前に、すべてを把握する必要があります。

そのコンテキストは、多くの場合、一か所にはありません。更新情報は Microsoft Teams の会議に、ベンダーとの Slack の会話に、Zoom 会議の合意事項に、Microsoft Outlook のリクエストに置かれている可能性があります。また、Workday には、担当者の役割、報告関係、スキルといった別の情報が保存されています。アプリごとに情報をまとめるのは時間がかかり、重要な点を見落とす可能性があります。

Slack (プライベート プレビュー)、Zoom、Workdayなどのアプリ向け Microsoft 365 Copilot コネクタは、Outlook と Teams のコンテンツとともにこの情報を Copilot に取り込みます。適切な人、専門知識、コンテキスト、意思決定をすばやく見つけられます。

### ストーリーのすべての要素を一か所に集める

これらの場面には同じ原因があります。回答は存在するものの、アプリ間に分散しています。Copilot コネクタは、各アプリのストーリーを Microsoft 365 Copilot に取り込みます。

- **発言内容:** チャットやメッセージング アプリのメッセージとスレッド
- **議論された内容と合意事項:** 会議アプリの文字起こし、メモ、要約
- **担当者:** HR と人事システムの役割、報告関係、スキル

Copilot は、Outlook メール、Teams チャットと会議、SharePoint と OneDrive のファイルと同様に、この情報全体を扱います。回答には、元のメッセージ、会議、プロファイルへのリンクを示す引用が含まれます。

### チームにとって何を意味するか

**適切な人物へすばやく到達**

組織データや利用者がこれまで行った業務に基づいて、担当者と専門家をすばやく特定します。

**自分のスケジュールに合わせてキャッチアップ**

業務に集中するために離れていても、戻ったとき、または次の会議前に、見逃した内容を 1 つの回答で確認できます。

**意思決定と次のステップを明確に保つ**

何が決定され、理由は何か、次に誰が担当するかを確認し、決定された場所へのリンクを取得できます。

## 実際のワークフロー

業務の背後にある人、コンテキスト、意思決定を軸に、Copilot が役立つ場面を紹介します。自然な言葉で質問してください。

| 分類 | 必要な情報 | Copilot の支援 | プロンプト例 |
|---|---|---|---|
| **人と専門知識** | 適切な人と専門知識を見つける | チャットや会議でそのトピックを議論している人と、役割、報告関係、スキルを組み合わせます。 | “顧客が EU のデータ所在地について質問しています。誰が対応経験がありますか。” |
| **コンテキスト** | 見逃した内容をキャッチアップ | チャット、会議、メールをまたいだ情報を、アプリごとではなく 1 つの回答として確認できます。 | “先週は不在でした。Project Atlas で何が変わり、何に注意する必要がありますか。” |
| **コンテキスト** | 会議に備える | 前回話した内容、参加者、未解決事項を統合します。 | “明日のロードマップ レビューの準備を支援してください。前回から未解決の事項は何ですか。” |
| **コンテキスト** | 完全なコンテキストを維持して業務を引き継ぐ | 関係者とこれまでの経緯をまとめ、実行可能な概要を作成します。 | “Contoso アカウントを引き継ぎます。何を把握し、誰に相談すればよいですか。” |
| **意思決定** | 決定事項と次のステップを把握 | 会議やチャットにまたがる決定事項と約束事項を、決定された場所へのリンクとともに検索します。 | “Q3 の価格設定について何を決定し、次のステップを担当するのは誰ですか。” |

*プロンプトは例です。プロジェクト名と会社名は架空です。結果は接続されたアプリ、利用可能なデータ、アクセス許可によって異なります。*

### キャッチアップのコスト

毎年、キャッチアップすべき情報が増えています。

Microsoft 365 を利用する従業員は、会議、メール、通知による中断が 2 分ごとに発生し、ほかのアプリも考慮するとさらに増えます。

そのすべてをリアルタイムで把握することはできないため、緊急性の高い内容に対応し、残りは後で確認します。キャッチアップは日常業務の一部になります。

キャッチアップがコストを生むのは、コンテキストがアプリ間に分散しているためです。更新はチャットに、決定事項は会議に、次のステップを担当する人物は別のチームにいます。

調査によると、利用者は 1 日あたり約 1,200 回アプリを切り替え、状況を把握し直すために週あたり約 4 時間を費やしました。ほとんどの利用者が複数のチームで業務を行うため、回答を持つ人物が誰であるかを常に把握できるわけではありません。

それほどの努力をしても、情報の抜けが発生します。

### 実際の利用例

これらのワークフローが 1 つの午前中にどのように組み合わさるかを紹介します。発売リーダーは 1 週間の休暇から戻り、Go/No-Go レビューは午後 2 時に予定されています。

#### キャッチアップと意思決定事項の確認 | Slack、Zoom、Workday、Microsoft 365

Slack、Zoom、メールから得た 1 つの回答で、Copilot は発売日が変更された時期、決定された場所と理由、休暇前に同意したフォローアップを示します。

<div class="medius-embed mceNonEditable" style="width: 100%; aspect-ratio: 16 / 9; height: auto; border: 0;" data-medius-session-guid="6006bf61-1087-4407-97b2-afd34efa0209" data-medius-variant="nc">Medius 動画を読み込んでいます…</div>

*このデモでは架空の名前とサンプル データを使用しています。結果は例示であり、組織のセットアップによって異なります。*

## 今日利用できるコネクタ

このデモでは Slack (プライベート プレビュー)、Zoom、Workday を使用します。チームが会話、会議、利用者情報の管理に使用する多くのアプリ向けに、Copilot コネクタも利用できます。[Copilot コネクタ ギャラリー](https://learn.microsoft.com/microsoft-365/copilot/connectors/connectors-gallery)で一覧を確認できます。

### 確認できる品質

ソースが増えても、回答が正しいとは限りません。Copilot は Teams 会議の要約やチャット、メールのキャッチアップをすでに行えます。Microsoft の調査では、Copilot を初期利用したユーザーの 86% が、見逃した内容を把握しやすくなったと回答し、対照研究では、見逃した会議のキャッチアップが約 4 倍速く完了したと報告されています。接続されたアプリにも同じ品質評価を適用し、Copilot が次の点を確認します。

- キーワード一致だけでなく、適切な会話、会議、人物を検索できるか
- 意思決定と約束事項を適切な人物に帰属できるか
- ソースを引用し、推測せずに情報が不足している場合を明示できるか

## ソースを Copilot に接続して始める

試す準備ができたら、組織でコネクタが有効になっていること、Microsoft 365 Copilot ライセンスを持っていること、ソース アプリのアカウントに必要なアクセス権があることを確認してください。利用可能なコネクタと機能は Copilot の利用体験によって異なります。

**フェデレーション コネクタ: Copilot Chat で接続**

1. Microsoft Copilot Chat を開きます。
2. 省略記号 (...) メニューを選択し、設定を選択します。
3. 設定ダイアログの左側ペインで「Sources」を選択します。
4. 使用するアプリを検索し、接続を選択して、そのアプリのアカウントでサインインします。
5. Copilot Chat に戻り、プロンプトを入力します。

**同期コネクタと人に関するデータ: 管理者がセットアップ**

管理者は、Microsoft 365 管理センターで、同期コネクタと Workdayなどの HR システムからの組織データのインポートをセットアップします。セットアップ後、アクセス権を持つ利用者は、追加の操作なしで Copilot でコンテンツを利用できます。

**接続とアクセスに関するガイダンス**

- [Microsoft Learn: Microsoft 365 Copilot コネクタの概要](https://learn.microsoft.com/microsoft-365/copilot/connectors/overview)
- [Microsoft Learn: Copilot Chat でフェデレーション ソースに接続する](https://learn.microsoft.com/microsoft-365/copilot/connectors/federated-connectors-overview)
- [Microsoft Learn: フェデレーション コネクタの可用性を管理する](https://learn.microsoft.com/microsoft-365/copilot/connectors/manage-federated-connectors)
- [Microsoft Learn: Zoom Meetings コネクタ](https://learn.microsoft.com/microsoft-365/copilot/connectors/zoom-connector)
- [Microsoft Learn: Workday から組織データをインポートする](https://learn.microsoft.com/microsoft-365-apps/org-data-service/import/import-org-data-workday)
- [Microsoft Learn: Microsoft 365 Copilot のデータ、プライバシー、セキュリティ](https://learn.microsoft.com/microsoft-365/copilot/microsoft-365-copilot-privacy)
- [Microsoft Learn: コネクタの段階的ロールアウト](https://learn.microsoft.com/microsoft-365/copilot/connectors/staged-rollout)
- [Microsoft Learn: Microsoft 365 Copilot コネクタの利用状況レポート](https://learn.microsoft.com/microsoft-365/admin/activity-reports/microsoft-365-copilot-connectors-usage)
