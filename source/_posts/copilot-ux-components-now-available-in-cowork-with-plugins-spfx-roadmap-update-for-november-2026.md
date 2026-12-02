---
title: "Copilot UX components がプラグインで Cowork に対応: 2026 年 11 月の SPFx ロードマップ"
date: 2026-11-30 12:14
tags:
  - Copilot Development
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "1.0.0"
  source_url: https://devblogs.microsoft.com/microsoft365dev/copilot-ux-components-now-available-in-cowork-with-plugins-spfx-roadmap-update-for-november-2026/
---
※ この記事は、[Copilot UX components now available in Cowork with plugins – SPFx roadmap update for November 2026](https://devblogs.microsoft.com/microsoft365dev/copilot-ux-components-now-available-in-cowork-with-plugins-spfx-roadmap-update-for-november-2026/) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

1 か月前の 10 月 28 日、Copilot UX components が [SharePoint Framework (SPFx) 1.24 で一般提供 (GA)](/blog/copilot-ux-components-are-generally-available-bring-interactive-experiences-into-copilot/) になりました。プレビュー期間中から一般提供後まで、サンプルを試し、Issue を報告し、[コミュニティ コール](https://aka.ms/community/calls)に参加してフィードバックを寄せてくださった皆さま、ありがとうございます。皆さまの声がこのリリースを形づくり、その後の開発にも引き続き反映されています。

今月は大きなお知らせがあります。**Copilot UX components が、プラグインとしてパッケージ化することで、Copilot Cowork (Cowork) でもサポートされ、利用できるようになりました!** プラグインを使うと、従業員の依頼内容に応じて、標準の Copilot チャットや Cowork にコンポーネントが表示されます。利用者が最初に特定のエージェントを探して開く必要はありません。また、プラグインはほかの Microsoft 365 アプリと同じ管理ツールで管理されるため、誰に何を提供するかを IT 部門が制御できます。

今回の更新内容は次のとおりです。

- Cowork での Copilot UX components のプラグイン対応: サポートと提供を開始。デモ動画も紹介
- SPFx 1.25 でのプレビューを計画している、新しい UX モデルである **SharePoint のシングル ページ アプリ**を先行紹介
- 今月のその他の SPFx ニュースへのリンク: Copilot UX components の一般提供、SPFx 1.24.2、SPFx Dev Skills のテスト結果、12 月 2 日まで実施中の[開発者アンケート](https://aka.ms/spfx/feedback)
- 更新した SPFx ロードマップ

これまでと同じく、開発はコミュニティとともに進めています。GitHub の Issue、コミュニティ コールでの質問、サンプル、アンケートへの回答の 1 つひとつが、次に進む方向を決める助けになります。

## 提供開始: Cowork での Copilot UX components のプラグイン対応

[9 月の更新](https://devblogs.microsoft.com/microsoft365dev/sharepoint-framework-spfx-roadmap-update-september-2026/)では、Copilot UX components を利用者に届けたい場所の 1 つとして Cowork を挙げました。今回、この対応が実現し、利用できるようになりました!

一般提供時点では、宣言型エージェントとその Copilot UX components を、1 つの SPFx ソリューションとしてまとめて提供します。利用者がエージェントを開くと、会話の中にコンポーネントが表示されます。使うべきエージェントがわかっている場合には適した方法ですが、多くの利用者は、必要なことをそのまま Copilot に尋ねます。

プラグイン対応では、Copilot UX components を、スキルやその他のアセットとともにプラグインとしてパッケージ化します。プラグインが展開され、対象のコンテキストで有効化されると、Copilot が利用者の意図を検出し、標準の Copilot チャットや Cowork に適切なコンポーネントを直接表示します。別のエージェントに切り替える必要も、利用者が何かを有効にする必要もありません。プラグインが提供されている利用者は、その機能をそのまま使えます。

<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/EJskzYACUsA?feature=oembed&autoplay=0&playsinline=1&controls=1" title="Copilot UX components の Copilot Cowork およびプラグイン対応の発表" allow="accelerometer; autoplay 'none'; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

### 動画で紹介する内容

デモは、特定のエージェントに対象を絞っていない、通常の Copilot チャットから始まります。企業のプラグインを、管理センターからすべての従業員に一元的に展開しています。そのため、依頼の意図が一致すると、その場でコンポーネントを利用できます。

- 「今日は何に集中すればよいですか?」と尋ねると、長いテキストやリンクの羅列ではなく、バックエンド システムに接続した個人用ダッシュボードが表示されます。学習、優先度の高いメール、Outlook への直接の移動が用意されています。
- 判断待ちの休暇申請を尋ね、そのまま会話の中で承認します。別のツールに切り替える必要はありません。
- 過去 1 週間から過去 1 年まで、会社の株価の動きを対話型のグラフで確認します。
- ヘルシンキのランチについて尋ねると、コンポーネントがプロンプトから場所を読み取ります。そのままシンガポールのメニューと比較することもできます。
- Johanna のよい仕事を称賛したいと伝えると、Johanna がすでに選択された称賛用コンポーネントが表示されます。文字入力は必須ではなく、音声も使えます。
- 14:00 に 4 人で使う会議室を依頼すると、時刻、日付、人数、プロフィールにあるオフィスがすでに入力された予約用コンポーネントが表示されます。会議室を選び、内容を確認して確定します。
- 全画面モードを使うと、洗練されたポータルのようなエクスペリエンスを Copilot の中で直接利用できます。

Cowork でコンポーネントを読み込んでいる間、サイド パネルには、その依頼に対して自動検出され、使用されたプラグインが表示されます。AI が意図を理解し、コンポーネントが、場所、人、時刻など、プロンプトの詳細に合わせて動作します。

**これらは、実際に機能する React と JavaScript のコンポーネントです。** カードに表示できる内容に限定されないため、各エクスペリエンスで何をできるようにするかを自分で決められます。動画では従来のイントラネットのシナリオを中心に紹介していますが、同じモデルを、イノベーション ハブ、従業員向けエージェント、IT コンシェルジュ サポート、人事、出張、経費、その他 Copilot に組み込みたいあらゆる業務プロセスに利用できます。

### 使い慣れた管理ツールによる一元的な制御

企業にとって、ここが最も重要な点です。プラグインは、Teams アプリ、Copilot エージェント、Office アドインと同じ Microsoft 365 アプリ パッケージ形式を使い、同じ管理ツールで管理します。Microsoft 365 管理センターの [Agents] > [Tools] で、管理者が、どの従業員にどのプラグインを提供するかを一元的に決めます。

- 組織全体、または特定の利用者やグループにプラグインを展開します。展開されたプラグインは自動的に取得されるため、従業員が探したりインストールしたりする必要はありません。
- すべての利用者、または選択した利用者とセキュリティ グループだけに、プラグインを利用可能にします。
- プラグインをブロックし、テナント内の誰も使えないようにします。

動画も、まさにこの構成です。プラグインを 1 回、すべての従業員に一元的に展開し、その後は Copilot が意図に応じて処理します。詳細は、[Manage plugins for Copilot Cowork](https://learn.microsoft.com/copilot/cowork/cowork-manage-plugins) をご覧ください。

コンポーネントは引き続き SPFx で構築し、自分の Microsoft 365 テナントでホストします。プラグインによって変わるのは、パッケージ化の方法と、利用者への届け方です。このモデルのおさらいは、[一般提供の発表](/blog/copilot-ux-components-are-generally-available-bring-interactive-experiences-into-copilot/)をご覧ください。

### 開発を始めるには

今日から開発を始められます。現時点では、プラグイン パッケージを手動で作成します。ドキュメントで各手順を説明しています。SPFx 1.25 では、このためのビルド設定を提供し、プラグインを Copilot UX components のパッケージ化の選択肢にすることを検討しています。Copilot UX components 全般と同様に、利用者には Microsoft Copilot のライセンスが必要です。

**ドキュメント: [Manually package a Copilot UX component as a plug-in](https://learn.microsoft.com/sharepoint/dev/spfx/copilot/package-copilot-ux-component-as-plugin)**

動画で紹介しているサンプル ソリューションは、[Copilot UX Component のサンプル ギャラリー](https://pnp.github.io/spfx-copilot-components/samples/zava-one-hub/)から入手できます。このサンプルには、GitHub の[サンプル プラグイン](https://github.com/pnp/spfx-copilot-components/tree/main/samples/zava-one-hub/zava-one-hub-plugin)構成も含まれています。

## 次に登場する機能: SharePoint のシングル ページ アプリ

[![SPFx のシングル ページ アプリの画像](spfx-single-page-apps.webp)](spfx-single-page-apps.webp)

次の大きな機能である、SharePoint の新しいシングル ページ アプリ (SPA) モデルを先行紹介します。現在、SPFx の Web パーツは SharePoint ページのセクション内に配置されます。シングル ページ アプリでは、**SPFx ソリューションがサイトのウェルカム ページ全体を制御**します。ページ内の 1 つの領域だけでなく、キャンバス全体を使えます。

これは SharePoint の新しい UX モデルであり、**UX の可能性を制限なく広げます**。小規模なアプリ、業務アプリ、没入感のあるポータル、イントラネットのホーム画面など、Web 向けに作れるあらゆるものを、SPFx とすでに持っているスキルで構築できます。

SharePoint だけにとどまりません。同じエクスペリエンスを Microsoft Teams に公開したり、Copilot UX components を使って Microsoft Copilot の全画面モードに組み込んだりできます。もちろん、デスクトップとモバイルの両方に対応します。**一度構築すれば、利用者が働くさまざまな場所に届けられます。**

### このモデルに期待する理由

**UX に集中し、SPFx で届ける。** 必要なエクスペリエンスを自由に実装できます。SPFx は、それをテナント内で簡単かつ安全にホストするための仕組みです。サーバーを運用したり、別のホスティング環境を構築し、セキュリティを確保し、保守したりする必要はありません。

**業界標準を基盤とし、独自技術に依存しない。** シングル ページ アプリは、標準的な Web 技術と使い慣れたフレームワークやライブラリを使うため、どの Web 開発者も優れたエクスペリエンスを簡単に作れます。

**どのエージェント型エンジンでも自然言語を使える。** 作りたいエクスペリエンスを説明し、選んだエージェントとモデルに、実際にコードで実装したソリューションとして構築してもらえます。自分でコードを書くこともできます。特定のツールに縛られず、どちらの方法でも、テナント内の簡単で安全なホスティングを利用できます。

シングル ページ アプリは SPFx で構築され、SharePoint で実行されるため、次の利点もあります。

- **ストレージとしての SharePoint。** アプリのデータを SharePoint のリストやライブラリに保存できます。アクセス許可、バージョン管理、検索、Microsoft Purview のポリシーがすでに用意されています。
- **ほかの SPFx ソリューションと同じ API アクセス。** Microsoft Graph や SharePoint API を呼び出したり、ほかの場所からデータを取り込んだりできます。Microsoft Entra ID で保護された Web API、Azure Functions、Dataverse、API 経由でアクセスする独自のデータベースなどを利用できます。
- **認証、セキュリティ、コンプライアンスを含む。** SharePoint がサインインとセキュリティを担い、アプリは Microsoft 365 テナントのコンプライアンス境界内で動作します。
- **委任されたアクセス許可。** アプリはサインインした利用者に代わって動作するため、利用者が見たり操作したりできるのは、すでにアクセス権があるものだけです。当初は、シングル ページ アプリが、ほかの SPFx ソリューションと同じ API アクセス許可とスコープを共有します。また、ソリューションごとに固有の Microsoft Entra ID アプリ登録をサポートすることも検討しています。
- **管理者によるガバナンスを組み込む。** 管理者は、テナントに展開するものと、アクセスできる API を引き続き制御できます。
- **SharePoint サイトはそのまま残る。** サイトを開くとアプリが表示されますが、ドキュメント ライブラリ、リスト、アクセス許可、共有、検索など、サイトのほかの機能は維持されます。

SPFx 1.25 でのプレビューと、SPFx 1.26 での一般提供を計画しています。プレビューが近づいたら、詳細、サンプル、ドキュメントを公開します。このモデルで皆さまが何を作るのか、楽しみにしています!

[![2026 年 11 月の SPFx ロードマップ記事の概要画像](spfx-nov-roadmap-blog-post-graphics.webp)](spfx-nov-roadmap-blog-post-graphics.webp)

## 今月のその他の SPFx ニュース

### Copilot UX components が一般提供に

10 月 28 日に SPFx 1.24 をリリースし、Copilot UX components が一般提供になりました。React 18 と Node.js 24、26 のサポートも含まれます。まだ確認していない場合は、ライセンス、対応クライアント、開発の始め方について、[一般提供の発表](/blog/copilot-ux-components-are-generally-available-bring-interactive-experiences-into-copilot/)をご覧ください。

### SPFx 1.24.2: React 18 の依存関係の修正

SPFx 1.24.2 は 11 月 20 日にリリースされました。小規模なメンテナンス リリースで、React 18 の依存関係に関する 2 つの問題を修正します。画像ヘルパーが原因となる npm インストール時の競合と、pnpm 使用時の TypeScript ビルドの失敗です。いずれかの問題が発生した場合は、[SPFx 1.24.2 のリリース ノート](https://learn.microsoft.com/sharepoint/dev/spfx/release-1.24.2)でアップグレード手順を確認できます。[SPFx の Issue 一覧](https://aka.ms/spfx/issues)に問題を報告してくださった皆さま、ありがとうございます。

### SPFx Dev Skills v1.1.2 を複数のエージェントとモデルでテスト

SPFx Dev Skills v1.1.2 は、既存プロジェクトの React 18 への移行を含め、スキルを SPFx 1.24.1 に対応させます。その効果も測定しました。エージェントとモデルの 7 通りの組み合わせで 105 回の評価を行ったところ、更新したスキルは、すべての組み合わせでアップグレードの品質を向上させました。最大のモデルが常に必要とは限らない理由も含め、詳しい結果は「[SPFx Dev Skills 1.1.2: SPFx 1.24.1 対応を複数のエージェントとモデルで評価](/blog/spfx-dev-skills-for-spfx-1-24-1-tested-across-agents-and-models/)」をご覧ください。スキルは [SPFx Dev Skills リポジトリ](https://github.com/SharePoint/spfx-dev-skills)から入手できます。[Waldek Mastykarz](https://www.linkedin.com/in/waldekmastykarz/) さん、そしてスキルを試してフィードバックを寄せてくださった皆さま、ありがとうございます。

### 締め切り間近: SPFx 開発者アンケートは 12 月 2 日まで

SPFx 開発者アンケートは、2026 年 12 月 2 日 (水) まで実施しています。まだ回答していない場合は、数分時間を取って、SPFx の現在の使い心地と、次に必要なものをお聞かせください。皆さまの回答が、どこに投資するかを決める助けになります。詳細は、「[皆さまの声が SPFx の未来をつくる: 開発者アンケートにご協力ください](/blog/your-voice-shapes-spfx-take-our-developer-survey/)」をご覧ください。

- **アンケートに回答する: [https://aka.ms/spfx/feedback](https://aka.ms/spfx/feedback)**

すでにフィードバックを寄せてくださった皆さま、ありがとうございます! 🙏

## ロードマップ

より予測しやすい、四半期を軸にしたリリース サイクルに向けて改善を続けています。計画が固まるにつれて、Microsoft Learn の公開 [SPFx ロードマップ](https://learn.microsoft.com/sharepoint/dev/spfx/roadmap)も更新しています。今後の SPFx リリースで取り組む、現時点の項目は次のとおりです。

**バージョン 1.24: 2026 年 10 月 28 日 (リリース済み)**

- Copilot UX components の一般提供
- React を使う SPFx ソリューションでの React 18 (18.3.1)
- Node.js 22 に加えて、Node.js 24 と Node.js 26 をサポート
- Copilot UX components を含むソリューションの SharePoint Store での配布
- ビルド時の宣言型エージェントの検証、表示モードの改善、動的なツール検出
- npm audit の指摘事項への対応

**バージョン 1.24.1: 2026 年 11 月 2 日 (リリース済み)**

- 既定のプロジェクト スキャフォールドで、リリース候補パッケージではなく安定版の SPFx パッケージを参照
- 報告された npm 依存関係の脆弱性への対応

**バージョン 1.24.2: 2026 年 11 月 20 日 (リリース済み)**

- 画像ヘルパーと SPFx ランタイム パッケージに関する React 18 の依存関係の修正

**バージョン 1.25: 2026 年 12 月 / 2027 年 1 月 (計画)**

- 現在の手動パッケージ化に代わり、Copilot UX components とスキルをプラグインとしてパッケージ化するためのビルド設定を検討
- SharePoint のシングル ページ アプリ (SPA) モデルのプレビュー
- [SPFx CLI](https://github.com/sharepoint/spfx) の一般提供。更新したオープンソースのテンプレートと、Yeoman ジェネレーターからの移行計画を含む
- 新たな npm audit の指摘事項への対応を含む、依存関係の保守と品質改善
- お客様やパートナーのフィードバックに基づく、その他の候補分野

**バージョン 1.26 (計画)**

- 新機能による Copilot UX components のエクスペリエンスの継続的な改善
- SharePoint のシングル ページ アプリ (SPA) モデルの一般提供
- 新たな npm audit の指摘事項への対応を含む、依存関係の保守と品質改善
- お客様やパートナーのフィードバックに基づく、その他の候補分野

さらに先のリリースに向けて、ナビゲーション カスタマイザーや、リスト内の SPFx を使ったビューを検討しています。対象リリースはまだ決まっていません。

ロードマップの項目は現在の計画を示しており、開発の進捗や、お客様のフィードバックの反映に伴って変わる場合があります。毎月の更新を通じて、引き続き情報をお伝えします。

[![2026 年 11 月時点の SPFx ロードマップの画像](spfx-nov-roadmap-blog-post-roadmap.webp)](spfx-nov-roadmap-blog-post-roadmap.webp)

## 優先して取り組みたい項目

次の項目を重視し、できるだけ早く対応したいと考えています。

- Teams モバイルを含む、Android と iOS での Copilot UX components のモバイル対応は、現在、本番環境への段階的な展開が始まっています。変更はすでに完了しており、まもなく世界中のお客様が利用できるようになります。
- Copilot UX components と SPFx の Teams 機能を組み合わせたソリューションの、Teams への自動同期も、早期の追加対応として計画しています。それまでは、これらのソリューションに手動で作成した Teams パッケージを使用してください。
- プラグインを通じた新しい Cowork 対応を基盤として、Copilot UX components を、さらに多くの Copilot の利用画面に対応させること。
- SPFx 開発者アンケートに寄せられた声を共有すること。

今後の四半期の計画を支えるため、**引き続きフィードバックをお寄せください**。すでに多くのアイデアや機能強化を検討していますが、皆さまの意見をいつでも歓迎します。

## 今後に向けて

SPFx は、コードを書いて Microsoft 365 を拡張し、Microsoft Copilot、SharePoint、Microsoft Teams、Viva Connections、Outlook 向けのエクスペリエンスを構築するための手段です。Copilot UX components が Cowork で利用できるようになり、シングル ページ アプリも登場に向けて進んでいます。Microsoft 365 による自動ホスティングやその他の利点を活用しながら、**お気に入りのツールで構築できる可能性は、これまで以上に広がっています**。

Copilot、Microsoft 365、Power Platform 向けのエクスペリエンスを構築している場合は、[コミュニティ コール](https://aka.ms/community/calls)にご参加ください。毎週開催し、ライブ デモ、製品の最新情報、質問の時間を用意しています。皆さまのデモも歓迎です。SPFx と Copilot UX components で何を作っているのか、ぜひご紹介ください。コールの詳細とコミュニティのアセットは、[https://aka.ms/community/home](https://aka.ms/community/home) にあります。

毎月の SPFx ロードマップ更新は、[Microsoft 365 Developer Blog](https://devblogs.microsoft.com/microsoft365dev) で確認できます。[LinkedIn](https://www.linkedin.com/showcase/microsoft365dev) と [X](https://x.com/microsoft365dev) もフォローして、最新情報をご確認ください。この記事へのフィードバックや意見がある場合は、コメントをお寄せください。返信します。

最後に、**コミュニティの皆さまに心から感謝します**。MVP、パートナー、お客様、コミュニティ コールの発表者、サンプルの提供者、Issue を報告する方、アンケートに回答する方、ほかの人を支える方、すべての皆さまが対象です。皆さまが毎月 SPFx を形づくっています。これからも一緒に、すばらしいものを作っていきましょう。

次のロードマップ更新は 12 月にお届けします。

楽しくコードを書き、楽しく作りましょう! 共有は思いやりです! 🧡
