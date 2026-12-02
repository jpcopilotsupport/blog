---
title: "Microsoft Copilot の新機能: 2026 年 11 月"
date: 2026-12-02 12:37
tags:
  - Microsoft Copilot
cover: image-00.png
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "1.0.0"
  source_url: https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/what%e2%80%99s-new-in-microsoft-copilot--november-2026/4576395
---
※ この記事は、[What’s New in Microsoft Copilot | November 2026](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/what%e2%80%99s-new-in-microsoft-copilot--november-2026/4576395) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

Microsoft Copilot の新機能、2026 年 11 月版をお届けします。毎月、新機能や機能強化を取り上げ、Microsoft 365 を利用するお客様に Copilot の最新情報を紹介しています。日々使うアプリで、利用者の皆さまがより生産的かつ効率的に働くために役立つ機能です。

今月は Microsoft Ignite で数多くの発表がありました。見逃したニュースがあれば、次のブログで確認できます。

- [Tech Community の Copilot ブログ](https://techcommunity.microsoft.com/category/microsoft-copilot/blog/microsoft-copilot-blog)
- [Microsoft Copilot Blog](https://www.microsoft.com/copilot/blog/)
- [Official Microsoft Blog](https://blogs.microsoft.com/)

今月の新機能を詳しく見ていきましょう。

**利用者向けの機能:**

- [Copilot アプリ内での直接編集と Copilot Workspaces の更新](#direct)
- [Copilot Cowork の機能強化と利用範囲の拡大](#cowork)
- [Copilot in PowerPoint のブランド キットの改善、新しい参照元、営業スキル](#powerpoint)
- [Copilot in Teams のインテリジェントな通話委任と逐次通訳](#teams)
- [Copilot in SharePoint の AI 入力ウィジェットと最新データに連動するカスタム ビュー](#sharepoint)
- [Copilot in OneNote](#onenote)

**IT 管理者向けの機能:**

- [Insights Agent](#insights)
- [Microsoft 365 管理センターでの管理者主導の Copilot オンボーディング](#onboarding)

## 利用者向けの機能

<a id="direct"></a>

### Copilot アプリ内での直接編集と Copilot Workspaces の更新

Office in Copilot では、**Word、Excel、PowerPoint の本格的な編集機能が Copilot アプリ内に直接組み込まれます**。Copilot を離れずに実際の Office ファイルを作成・変更でき、すべての変更は通常の Office アプリにも同期されます。アプリを切り替えたり変更内容を失ったりせず、Copilot に支援を求めるところから仕事を完了するところまで、1 か所で進められます。この機能は 11 月に展開されました。

![Copilot アプリ内で PowerPoint のドキュメントを編集している画面](image-01.png)

Copilot Notebooks が進化した Copilot Workspaces は、利用者、チーム、Copilot が継続的な仕事と共同作業を進めるための共有スペースです。Copilot は、利用者が現在取り組んでいる仕事に基づいて**関連する Workspaces を提案**し、**最近の変更、未解決の項目、対応が必要なアクションを示す**ことができるようになりました。チームがすばやく仕事に取りかかり、認識をそろえて仕事を進めるのに役立ちます。これらの機能は [11 月に Frontier に展開され、12 月に全世界へ展開されます](https://www.microsoft.com/microsoft-365/roadmap?id=579889)。

![次のステップの提案と最近のアクティビティが表示された Copilot Workspaces](image-02.png)

Work IQ により、Copilot は**利用者が Workspaces で仕事を進める中で得られた有用なコンテキストを保持**できるようになりました。今後の回答を、より関連性が高く、一貫した、利用者に合ったものにできます。ワークスペースの詳細、仕事上の好み、繰り返し使う指示など、保存されたメモリを活用することで、同じ設定の繰り返しを減らし、ワークスペースのセッションをまたいでより効率的に仕事を続けられます。この機能は [11 月に Frontier に展開され、12 月に全世界へ展開されます](https://www.microsoft.com/microsoft-365/roadmap?id=580869)。

![保存された設定、主な決定事項、タスクなど、ワークスペースのメモリの内容を説明する Copilot](image-03.png)

<a id="cowork"></a>

### Copilot Cowork の機能強化と利用範囲の拡大

Copilot Cowork (Cowork) への複雑な依頼に対して、**Auto が複数のモデルに仕事を分担させ、サブエージェントを使って並行して進める**ようになりました。各サブエージェントが担当部分に最も適したモデルを使い、最後に 1 つの完成した成果物にまとめます。たとえば競合分析では、各競合を並行して調査し、1 つの概要資料にまとめられます。**Auto を選択すると、タスクに応じて推論にかける労力も調整されます**。簡単な調べものはすばやく、複雑な仕事にはより深い推論で対応します。この機能は 11 月に Frontier に展開されました。

![Auto を有効にした Cowork が複数のサブエージェントでタスクを並行して進めている画面](image-04.png)

仕事を任せる際には、何を任せるかを決めることが最も難しい場合があります。Work IQ を活用した**先回りしたタスクの提案**は、利用者のメール、会議、Teams チャットにある手掛かりを読み取り、次に Cowork に任せるとよいタスクを提案します。たとえば、翌日の顧客との通話の準備や、返信を待っているスレッドへの回答です。提案は入力欄のすぐ下に表示され、1 つ選ぶと Cowork が取りかかります。この機能は 11 月に Frontier に展開されました。

![Cowork の入力欄の下に表示されたタスクの提案。選択するとタスクが開始される](image-05.gif)

**Cowork がブランド キットに対応**したことで、プロンプト内で組織のブランド キットを指定できるようになりました。たとえば、「Contoso のブランド キットを使って、第 3 四半期のレビュー用プレゼンテーションを作成して」と依頼できます。Cowork は作成時にキットの色、フォント、ブランドに合った文体を適用するため、ドキュメントやプレゼンテーションを後から整え直すのではなく、最初からブランドに合ったものを作成できます。この機能は 11 月に展開されました。

Copilot Cowork は、**GCC 環境への対応も拡大**しています。Cowork は GCC の境界内で動作し、お客様のコンテンツを承認済みの政府機関向けエンドポイント内に保持します。Azure Government でホストされる OpenAI モデルを使用し、各機関がすでに利用している ID、アクセス許可、Microsoft Purview の制御と連携するため、新たな信頼モデルを採用する必要はありません。[GCC での一般提供](https://techcommunity.microsoft.com/blog/publicsectorblog/copilot-cowork-is-now-generally-available-in-gcc-delegate-multi-step-work-inside/4574184)の詳細をご覧ください。この機能は [11 月に GCC に展開され、12 月に GCC-High にも提供されます](https://www.microsoft.com/microsoft-365/roadmap?id=571637)。

採用通知から取引先との契約まで、人事チームは正確性、精密さ、一貫性が求められる重要なドキュメントを扱います。**Cowork と Word 向けの HR Documents & Policies プラグイン**により、Copilot はドキュメントについて情報源に基づく回答を提供し、承認済みテンプレートから下書きを作成します。また、ガイダンスに照らしたドキュメントのレビュー、ポリシー間の矛盾の検出、署名や公開の前にドキュメントの準備が整っているかの確認も行います。組織独自のテンプレート、ポリシー、基準を活用することで、人事チームはドキュメントのレビューや下書きにかける時間を減らし、支援する人々により多くの時間を使えます。[HR Documents & Policies プラグイン](https://marketplace.microsoft.com/product/wa200013043)の詳細をご覧ください。このプラグインは 11 月に展開されました。

![Copilot アプリのプラグイン ページに表示された HR Documents & Policies プラグイン](image-06.png)

<a id="powerpoint"></a>

### Copilot in PowerPoint のブランド キットの改善、新しい参照元、営業スキル

PowerPoint のブランド キットで、**ブランドに沿ったコンテンツの管理、共有、更新をより柔軟に行える**ようになりました。既存キットの複製、組織内の特定の人との共有、ブランド キット内でのテンプレートの直接編集により、ブランドの一貫性を保ちながら、対象者に合わせてコンテンツを調整できます。ゼロから作成する代わりに既存キットを活用し、必要な人とアセットを共有して、テンプレートを 1 か所で最新に保てます。ブランド アセットの管理にかける時間を減らし、組織のブランドを反映したプレゼンテーションの作成により多くの時間を使えます。この機能は 11 月に展開されました。

<div style="position: relative; width: 100%; aspect-ratio: 16 / 9;">
<iframe src="https://medius.microsoft.com/Embed/video-nc/0bae75e5-c972-43c4-a75c-83c17b530970?r=1047901463035" title="Brand kit enhancements, new sources, and sales skills for Copilot in PowerPoint" allow="autoplay 'none'" allowfullscreen="allowfullscreen" frameborder="0" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;" sandbox="allow-scripts allow-same-origin allow-forms"></iframe>
</div>

**ブランド キットでロゴを利用できる**ようになりました。承認済みのブランド アセットとガイダンスをまとめ、一貫した、ブランドに合ったプレゼンテーションを作成できます。ブランド管理者は、PowerPoint テンプレート、ロゴ、色、フォント、画像、その他のブランド ガイダンスを含むブランド キットを作成・公開できます。利用者は Copilot in PowerPoint でキットを選択し、生成するプレゼンテーションに適用できます。承認済みのブランド設定を手動で適用する手間を減らしながら、プレゼンテーション全体でブランドの一貫性を維持するのに役立ちます。[Microsoft Copilot で公式ブランド キットを作成・管理する方法](https://support.microsoft.com/en-us/microsoft-365-copilot/create-and-manage-official-brand-kits-in-the-microsoft-365-copilot-app)の詳細をご覧ください。この機能は 11 月に展開されました。

Copilot in PowerPoint は、ファイルに加えて、**メール、会議、Teams チャット、人を参照元として明示的に指定**できるようになりました。Copilot のプロンプト入力欄で選択画面を開いて参照元を選び、必要な内容を依頼すると、そのコンテンツからスライドが作成されます。たとえば、「この会議の決定事項と担当者を含む振り返りを、5 枚のスライドで作成して」と依頼できます。コピーして貼り付ける手間が減り、適切な参照元に基づく、より正確なスライドを作成できます。白紙からではなく、利用者の実際の仕事を起点に、最初の下書きをよりすばやく作成できます。この機能は 11 月に展開されました。

![PowerPoint の作成内容を指定するプロンプト入力画面](image-07.png)

**Copilot in PowerPoint と Cowork の新しい営業スキル**は、営業活動の各段階でよくある場面に合わせて、プレゼンテーションの作成、調整、仕上げを支援します。既存の顧客情報や業務のコンテキストを活用する、用途に特化したスキルを選び、次のようなさまざまな営業活動向けのプレゼンテーションを作成できます。

- プロジェクトのキックオフ資料を作成する
- 営業提案資料を作成する
- リーダー向けに営業状況を要約する
- 営業パイプラインをレビューする
- 提案依頼への回答の下書きを作成する
- 顧客とのレビュー資料を準備する

営業担当者は、ゼロからプレゼンテーションを作る時間を減らし、優先事項をより明確に伝え、顧客とのやり取りや商談を進めることにより多くの時間を使えます。[Copilot Cowork の営業スキルを使うための組織の準備](https://learn.microsoft.com/dynamics365/sales/use-copilot-cowork-sales-skills)と、[PowerPoint と Cowork で営業スキルを使う方法](https://support.microsoft.com/powerpoint/copilot/use-sales-skills-in-powerpoint-and-cowork)の詳細をご覧ください。これらのスキルは 11 月に展開されました。

<div style="position: relative; width: 100%; aspect-ratio: 16 / 9;">
<iframe src="https://medius.microsoft.com/Embed/video-nc/b6b9c3fb-7529-4c28-81db-a91869a4c5c0?r=554171745587" title="New sales skills in Copilot in PowerPoint" allow="autoplay 'none'" allowfullscreen="allowfullscreen" frameborder="0" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;" sandbox="allow-scripts allow-same-origin allow-forms"></iframe>
</div>

Microsoft Teams の PowerPoint Live で使える対話型スライドでは、会議の参加者が**対話型コンテンツをそれぞれ操作し、要点や詳細を確認**できます。プロジェクトのタイムラインをたどったり、ダッシュボードや図の詳細を掘り下げたりする際に、発表者や他の参加者の表示を変えることなく、自分に最も関係のある情報に注目できます。発表者は会話を続けながら、参加者が柔軟にコンテンツを確認できるようにします。PowerPoint の対話型スライドにより、会議の流れの中でより深く理解でき、参加者が内容により関わりやすいプレゼンテーションになります。この機能は 11 月に展開されました。

<div style="position: relative; width: 100%; aspect-ratio: 16 / 9;">
<iframe src="https://medius.microsoft.com/Embed/video-nc/739673b0-bec2-46f6-a26a-7142b8d2f167?r=727714360064" title="Interactive slides with PowerPoint" allow="autoplay 'none'" allowfullscreen="allowfullscreen" frameborder="0" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;" sandbox="allow-scripts allow-same-origin allow-forms"></iframe>
</div>

<a id="teams"></a>

### Copilot in Teams のインテリジェントな通話委任と逐次通訳

Teams の着信は、利用者の仕事が一段落するまで待ってはくれません。**インテリジェントな通話委任**は AI による通話支援を提供し、利用者が特に重要な会話に集中できるようにします。電話に応答して用件などのコンテキストを集めることで、利用者が電話に出て相手と話すかどうかを判断するのを助けます。Microsoft Bookings との連携を通じてフォローアップの予定を設定し、より都合のよい時間に相手と再び話すこともできます。この機能は [11 月にパブリック プレビューに展開されました](https://www.microsoft.com/microsoft-365/roadmap?id=565216)。

<div style="position: relative; width: 100%; aspect-ratio: 16 / 9;">
<iframe src="https://medius.microsoft.com/Embed/video-nc/09effe1c-2a61-48d2-9f29-43876c8d6486?r=841973674772" title="Intelligent Call Delegation" allow="autoplay 'none'" allowfullscreen="allowfullscreen" frameborder="0" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;" sandbox="allow-scripts allow-same-origin allow-forms"></iframe>
</div>

Teams Meetings の Interpreter エージェントに、新しい対話型モードである**逐次通訳**が加わりました。2 つの言語を使う Teams 会議で、全員が 1 つの会話に参加できるようにします。利用条件を満たす主催者が有効にすると、発言者が話し終えるたびにその発言を通訳し、通訳音声をすべての会議参加者に再生します。逐次通訳は、支出ポリシーの設定後、利用条件を満たす主催者に対して Copilot Credits を通じて使用量に応じて課金されます。既存の同時通訳モードに変更はありません。引き続き個人で音声を聞くための機能であり、Microsoft Copilot ライセンスを持つ、利用条件を満たす会議参加者には、月 20 時間が含まれます。この機能は [11 月に展開されました](https://www.microsoft.com/microsoft-365/roadmap?id=557180)。

<div style="position: relative; width: 100%; aspect-ratio: 16 / 9;">
<iframe src="https://medius.microsoft.com/Embed/video-nc/067f250a-7137-4564-9fa6-de3fcdf652e2?r=949256548888" title="Interpreter Delivery" allow="autoplay 'none'" allowfullscreen="allowfullscreen" frameborder="0" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;" sandbox="allow-scripts allow-same-origin allow-forms"></iframe>
</div>

<a id="sharepoint"></a>

### Copilot in SharePoint の AI 入力ウィジェットと最新データに連動するカスタム ビュー

Copilot in SharePoint に、**AI 入力ウィジェットとコンテンツのプレビュー**が加わりました。保存済み・未保存のプレビュー コンテンツをチャットと並べて確認できます。また、Copilot が作成した HTML フォームを操作し、入力内容を確認してチャットに送り返すこともできます。SharePoint で Copilot が作成した内容を、確定する前に確認・調整しやすくなります。この機能は [11 月に展開されました](https://www.microsoft.com/microsoft-365/roadmap?id=574106)。

![ライブラリのフォルダー構成を示す依頼に対し、18 個のフォルダーを一覧にした対話型 HTML プレビューを表示する Copilot](image-08.png)

Copilot in SharePoint を使って、**SharePoint のドキュメント ライブラリやリストの、最新データに連動するカスタム ビューを作成**できるようになりました。表示したい内容を説明すると、Copilot がリストのデータやドキュメントを、ダッシュボードやタイムラインなどの視覚的な表示に変換します。元のデータが変わると、表示も自動的に更新されます。チームはビューを作り直さなくても、仕事の最新状況を把握できます。この機能は 10 月に展開されました。

![主な指標とグラフを示す SharePoint のキャンペーン実績ダッシュボードと、その横の Copilot ウィンドウ](image-09.png)

**Work IQ と Copilot アプリの SharePoint ツール**により、Copilot とエージェントは 60 を超える SharePoint 操作を利用できるようになりました。リスト、ライブラリ、ファイル、フォルダー、検索、承認、ルール、Quick Steps、バージョン管理などの操作が含まれます。Copilot とエージェントが SharePoint 関連のタスクをより効果的に完了するのに役立ちます。この機能は [11 月にパブリック プレビューに展開されました](/blog/introducing-sharepoint-tools-in-work-iq/)。

![プロジェクト フォルダーの名前変更と整理の計画を依頼された Cowork](image-10.png)

**Work IQ の SharePoint コンテキストの強化**により、カスタム エージェントがドキュメントをより深く理解できるようになります。Markdown 形式のドキュメント コンテンツ、画像とサムネイル、要約、ファイル内のセマンティック検索をエージェントに提供します。カスタム エージェントが SharePoint のコンテンツをよりよく理解し、タスクを効果的に完了するためのコンテキストとして活用するのに役立ちます。この機能は 11 月にパブリック プレビューに展開されました。

![スキャンした工場のフロア図を分析し、HTML レポートを作成するよう依頼された Cowork](image-11.png)

<a id="onenote"></a>

### Copilot in OneNote

Copilot in OneNote では、**一度メモを取れば、最初から作り直すことなく、各 Office アプリの形式でファイルを作成**できます。顧客との会議のメモから Word の顧客向け FAQ、計画のメモから Excel のプロジェクト タイムライン、製品のアイデアから PowerPoint の製品提案資料を作成し、そのまま Word、Excel、PowerPoint で編集を続けられます。**Copilot は、メモをまとめたり、簡単なタスクを実行したりする**こともできます。対象は、ページ、セクション、1 つのノートブック、すべてのノートブックから選べます。コンテキストをつなぎ合わせたり資料を準備したりする時間を減らし、活用することにより多くの時間を使えます。これらの機能は [11 月に Frontier に展開されました](https://www.microsoft.com/microsoft-365/roadmap?id=573446)。

![すべてのノートブックにある持続可能性への取り組みに関するメモを、エグゼクティブ サマリーにまとめるよう依頼する画面](image-12.png)

## IT 管理者向けの機能

<a id="insights"></a>

### Insights Agent

**Microsoft 365 Insights Agent は、組織がエージェントの導入状況、利用状況、利用者のフィードバックを把握するのを支援します**。Microsoft Copilot Chat (Copilot Chat) で自然言語の質問を使って確認できます。利用者は、エージェントごとのアクティブ ユーザー数、継続利用率、導入傾向などの指標を調べられます。IT 管理者がフィードバックの共有を有効にしている場合、エージェントの所有者として確認済みの利用者は、評価やコメントも確認できます。一貫した、集計済みの利用状況の分析情報と利用者のフィードバックを使い、組織がエージェントの導入状況を監視し、改善の機会を見つけ、情報に基づいた判断を行うのに役立ちます。[Microsoft 365 Insights Agent](https://learn.microsoft.com/plugins/insights-agent-overview)の詳細をご覧ください。このエージェントは 11 月に展開されました。

![](image-13.png)

<a id="onboarding"></a>

### Microsoft 365 管理センターでの管理者主導の Copilot オンボーディング

**管理者主導の Copilot オンボーディング**は、Copilot アプリでガイド付きの、利用者に合わせた学習体験を提供し、組織の Microsoft Copilot 導入を後押しします。Learning Agent を活用し、プロンプトの基本、業務に応じたシナリオ、AI の安全性を扱う、役割別の短い学習活動を提供します。内容は、各利用者の Copilot への習熟度とライセンスの割り当てに合わせて調整されます。IT 管理者が組織全体で Copilot のオンボーディングを広げながら、利用者が日々の仕事で Copilot を最大限に活用するためのスキルと自信を得られるようにします。この機能は 12 月に Frontier に展開され、1 月に全世界へ展開されます。

![Microsoft 365 管理センターの Copilot 設定で、Microsoft 365 Copilot のオンボーディング手順を表示している画面](image-14.png)

*ご存じですか。[Microsoft Copilot ロードマップ](https://aka.ms/microsoftcopilotroadmap)では、生産性向上アプリとインテリジェントなクラウド サービスの最新情報を確認できます。[Microsoft 365 Copilot のリリース ノート](https://learn.microsoft.com/copilot/microsoft-365/release-notes?tabs=all)では、一般提供されている Microsoft 365 Copilot の機能をプラットフォーム別に確認できます。開発中、近日提供予定、一般提供済みの機能を、定期的に確認してください。この記事に記載した日付は暫定的なものであり、変更される可能性があります。*
