---
title: "Copilot in SharePoint の新機能: 2026 年 12 月"
date: 2026-12-08 14:30
tags:
  - Copilot in SharePoint
cover: cover.png
cover_alt: "Copilot in SharePoint の 2026 年 12 月の新機能"
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "1.0.0"
  source_url: https://techcommunity.microsoft.com/blog/spblog/whats-new-in-copilot-in-sharepoint-december-2026/4535424
---
※ この記事は、[What's New in Copilot in SharePoint: December 2026](https://techcommunity.microsoft.com/blog/spblog/whats-new-in-copilot-in-sharepoint-december-2026/4535424) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

*Copilot in SharePoint と OneDrive の新機能を毎月まとめて紹介します。*

今月の更新のテーマは、すでにあるコンテンツを活用することです。最新データに連動するダッシュボードを、リストやライブラリのビューとして保存できるようになりました。Copilot が作成するレポートにはグラフ、図、3D グラフィックスを含められ、インタラクティブ フォームによって SharePoint が AI を活用した業務プロセスを案内するインターフェイスになります。このほか、テンプレートを基にしたドキュメント作成フォーム、必要なときに作成できる PDF、OneDrive で Copilot にできることを見つけやすくする機能なども加わります。Worldwide (商用) 環境で Microsoft 365 Copilot ライセンスを利用しているお客様向けの新機能を紹介します。

## 🛠️ コンテンツをインタラクティブな体験に変える

### HTML リスト ビュー: リストやライブラリを動的な体験に変える

**新機能:** リストやライブラリのデータを、リッチでインタラクティブな HTML ダッシュボードやレポートに変換できます。常に最新のデータとつながるビューとして保存します。

**ここが便利:** ダッシュボードやレポートをリストやライブラリのビューとして保存すると、チームが簡単に見つけられます。別のファイルを管理したり、リンクしたりする必要はありません。ビューは既定で最新のデータに連動するため、アイテムが変わると数値も更新されます。1 つのリストに、目的や対象者に応じた複数のビューを用意できます。Copilot ライセンスが必要なのは、ビューを作成する人だけです。リストを開ける人なら誰でも、そのビューを利用できます。

<figure>
<div style="position: relative; padding-top: 56.25%;">
<iframe src="https://medius.microsoft.com/Embed/video-nc/9279d2fb-b116-40ed-8083-b831779a12e9" title="HTML list views" allowfullscreen="allowfullscreen" allow="fullscreen; picture-in-picture; autoplay 'none'" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" sandbox="allow-scripts allow-same-origin allow-forms"></iframe>
</div>
<figcaption>プレーヤーが読み込まれない場合は、<a href="https://medius.microsoft.com/Embed/video-nc/9279d2fb-b116-40ed-8083-b831779a12e9">新しいウィンドウで動画を開いてください</a>。</figcaption>
</figure>

**活用例:**

- イベント担当者がイベント リストを管理し、同じデータから 2 つのビューを作成します。主催者向けの Event Readiness では対応が必要なアイテムを先に表示し、参加者向けの What's On ではプログラムを見やすく表示します。
- 契約担当者が契約ライブラリに Renewal Watch ビューを追加し、既定のビューに設定します。ライブラリを開いた人は誰でも、更新期限が 30 日後、60 日後、90 日後に迫る契約、所有者が設定されていない契約、赤色で示される更新期限切れの契約を確認できます。更新日が変更されると、件数もすぐに更新されます。
- プログラム マネージャーがプロジェクト管理リストに Weekly Status ビューを追加し、過去 7 日間の変更を強調して、進行が妨げられている作業や期限を過ぎた作業を示します。既定のビューに設定することで、チームはリストを開くたびにレポートを確認できます。
- プログラム マネージャーがプロジェクト管理リストに Weekly Status ビューを追加し、過去 7 日間の変更を強調して、進行が妨げられている作業や期限を過ぎた作業を示します。

**試してみる:**

- リストで [Add view] をクリックし、ビューの作成ダイアログで [Dashboard] をクリックします。Copilot が、ダッシュボードの作成を始めるためのプロンプトを作成します。

![ビューの作成ダイアログで Dashboard を選択した画面](add-dashboard-view.png)

- または、次のようなプロンプトから始めます。「このイベント リストに、Event Readiness という名前の HTML ダッシュボード ビューを作成してください。対応が必要なアイテムを先に表示し、キャンセルされたセッションを除外して、日ごとのスケジュールを見やすく表示してください。続いて、このリストに What's On という 2 つ目のビューを作成し、同じセッションを参加者向けのイベント プログラムとして表示してください。」

**デモ動画:**

- [動的なリスト ビューの紹介](https://www.youtube.com/watch?v=BDBRWGCPzQ0)
- [HTML リスト ビューの全編デモ](https://youtu.be/eSCabV6MDJk)

**コミュニティ コンテンツ:**

- [5 つのダッシュボード ビューと、それぞれの作成に使うプロンプト](https://www.danielanderson.io/articles/sharepoint-html-list-views/)
- [SharePoint リストの HTML ダッシュボード ビュー: できることと制約](https://mstechtalk.com/sharepoint-list-html-dashboard-view/)

**提供条件:** Microsoft 365 Copilot ライセンスに含まれます。

### よりリッチなインタラクティブ レポート: グラフ、図、3D

**新機能:**

Copilot が作成する HTML ページ、レポート、ダッシュボードで、厳選された組み込みライブラリを利用できるようになりました。これらのライブラリは SharePoint がホストし、最新の状態に維持します。洗練されたグラフ (Chart.js) や独自のデータ可視化 (D3) を依頼すると、Copilot が作成できます。プロセス フローや図 (Mermaid)、インタラクティブな 3D シーンやモデル (Babylon.js)、滑らかなアニメーション (GSAP) も作成できます。さらに、世界地図や米国の郡別地図へのデータのプロット、一貫したアイコン セット (Lucide) の使用、位置がずれないツールヒントやポップアップ (Floating UI) の表示も可能です。React と Fluent UI を使えば、使い慣れた Microsoft 365 の外観を備えた、小さなインタラクティブ アプリのように動作するページも作成できます。

**ここが便利:** グラフ、図、アニメーションにすると理解しやすくなる内容もあります。コードを書かずに、クリックして内容をたどり、絞り込み、詳しく調べられるレポートを、普段の言葉で依頼できます。すべて同じ安全なサンドボックス内で実行され、外部のコードは読み込みません。

<figure>
<div style="position: relative; padding-top: 56.25%;">
<iframe src="https://medius.microsoft.com/Embed/video-nc/4e64e217-66d7-41f6-b1c0-76f8a68286ef" title="Mermaid" allowfullscreen="allowfullscreen" allow="fullscreen; picture-in-picture; autoplay 'none'" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" sandbox="allow-scripts allow-same-origin allow-forms"></iframe>
</div>
<figcaption>プレーヤーが読み込まれない場合は、<a href="https://medius.microsoft.com/Embed/video-nc/4e64e217-66d7-41f6-b1c0-76f8a68286ef">新しいウィンドウで動画を開いてください</a>。</figcaption>
</figure>

**活用例:**

- 業務責任者が購買ポリシーをフロー図に変換し、支出額の段階ごとの承認者を示します。新しいチーム メンバーは、ポリシー全体を読まなくてもプロセスを理解できます。
- 製品マーケティング担当者が製品仕様の CSV を、顧客が回転させて調べられる 3D の比較表示に変換します。航続距離と積載量のようなトレードオフを把握しやすくなります。
- 営業責任者が地域別売上のスプレッドシートを、1 年間の推移をアニメーションで示すストーリーに変換します。西部地域が成長したことだけでなく、その要因が値引きだったことも示します。ストーリーはシートとのリンクを維持するため、次の四半期のレビューにも使えるものがすでにできあがっています。
- 財務チームが 30,000 件の取引を保存したライブラリを、フィルターや詳細ポップアップを備えた検索可能なアプリに変換します。Excel にエクスポートする代わりに、誰でも数秒で取引を見つけられます。

**プロンプト例:**

- 「購買ポリシーを読み、承認プロセスを Mermaid のフローチャートで描いてください。支出額のしきい値ごとの承認者と、それぞれの承認者が確認する内容を示してください。」
- 「この売上スプレッドシートを、年間合計から地域別、個々の商談へと順にたどれる、スクロール形式のストーリーにしてください。前年比で何が変わったかを示し、最も大きな変動を説明してください。各グラフの基になるデータも含めてください。」
- 「このリストを対象に検索可能なアプリを構築してください。カテゴリと状態によるフィルター、上部の集計件数、各アイテムの全詳細を表示するポップアップを含めてください。」
- 「この CSV から製品を 3D で比較する表示を作成し、製品ごとに 1 つのレイヤーを用意してください。顧客が回転させて、航続距離、積載量、価格を比較できるようにしてください。」
- 「過去の RFP 回答と、その回答で再利用した回答ブロックをつなぐネットワーク図を作成してください。各回答ブロックのサイズは再利用回数に応じて変え、受注率に応じて色分けし、マウス ポインターを合わせるとつながりを強調表示してください。」
- 「サプライヤー、工場、配送センターを示す回転する地球儀を作成し、それぞれを弧で結んでください。サプライヤーをクリックすると、そのサプライヤーの稼働停止によって影響を受ける拠点と売上額が表示されるようにしてください。」
- 「ドキュメントを事業部、チーム、トピック別に表示する、拡大・縮小可能なサンバースト図を作成してください。各トピックで活動している執筆者の人数に応じて色分けし、1 人だけが持っている知識を見つけられるようにしてください。個人の評価ではなく、トピックのカバー状況として示してください。」

**デモ動画:**

- [5 つの JS ライブラリが SharePoint HTML の可能性を大きく変える](http://Five%20JS%20Libraries%20Forever%20Change%20What%20SharePoint%20HTML%20Can%20Do)
- [SharePoint の D3.js: 動的なデータをアニメーションのストーリーに変える](https://www.youtube.com/watch?v=Fpsaimw-c3o)

**詳細:**

- [SharePoint で HTML ページを作成、アップロード、編集、公開する](https://support.microsoft.com/en-us/sharepoint/create-edit-publish-html-pages)
- [SharePoint の HTML ページでリッチかつインタラクティブなコンテンツを公開する](https://techcommunity.microsoft.com/blog/spblog/publish-rich-and-interactive-content-with-html-pages-in-sharepoint/4565918)

**提供条件:** Microsoft 365 Copilot ライセンスに含まれます。

### HTML を直接編集する

**新機能:** Copilot が生成した HTML を HTML エディターで開いてコードを直接編集したり、OneDrive で表示しているページをクリックして、テキストをその場で変更したりできます。

**ここが便利:** AI が大部分を仕上げてくれます。最後に残ったのが誤字、日付、ブランド カラーの修正なら、チャットで変更内容を説明して新しいバージョンを待つ代わりに、自分で数秒で直せます。

<figure>
<div style="position: relative; padding-top: 56.25%;">
<iframe src="https://medius.microsoft.com/Embed/video-nc/e2f220d8-d35e-4920-ae1b-ba0a4bac98b5" title="HTML editing" allowfullscreen="allowfullscreen" allow="fullscreen; picture-in-picture; autoplay 'none'" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" sandbox="allow-scripts allow-same-origin allow-forms"></iframe>
</div>
<figcaption>プレーヤーが読み込まれない場合は、<a href="https://medius.microsoft.com/Embed/video-nc/e2f220d8-d35e-4920-ae1b-ba0a4bac98b5">新しいウィンドウで動画を開いてください</a>。</figcaption>
</figure>

**活用例:** 広報担当者が Copilot で生成したイベント ページの日付の誤りと、ブランドに合わない見出しの色に気付き、公開前に両方を直接修正します。

**プロンプト例:** 「見出しの修正と日付の更新を自分で行えるように、このレポートを HTML エディターで開いてください。」

**デモ動画:** [Copilot in SharePoint で HTML の編集内容をチャットで説明する手間をなくす](https://www.youtube.com/watch?v=f6o8iz9b4WY)

**提供条件:** Microsoft 365 Copilot ライセンスに含まれます。

### 公開前にプレビューする

**新機能:** Copilot が生成した HTML、ページ、カードを、公開したり操作を確定したりする前に、その場でプレビューできます。

**ここが便利:** まだ変更できる段階で、レイアウトの問題、コンテンツの不足、文体のずれに気付けます。適切な仕上がりになってから公開します。

**活用例:** サイトの所有者が Copilot にチームのニュース カードを依頼し、その場でプレビューします。見出しを短くするよう依頼し、仕上がりを確認してからホーム ページに挿入します。

**プロンプト例:** 「新入社員向けのウェルカム ページの下書きを作成し、公開する前にプレビューを見せてください。」

**提供条件:** Microsoft 365 Copilot ライセンスに含まれます。

## 📝 ガイド付きフォームで業務プロセスを実行する

### インタラクティブ フォーム

**新機能:** Copilot in SharePoint が、リストやライブラリを基にインタラクティブ フォームを作成したり、保存済みのフォームを再利用したりできるようになりました。SharePoint が、AI を活用した業務プロセスを案内するインターフェイスになります。フォームは SharePoint のデータがすでに入力された状態で開きます。選択、ドラッグ、承認、調整を行って送信すると、リストへの結果の書き戻しから概要資料や提案書の下書き作成まで、残りの処理を Copilot が実行します。

**ここが便利:** 構造化された作業は、長いプロンプトよりも、実際に操作できるインターフェイスのほうが進めやすくなります。フォームは、本来なら Copilot が推測することになる内容を質問するため、最初から適切なコンテキストがそろい、利用者が確認した内容どおりに処理できます。うまく動作するフォームができたら、スキルやリスト上のボタンとして保存します。チーム全員が、プロンプトを書かずに同じプロセスを実行できます。

**活用例:**

- 営業担当者が、会議のメモから数量を取り込み、価格表を基に価格を設定するフォームを使って、提案書を作成します。利益率が下限を下回ると、商談内容を送る前に合計額が赤色になります。
- イベント担当者が座席配置フォーム上で名前をドラッグし、夕食会の参加者 40 人を 5 つのテーブルに割り当てます。同じテーブルにディレクターが多すぎる場合など、ルールに違反するとその場で通知されます。送信すると、各参加者のテーブル番号がリストに書き戻されます。
- プログラム マネージャーが、12 件のプロジェクトの週次状況を 3 回のクリックで更新します。フォームは、データ上で変更があったプロジェクトについてだけ質問し、その後リストを更新して、経営層向けの進捗ページを作成します。
- チーム リーダーが、チーム別にまとめたカードで休暇申請を確認し、人員の充足状況が横で更新されるのを見ながら、各申請を承認または却下します。Copilot が、その判断をリストに書き戻します。

**プロンプト例:**

- 「このリストの参加者を、各 8 人の 5 つのテーブルに割り当てるインタラクティブ フォームを作成してください。各テーブルには各チームから少なくとも 1 人を配置し、ディレクターは 2 人以下にしてください。人をドラッグして移動でき、問題があればその場で示し、送信時に各参加者のテーブル番号をリストに書き戻すようにしてください。」
- 「このリストで承認待ちになっている休暇申請を確認するインタラクティブ フォームを作成してください。各申請をチーム別のカードとして表示し、承認と却下のボタンを付けてください。チームの人員が必要最低数を下回る場合は警告し、送信時に状態をリストに書き戻してください。」
- 「このリストのプロジェクトについて週次状況のフォームを作成し、先週からデータが変わったプロジェクトについてだけ質問して、回答を基にリストを更新してください。」
- 「このリストの物件に 60,000 ドルの予算を配分するフォームを作成してください。変更のたびに合計への影響を表示し、送信時に最終的な金額をリストに保存してください。」
- 「このフォームを Seat Event という名前のスキルとして保存し、どの参加者リストでも実行できるようにしてください。」

**デモ動画:**

- [AI 入力フォームによる Copilot in SharePoint の新しい UI パラダイム](https://www.youtube.com/watch?v=wIwJxSYFmO4)
- [SharePoint の AI 入力フォーム: 3 つの実際のプロセスを最初から最後まで](https://www.youtube.com/watch?v=ZOQruoGsXE8)

**コミュニティ コンテンツ:**

- [リストを基にインタラクティブ フォームを作成するための段階的なプロンプト](https://www.danielanderson.io/articles/copilot-sharepoint-interactive-forms/)
- [SharePoint で Copilot のインタラクティブ フォームを起動する 2 つの方法](https://www.danielanderson.io/articles/launch-copilot-interactive-forms/)
- [SharePoint と Copilot のインタラクティブ フォーム: 一度作成してスキルとして再利用](https://www.youtube.com/watch?v=AXc9F45JL2I)

**提供条件:** Microsoft 365 Copilot ライセンスに含まれます。

## 📁 チャットでファイルを扱う

### フォームを使ってテンプレートからドキュメントを生成する

**新機能:** 承認済みのテンプレートをシンプルなフォームに変換できます。誰でもフォームに入力するだけで、一貫性があり、要件に準拠したドキュメントを作成でき、テンプレートを探す必要はありません。利用者からドキュメントを収集して、ライブラリに直接保存するフォームも設定できます。

**ここが便利:** 専門担当者が一度テンプレートを適切に整えれば、ほかの人も毎回正しく作成できます。古いバージョン、入力漏れのフィールド、誤った場所への保存といった問題や、書類の提出を催促する手間がなくなります。

<figure>
<div style="position: relative; padding-top: 56.25%;">
<iframe src="https://medius.microsoft.com/Embed/video-nc/7bb2d217-886b-4411-be29-0a24eb898475" title="NDA template" allowfullscreen="allowfullscreen" allow="fullscreen; picture-in-picture; autoplay 'none'" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" sandbox="allow-scripts allow-same-origin allow-forms"></iframe>
</div>
<figcaption>プレーヤーが読み込まれない場合は、<a href="https://medius.microsoft.com/Embed/video-nc/7bb2d217-886b-4411-be29-0a24eb898475">新しいウィンドウで動画を開いてください</a>。</figcaption>
</figure>

**活用例:** 法務チームが NDA 作成用の情報を受け付けるフォームを公開し、営業担当者が承認済みのテンプレートから数分で NDA を生成できるようにします。一方、人事部門は収集フォームを使って、新入社員から署名済みの入社手続き書類を 1 つのライブラリに集めます。

**プロンプト例:**

- 「標準の NDA テンプレートから、相手方の名前、発効日、有効期間を尋ねるフォームを作成し、生成した NDA をそれぞれ Contracts ライブラリに保存してください。」
- 「このライブラリに、新入社員から署名済みの採用通知書と税務書類を収集するフォームを設定し、入社日のフィールドを追加してください。」

**詳細:** [SharePoint ドキュメント ライブラリで構造化ドキュメントを生成する](https://learn.microsoft.com/sharepoint/copilot-in-sharepoint-structured-document-generation)

**提供条件:** Microsoft 365 Copilot ライセンスに含まれます。

### PDF を作成する

**新機能:** 完成した PDF を Copilot に依頼できます。指定したテキスト、表、画像、リンクをレイアウトするほか、必要なページ サイズとレイアウトで空白の PDF を作成することもできます。

**ここが便利:** PDF は、資料一式、チラシ、配布資料、フォームの共有によく使われる形式です。別のアプリで手作業でレイアウトしなくても、1 回の依頼で、コンテンツからそのまま共有できる PDF を作成できます。

**活用例:** 人事担当者が、最初の 1 週間の予定、オフィスの地図、主要なポリシーへのリンクを含む新入社員向けのウェルカム資料一式を作成します。また、デザイナーが印刷仕様に合わせた空白の PDF を用意します。

**プロンプト例:** 「チームのオフサイト ミーティング用に 1 ページの PDF チラシを作成し、表形式の議題と参加登録フォームへのリンクを含めてください。」

この機能は、9 月に導入された PDF の分割、結合、レビュー機能を拡張したものです。[9 月の PDF デモを見る](https://www.youtube.com/watch?v=AVm6BpfROHY)。

**提供条件:** Microsoft 365 Copilot ライセンスに含まれます。

### Office ドキュメントを PDF に変換する

**新機能:** Word のレポートなどの Office ドキュメントを PDF に変換するよう、会話の中から Copilot に依頼できます。

**ここが便利:** 作業が完了したら、PDF にすることでレイアウトを維持でき、誰でも簡単に開けます。1 回の依頼で済み、[名前を付けて保存] に寄り道する必要も、Copilot から離れる必要もありません。

**活用例:** プロジェクト マネージャーが、最終版のプロジェクト レポートを顧客に送る前に PDF に変換し、どのデバイスでも同じように表示されるようにします。

**プロンプト例:** 「このレポートの最終版を PDF に変換し、同じフォルダーに保存してください。」

**提供条件:** Microsoft 365 Copilot ライセンスに含まれます。

## 💬 よりわかりやすく使いやすいチャット

### OneDrive のプロンプト ギャラリー

**新機能:** Create、Analyze、Find、Collaborate のカテゴリに分かれた、そのまま使えるプロンプトから、Copilot にできることを見つけられます。プロンプトを選ぶとチャット ボックスに入力され、送信前に編集できます。

**ここが便利:** AI を使ううえでは、何を尋ねればよいかを知ることが、最も難しい場合がよくあります。Playground は、自分のファイルを使って何ができるかを示し、最初の一歩となるプロンプトを用意してくれます。

<figure>
<div style="position: relative; padding-top: 56.25%;">
<iframe src="https://medius.microsoft.com/Embed/video-nc/13eabcbd-7220-4ce1-b80a-d670c41a4189" title="Prompt Gallery" allowfullscreen="allowfullscreen" allow="fullscreen; picture-in-picture; autoplay 'none'" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" sandbox="allow-scripts allow-same-origin allow-forms"></iframe>
</div>
<figcaption>プレーヤーが読み込まれない場合は、<a href="https://medius.microsoft.com/Embed/video-nc/13eabcbd-7220-4ce1-b80a-d670c41a4189">新しいウィンドウで動画を開いてください</a>。</figcaption>
</figure>

**活用例:** Copilot のチャットを使ったことがない OneDrive の利用者が Playground を開き、「インタラクティブなダッシュボードを作成する」を選び、自分のファイルにあるスプレッドシートから HTML ダッシュボードを作成します。

**試してみる:** Copilot ボタンの [What can Copilot do in OneDrive?] を選択するか、Copilot のチャットで [+] を選択して、Playground を開きます。

**提供条件:** Microsoft 365 Copilot ライセンスに含まれます。

### 確認の質問

**新機能:** 依頼があいまいな場合、Copilot はいったん処理を止め、不足している詳細を質問カードで尋ねてから続行します。

**ここが便利:** 最初に適切な質問をすることで、よりよい結果につながります。推測して処理し、後から利用者に修正を任せるのではなく、特にコンテンツを変更する前には、重要な詳細を Copilot が確認します。

**活用例:** リスト内の期限切れのアイテムを更新するよう依頼された場合、Copilot はまず、どの状態の値を期限切れとみなすか、どの日付範囲を指しているかを確認してから変更します。

**提供条件:** Microsoft 365 Copilot ライセンスに含まれます。

## 🔐 管理者とサイト所有者向け

**プレビュー用の PowerShell 制御は廃止されました。** プレビューをオプトアウトする設定 (`KnowledgeAgentScope`、`KnowledgeAgentSelectedSitesList`、`KnowledgeAgentSelectedSitesListOperation`) は、11 月上旬に廃止されました。利用可能な範囲は、Site AI 設定と Restricted Content Discovery で管理してください。詳細は、[Copilot in SharePoint の利用可能な範囲の管理](https://learn.microsoft.com/sharepoint/copilot-in-sharepoint-get-started#manage-availability-of-copilot-in-sharepoint)を確認してください。

## 📚 新しい導入支援リソース

- **導入事例:** グローバルなエンジニアリング企業 MAIRE が Copilot in SharePoint のスキルを使い、複雑なベンダー ドキュメントの情報の不足をより早く見つける方法: https://www.microsoft.com/en/customers/story/27642-maire-microsoft-copilot
- **活用例の動画:** 契約書の準備時に手動レビューを減らす方法: https://youtu.be/JEewvmqmfZ0
- **活用例の動画:** ナレッジ ベースを使って新製品の発売を効率化する方法: https://www.youtube.com/watch?v=kDcYRTKxwPI
- **活用例の動画:** 営業担当者が承認済みの社内コンテンツを使い、顧客に合わせた提案を数分で準備する方法: https://youtu.be/Q3G7R-VfWhU
- **Copilot in OneDrive のスタート ガイド:** https://aka.ms/CopilotOneDrivePrompts
- **AI を活用してコンテンツを業務に生かす方法を紹介する Ignite ブレイクアウト セッションの録画:** https://www.youtube.com/watch?v=eHVC2YeUWz0
- **OneDrive と SharePoint の Ignite まとめブログ:** https://aka.ms/ODSPIgnite2026

## 🧭 利用を開始する

Copilot in SharePoint と OneDrive を初めて使う場合は、[Adoption Hub](https://adoption.microsoft.com/copilot-in-sharepoint) の動画、クイック スタート ガイド、プロンプト ガイドを活用してください。[Getting Started Guide](https://adoption.microsoft.com/files/sharepoint/GettingStartedGuidePromptLibrary.pdf) のプロンプト ライブラリには、サイト、ページ、リスト、ライブラリ向けの、そのまま使えるプロンプトが用意されています。

次回の新機能紹介は 2027 年です。またお会いしましょう! 🚀
