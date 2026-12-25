---
title: "Work IQ のコンテキスト機能がエージェント向けに利用可能に"
date: 2026-12-25 11:57
tags:
  - Work IQ
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "1.0.0"
  source_url: https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/now-available-work-iq-context-enhancements-for-agents/4583052
---
※ この記事は、[Now available: Work IQ context enhancements for agents](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/now-available-work-iq-context-enhancements-for-agents/4583052) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

Work IQ は、コンテキスト、メモリ、スキルという 3 つの基盤機能を通じて、Copilot とエージェントが利用者の業務を理解するのを支援します。すでに質問に適したコンテンツを検索できますが、ファイルは AI 向けに作成されているわけではありません。1 つの文書にはスキャン画像、表、グラフ、詳細な情報が含まれる場合があります。文書が複雑になるほど、AI が重要な情報を見つけるのは難しくなります。その影響は回答の速度と品質に表れます。

そのため Microsoft Copilot (Chat、Cowork、Autopilot を含む)は、Work IQ のコンテンツ インテリジェンスを強化し、ファイルの意味を理解および推論できるようにしました。この機能を Copilot アプリの範囲外へ広げています。Microsoft Ignite では、これらの機能を Microsoft Copilot Studio と Work IQ MCP サーバーに提供すると[発表](https://aka.ms/ODSPIgnite2026)しました。**現在パブリック プレビューで利用可能で、エージェントはアクセス許可、監査、ガバナンスを組み込んだ状態でコンテンツを読み取り、理解し、ナビゲートできます。**

## 仕組み

これらの機能はバックグラウンドで動作し、エージェントが必要なときに利用できる状態にします。処理は 3 ステップです。

1. **ファイルを読み取る:** テキスト、表、画像、スキャン画像など、元の形式でコンテンツを解析します。
2. **構造をマッピング:** 見出し、段落、表、ページ、画像、コメント、およびそれらの関係を示す、文書の構造化モデルを作成します。
3. **AI 対応バージョンを作成:** モデルを、構造を維持したクリーンで読みやすいテキストへ変換します。表は表、見出しは見出しのままなので、AI は重要な内容と関連性を把握できます。

<div class="medius-embed mceNonEditable" style="width: 100%; aspect-ratio: 16 / 9; height: auto; border: 0;" data-medius-session-guid="607d6d1f-239a-4620-8733-d0aa26d1d726" data-medius-variant="nc">Medius 動画を読み込んでいます…</div>

Copilot に質問すると、Work IQ は元のファイルではなく、その AI 対応バージョンを参照します。エージェントにはテキストだけでなく、ファイルの画像とサムネイル、長い文書をナビゲートする目次、ファイル内の適切な箇所を検索する意味検索が提供されます。これはインテリジェント コンテキストの実例です。ファイル全体を先頭から読むのではなく、Work IQ は質問に答える箇所へ直接移動し、必要な内容だけを取得します。

## コンテンツの AI リテラシー

これらの新しいコンテキスト機能により、Work IQ はコンテンツを AI がネイティブに理解できるバージョンへ変換します。ファイルを読み取る作業がすでに完了しているため、Copilot とエージェントは利用者の質問に集中できます。社内の初期テストでは、この機能により次の結果が得られました。

- 各ファイルの読み取りにかかる負荷が減るため、応答が高速化し、レイテンシが約 10% 低下
- 回答を得るまでのツール呼び出しが 13% 減り、効率が向上
- ファイルのダウンロードが約 79% 減り、コンテンツを保存したまま管理できるため、セキュリティ、コンプライアンス、ガバナンスの態勢を維持

## Copilot 用に構築され、SharePoint tools と連携

これらの機能は、Copilot in SharePoint の背後にあるコンテンツ理解の仕組みに基づいて、Copilot Chat 向けに最初に構築されました。6 つの業界を対象とした Microsoft の評価では、Copilot in SharePoint でコンテンツを充実させ、構造化した場合、Copilot の精度が平均 17 パーセントポイント向上しました。自動入力列など、Copilot in SharePoint ですでに追加した構造と連携し、既存のアクセス許可を尊重するため、利用者はすでにアクセスできるコンテンツからだけ回答を取得できます。

より深いコンテンツ理解は、現在パブリック プレビュー中の [Work IQ の SharePoint tools](https://techcommunity.microsoft.com/blog/spblog/introducing-sharepoint-tools-in-work-iq/4569917)と組み合わせて利用できます。リスト、ライブラリ、ファイル、フォルダー、検索、承認、ルール、Quick Steps、バージョン管理など、SharePoint の 60 を超える操作を Copilot とエージェントに提供します。たとえば、エージェントは Work IQ を使用して長いサプライヤー契約から更新条件を検索し、SharePoint tools を使用して契約トラッカーを更新し、承認プロセスを開始できます。

<div class="medius-embed mceNonEditable" style="width: 100%; aspect-ratio: 16 / 9; height: auto; border: 0;" data-medius-session-guid="ed1d5493-a31f-4069-8006-2a5e18b0d361" data-medius-variant="nc">Medius 動画を読み込んでいます…</div>

## 作業のあらゆる場所で理解を提供

これらの機能は、Copilot または Work IQ を使用するあらゆる場所で利用できます。

- **Cowork:** 通常通りファイルについて質問できます。たとえば「ポンプ ハウジングの仕様には許容荷重として何と記載されていますか。」Copilot はファイルの AI 対応バージョンから回答します。

<div class="medius-embed mceNonEditable" style="width: 100%; aspect-ratio: 16 / 9; height: auto; border: 0;" data-medius-session-guid="23ba5ab2-dbe8-446e-a2bb-6c73b8e3ef6a" data-medius-variant="nc">Medius 動画を読み込んでいます…</div>

- **すでに使用している AI tools:** Work IQ MCP Server を AI プラットフォームやコーディング アシスタントに接続すると、コンテンツの理解も同じように利用できます。

<div class="medius-embed mceNonEditable" style="width: 100%; aspect-ratio: 16 / 9; height: auto; border: 0;" data-medius-session-guid="c62d9603-a58b-4052-8087-7d4a53ab1d19" data-medius-variant="nc">Medius 動画を読み込んでいます…</div>

- **独自のエージェントとアプリ:** 開発者とパートナーは、Work IQ MCP Server を通じてこれらのコンテキスト機能をすぐに利用できます。アクセス許可、ポリシー、ガバナンスはすでに適用されています。コンテンツは SharePoint に保存されたままになるため、変更があっても最新で充実した状態を維持できます。

Work IQ のより深いコンテンツ理解は、Work IQ を使用するカスタム エージェント向けにパブリック プレビューで利用できます。Microsoft 365 Copilot ライセンスを持つ利用者は、Copilot Credits による使用量ベース課金で利用できます。[Copilot Credits](https://aka.ms/CopilotCredits/LicensingGuide)の詳細を参照してください。

## 始める

[Work IQ の概要](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/)と[Work IQ MCP Server の概要](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/api-overview)から始め、テナントで[Work IQ を有効化](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/enable-work-iq)します。その後、Copilot Chat、Cowork、Autopilotなどの Microsoft プラットフォームや、Copilot Studio または Microsoft Foundryで構築したエージェントで試せます。Work IQ MCP Server経由で他の AI プラットフォームを接続する場合は、[Microsoft Learn](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/)のセットアップ ガイドを参照してください。

## 今後の予定

現在、Work IQ のより深い理解の対象はファイルです。今後は、SharePoint サイト、Teams チャット、チャネル、会議、Outlook メールにも同等の深い理解を広げます。

Work IQ のより深いコンテンツ理解により、AI は経験豊富な同僚と同じようにファイルを理解できるようになります。作業場所に関係なく、重要な情報の場所を把握し、キーワードを超えて読み取り、画像や図表がストーリーにどのように組み込まれているかを把握します。そのため、Copilot とエージェントの回答には、提案、仕様、ポリシーが実際に示す内容が反映されます。

本日から、Copilot アプリ、Copilot Studioで試すか、[Work IQ MCP Server](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/api-overview)経由で独自のエージェントを接続してください。

