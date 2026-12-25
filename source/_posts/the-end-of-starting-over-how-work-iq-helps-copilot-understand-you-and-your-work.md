---
title: "説明を繰り返さずに仕事を続ける: Work IQ のメモリとコンテキスト"
date: 2026-11-25 10:37
lastupdate: 2026-12-25
tags:
  - Work IQ
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "4.0.0"
  source_url: https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/the-end-of-starting-over-how-work-iq-helps-copilot-understand-you-and-your-work/4571169
---
※ この記事は、[The End of Starting Over: How Work IQ helps Copilot understand you and your work](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/the-end-of-starting-over-how-work-iq-helps-copilot-understand-you-and-your-work/4571169) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

単なるプロンプトへの応答を超えて、より効果的なパートナーへ進化する AI。Microsoft Ignite 2026 では、AI に役割や好み、仕事の背景を毎回説明する負担を減らすため、Work IQ のメモリとコンテキストの進化が紹介されました。

Work IQ は、Copilot とエージェントを支えるインテリジェンス レイヤーです。Microsoft 365 のメール、会議、チャット、ファイルと、Dynamics 365、Power Apps、コネクタ経由の業務データを組み合わせます。原文では、19.5 エクサバイトの Microsoft 365 データ、OneDrive と SharePoint の 3 兆ファイル、毎分約 35,000 件のグラウンディングされたクエリという規模が示されています。

その基盤には、次の 3 つがあります。

- **メモリ**: 利用者の好みや働き方を継続的に理解します。
- **コンテキスト**: その時点の仕事に関係する情報を回答の根拠にします。
- **スキル**: 組織の知識を、タスクやワークフローで再利用できる指示にします。

メモリが「利用者」を理解するのに対し、コンテキストは「取り組んでいる仕事」を理解するためのものです。たとえば資料作成では、好みの文体や書式と、最新のプロジェクト情報を組み合わせます。これらの活用でも、利用者の設定と組織の Microsoft 365 のセキュリティ・アクセス許可の境界は維持されます。

![メモリ プロファイルを中心に、Copilot、Pages、PowerPoint、Excel、Word で好みを共有する図](memory-across-apps.png)

## 現在の Work IQ のメモリによるパーソナライズ

[2025 年 7 月](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/introducing-copilot-memory-a-more-productive-and-personalized-ai-for-the-way-you/4432059) に[カスタム指示](https://support.microsoft.com/en-us/microsoft-365-copilot/personalize-what-microsoft-365-copilot-remembers#add-custom-instructions-to-copilot-settings)と[保存済みメモリ](https://support.microsoft.com/en-us/microsoft-365-copilot/personalize-what-microsoft-365-copilot-remembers#save-memories-using-copilot-chat)が導入され、2026 年 3 月には[チャット履歴](https://support.microsoft.com/en-us/microsoft-365-copilot/personalize-what-microsoft-365-copilot-remembers#revisit-your-chat-history)が加わりました。

利用者は Microsoft 365 Copilot Chat (Copilot Chat) の [設定] > [パーソナライズ] から、[パーソナライズの管理](https://support.microsoft.com/en-us/microsoft-365-copilot/manage-copilot-memory-in-microsoft-365-copilot)を行えます。有効・無効の切り替えに加え、保存済みメモリとカスタム指示の確認、更新、消去ができます。管理者向けの Enhanced Personalization は既定で有効で、テナント全体または Microsoft Entra グループを使って特定の利用者に対して無効化できます。

![](memory-citations.gif)

## Work IQ のメモリの新機能

- **Microsoft 365 アプリを横断するメモリ** (一般提供に向けて展開中): Word、Excel、PowerPoint、Workspaces、Pages、Outlook、Teams での文体や書式などの好みを学習し、アプリをまたいだパーソナライズに活用します。
- **メモリの引用** (一般提供済み): 回答の [Sources] から [Personalization] タブを開くと、回答に使われたカスタム指示、保存済みメモリ、会話から学習したメモリ、過去のチャットを確認できます。引用先のチャットに戻ったり、保存済みメモリを確認・削除したりできます。引用はメモリが回答に実質的な影響を与えた場合だけ表示され、メモリ設定に従います。
- **メールの文体** (一般提供に向けて展開中): 文体、メッセージの構成、相手や状況による書き分けを学習し、利用者らしいメールの下書き作成を支援します。
- **MCP ツール経由のメモリ** (2026 年 12 月までパブリック プレビュー、2027 年 1 月に一般提供へ展開): 承認されたエージェントが Work IQ MCP 経由でメモリ プロファイルを読み取れます。提供開始時の対象は、カスタム指示、保存済みメモリ、Copilot のチャット履歴から得られたメモリです。

![回答のパーソナライズに使われた過去のチャットを示す引用カード](past-chat-citation.png)

## 現在の Work IQ のコンテキストによる業務情報の活用

コンテキストは、目標、共同作業者、業務上の制約と、Teams チャット、Outlook メール、会議の文字起こし、Office ドキュメントなどを結び付けます。既存の人物・組織情報も利用でき、専門知識、役割、チーム、報告関係について Copilot に質問できます。

## Work IQ のコンテキストの新機能

組織の正式な人物・組織データ、スキル、目標やワークフロー、分析的な推論、組織固有の用語や定義を組み合わせる機能が拡充されます。既存のアクセス許可とデータ アクセス制御は維持されます。

- **People Skills の情報拡充**: チームを横断して従業員のスキルや能力を把握し、仕事に必要な専門知識を探すことを支援します。**12 月まで一般提供への展開を進めます。**
- **組織インテリジェンスの拡充**: 組織の構造、用語、定義、ポリシーを反映した回答や、組織データを横断する分析・計算を支援します。**組織の正式な人物・組織データと分析的な推論は 12 月まで一般提供への展開を進め、組織コンテキストは 12 月まで Frontier で展開します。**

![従業員と管理者の指標、報告階層、改善の機会、対話型の組織図をまとめたダッシュボード](organizational-intelligence.png)

## Microsoft Ignite の関連セッション

原文では、次のセッションが紹介されています。

- [LTG1178: The End of Starting Over: AI That Understands Your Work](https://ignite.microsoft.com/en-US/sessions/1787856664277001EvZO-1791588330550001CpxQ?source=sessions): メモリとコンテキストの連携。
- [BRK210: Work IQ: Powering Copilot for the Frontier Firm](https://ignite.microsoft.com/en-US/sessions/BRK210): Work IQ の新機能と組織での活用。
- [THR853: Build AI-ready teams with Work IQ people and organizational context](https://ignite.microsoft.com/en-US/sessions/1787856575177001Eg2u-1791587925940001Fz7Y?source=sessions): 人物・組織コンテキストを使ったチームとワークフローの変革。

詳しくは、[Ignite で発表された Work IQ の新機能](https://techcommunity.microsoft.com/blog/microsoft_365blog/whats-new-in-work-iq-at-ignite-2026-agents-that-get-work-done/4572219)と、[人物・組織コンテキストの関連記事](https://aka.ms/orgcontext/igniteblog)をご覧ください。

今後はメモリを Copilot アプリ以外にも広げ、コンテキストでさらに多くの業務情報をつなぐ方針です。スキルとともに、利用者にとって重要なことを基に構築し、目の前のタスクに根拠を置きながら、仕事を最初から説明し直す負担を減らす基盤となります。
