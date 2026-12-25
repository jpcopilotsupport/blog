---
title: "Copilot を既存の業務知識とシステムで拡張する"
date: 2026-12-23 17:21
tags:
  - Microsoft Copilot
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "1.0.0"
  source_url: https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/extend-copilot-with-the-expertise-and-systems-your-business-already-runs-on/4580082
---
※ この記事は、[Extend Copilot with the expertise and systems your business already runs on](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/extend-copilot-with-the-expertise-and-systems-your-business-already-runs-on/4580082) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

Microsoft Ignite で先月、[Copilot の進化](https://www.microsoft.com/en-us/copilot/blog/2026/11/17/copilot-at-microsoft-ignite-expanding-whats-possible-with-intelligence-built-for-work/)について紹介しました。Home、Cowork、Code、Autopilot、機能チーム向けの新しいプラグインなどが用意されています。業務で最も価値がある AI は、業務のコンテキストを基盤にします。組織がフロンティア ファームになり、人と AI エージェントが協働するようになると、Copilot を組織が既に使用している知識、プロセス、システムに接続することで、組織の業務に合わせた Copilot を構築できます。

業務プロセスを最もよく理解している人が、チーム全体向けに Copilot を形づくるうえで最適な立場にあります。作成者は、よく理解しているタスクに合わせて Copilot を調整し、そのタスクに必要な情報に接続できます。作成者が作成した機能を共有することで、同僚はチームの集合知を業務に活かせます。

その利用体験を支えるコンポーネントは、workflow、app、skill、tool、agent、plugin の 6 種類です。それぞれの役割を理解すると、作成者は組織の業務を最もよく支援する組み合わせを選べます。

Workflow はプロセスのステップを接続し、app は利用者が業務を行うための整理された場所を提供します。Skill と tool は、agent が推論、判断、目標達成のための操作を行う際にオーケストレーションする構成要素です。Plugin は、配布可能な機能パッケージです。

作成者は、[Copilot Plugin Catalog](http://aka.ms/plugins)を確認し、作成する機能を決定する前に既存のプラグインを確認できます。既存のプラグインは、チームに必要な機能を作成する際の出発点になる可能性があります。

これらの要素がどのように組み合わさるかを確認するために、マーケティング概要を作成するチームを例にします。マーケティング概要とは、キャンペーンの対象者、伝える内容、およびそのメッセージの根拠となる証拠をまとめた短い文書です。作成者は、Copilot を拡張して同僚による概要の作成を支援し、根拠となる情報を見つけ、人によるレビューを依頼できます。次の例は説明用で、利用できる機能は Copilot の利用体験と開発ツールによって異なります。

## Workflow: ビジネス プロセスのステップを接続する

チームの業務は、従業員とシステム間で明確に作業を引き継ぐことに依存することがよくあります。**Workflow** は、プロセスの開始条件、実行するアクション、承認または人によるレビューが必要な場所を定義する実行パスです。

マーケティング概要では、workflow が下書きをレビュー担当者に送付し、承認を要求し、チームに結果を通知する場合があります。レビュー担当者が追加の証拠を要求した場合、workflow は概要を修正のために差し戻せます。

作成者は、開始イベント、ステップ、ステップ間を移動する条件、および人によるレビューまたは判断が必要な場所を定義します。[Workflow のガイダンス](https://learn.microsoft.com/microsoft-copilot-studio/workflows-experience/flows-overview)では、Copilot Studio におけるこれらの実行とレビューの選択方法を詳しく説明しています。

<div class="medius-embed mceNonEditable" style="width: 100%; aspect-ratio: 16 / 9; height: auto; border: 0;" data-medius-session-guid="a69cc797-c65f-4385-909d-51d56e932705" data-medius-variant="nc">Medius 動画を読み込んでいます…</div>

## App: 作業を行うための整理された場所を利用者に提供する

Agent は推論と操作を行いますが、利用者には情報やプロセスを扱うための整理された場所も必要です。**App** は、利用者が情報を確認し、操作を実行し、判断を行うための整理された場所を提供します。Agent が目標に向けて操作を行うのに対し、app は利用者が業務を進めるための構造を提供します。両者を組み合わせることで、ビジネス プロセスを完了できます。

多数のマーケティング概要を管理するチームでは、app によって下書き、証拠、レビューの状態を視覚的かつ一貫した方法で確認できるため、レビュー担当者は、準備が完了した概要、対応が必要な概要、および対応する担当者を確認できます。

その app では、レビュー担当者は下書きと根拠となる証拠を並べて確認し、修正を依頼し、判断を記録できます。利用者はレビュー、承認、作業の指示を引き続き制御できます。agent は不足点の調査などの操作を提供し、app は構造を提供し、workflow は判断に基づいて概要を次のステップへ進めます。

作成者は、Copilot Cowork、Copilot Code、Copilot Studioなど、既に業務で使用している場所で app を構築できます。また、別の場所で構築し、Copilot Managed Runtime を使用する Microsoft 上でホストするか、Power Platform の Power Apps を使用できます。いずれも IT 向けのガバナンスを提供します。

<div class="medius-embed mceNonEditable" style="width: 100%; aspect-ratio: 16 / 9; height: auto; border: 0;" data-medius-session-guid="eaff3968-befb-4068-9037-810bfaf785cc" data-medius-variant="nc">Medius 動画を読み込んでいます…</div>

## Skill: チームが再利用するためのプラクティスを保存する

チームには、一貫性のある有用な成果を作るうえで役立つプラクティスがあります。**Skill** は、再利用可能な指示、リソース、workflow としてプラクティスを保存し、AI にタスクの実行方法を教えます。指示は作業の実行方法を示し、実行可能な workflow はステップの実行タイミングと接続方法を定義します。

マーケティング概要では、チームのプロセスをよく理解している作成者が、対象者に関する質問、証拠チェックリスト、例、完成版の概要テンプレートを含む skill を作成できます。サポートされている Copilot の利用体験を通じて skill を共有すると、同僚は自分の概要を作成する際に一貫した出発点を利用できます。同僚は、対象者、証拠、メッセージに集中しながら、作成した概要について引き続き責任を負います。

作成者は、skill を使用するタイミングを説明し、タスクを実行するための指示を記述します。テンプレートと例は、有用な結果の見本を示します。サポート対象の環境では、skill にスクリプト (実行可能コード) と tool の使用ガイダンスを含めることもできます。[Skill の作成ガイダンス](https://learn.microsoft.com/microsoft-365/copilot/extensibility/plugin-type-skills)では、特定の Copilot の利用体験向けに指示とリソースを構造化する方法を説明しています。

## Tool: 作業を情報と操作に接続する

業務では、最新の情報が必要になることが多く、また別のシステムで操作を実行する手段が必要になることがあります。承認済みの**tool**は、レコードの読み取りや更新の送信など、定義された操作を Copilot または agent が実行できるようにします。各 tool は、必要な情報、返される結果、使用に必要なアクセス許可を定義します。

マーケティング概要の例では、検索 tool が製品の承認済み説明を見つけ、製品の機能に関する記述を裏付けます。別の送信 tool は、必要な承認を経て概要を既存のレビュー プロセスに送信できます。

Tool は接続と統合を使用してビジネス システムにアクセスします。

| 項目 | 役割 | 概要の例 |
|---|---|---|
| 接続 | アカウントと使用するアクセス許可を含め、システムへのアクセスを確立します。 | 承認済みの製品情報へのアクセス。 |
| コネクタ | 製品のデータまたはサービスとの統合を提供します。 | キャンペーン情報を利用可能にする統合。 |
| MCP サーバー | Model Context Protocol で tool とリソースを公開し、AI の利用体験から接続できる共通の方法を提供します。 | 承認済みの製品説明を取得する tool を提供するサーバー。 |

Tool は、そのアクセスを通じて利用できる操作です。作成者は、提供する操作と承認が必要な場所を選択するため、情報の読み取りとレコードの変更では要件が異なる場合があります。Microsoft Learn の[agent に tool を追加するガイダンス](https://learn.microsoft.com/microsoft-copilot-studio/add-tools-custom-agent)では、Copilot Studio におけるこれらの選択方法を詳しく説明しています。[MCP 統合ガイダンス](https://learn.microsoft.com/microsoft-365/copilot/extensibility/plugin-type-mcp-servers)では、リモート tool、接続、認証について説明しています。

## Agent: 目標に向けて推論し操作する

Copilot では、利用者は会話を通じて質問し、結果に向けて作業できます。**Agent** は、目標に向けて推論し、判断し、操作を実行し、到達に必要な skill と tool をオーケストレーションします。構成された指示とアクセス許可の範囲内で動作します。

マーケティング概要では、作成者が Copilot の agent に、証拠に基づく下書きを作成するという目標を与えることができます。agent は承認済み tool を使用して情報を収集し、主張を調査し、不足している証拠をレビューのためにフラグ付けします。下書きと調査結果は、チームのレビュー プロセスで利用できます。

作成者は、目標、指示、利用可能な機能、および人による判断が必要なポイントを定義します。明確な境界により、agent は組織の業務を支援しながら、人の制御を維持できます。Copilot 用の agent を構築する方法については、[agent ガイダンス](https://learn.microsoft.com/microsoft-365/copilot/extensibility/agents-overview)を参照してください。

評価では、作成者は agent の結果と意図した動作を比較できます。作成者はバージョンを追跡し、変更をテストし、フィードバックを使用して agent を継続的に改善できます。[評価ガイダンス](https://learn.microsoft.com/agents/agent-evaluation/)では、このプラクティスを構築する方法を説明しています。

## Plugin: 関連する機能の共有と業務遂行を簡素化する

有用なアプローチを組織全体で活用するには、関連する機能をまとめて共有および管理する方法が必要です。**Plugin** は、サポート対象の環境において、skill、tool、agent など、AI が使用できる機能をバンドルするインストール可能なパッケージです。

マーケティング概要では、作成者は下書き作成用の skill と承認済み情報を取得するサポート対象の tool を含む plugin を構築できます。作成者は plugin を保守し、サポートされているルートを通じてチームと共有できます。チームは、マーケティング概要を作成する際にこれらの skill と tool をまとめて使用できます。サポート対象の Copilot の利用体験で再利用できるため、plugin の適用範囲が広がります。

サポート対象の環境では、skill、tool、agent を plugin に含めずに、Copilot のスタンドアロン機能として使用できます。チームが関連する機能をまとめて配布したい場合に、plugin としてパッケージ化すると便利です。

Plugin には、個別に実行および管理されるシステムに接続するために必要な情報を含めることがあります。サポート対象の skill、tool、agent は、作成者が使用する開発ツールと、plugin を使用する Copilot の利用体験によって異なります。作成オプションについては、[plugin 作成ガイダンス](https://learn.microsoft.com/microsoft-365/copilot/extensibility/plugins-overview#what-can-a-plugin-include)と[開発ツールの比較](https://learn.microsoft.com/microsoft-365/copilot/extensibility/choose-plugin-development-tools#compare-the-development-tools)を参照してください。

共有 plugin の検出と管理については、[plugin レジストリの概要](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/introducing-the-plugin-registry---one-place-to-discover-and-govern-plugins-for-m/4559682)を参照してください。plugin の構築、テスト、共有、保守に関するガイダンスについては、[開発ライフサイクルガイダンス](https://learn.microsoft.com/microsoft-365/copilot/extensibility/)を参照してください。

## 機能を組み合わせる際には役割を明確にする

次に、各概念が業務でどのような役割を担うかをまとめます。

| 用語 | 定義または役割 |
|---|---|
| **Workflow** | プロセスの開始方法、実行するアクション、承認または人によるレビューが必要な場所を定義する実行パス。 |
| **App** | 業務とプロセスを効率的に案内する整理された利用体験。利用者が情報を扱い、判断を行うための構造を提供します。 |
| **Skill** | AI にタスクを一貫して実行する方法を教える再利用可能な指示、リソース、workflow。テンプレート、例、スクリプト、tool の使用ガイダンスを含めることがあります。 |
| **Tool** | AI が情報を取得したり操作を実行したりするための呼び出し可能な操作。入力、出力、アクセス許可を定義します。 |
| **Agent** | 目標に向けて推論、判断、操作を行う特化したループ。skill と tool をオーケストレーションして業務を遂行します。 |
| **Plugin** | skill、tool、agent など、AI が使用できる機能をバンドルするインストール可能なパッケージ。 |

Skill は app の作成を支援できますが、指示と作成された利用体験は異なる目的を持ちます。

## 既に機能しているものを拡張する

チームが既に信頼している知識とシステムを基盤に構築することに機会があります。小規模で有用な機能だけで十分な場合もあります。業務に必要な場合は、複数の機能を接続したより広範なソリューションを構築できます。業務を最もよく理解している人からのフィードバックにより、改善や共有の範囲を決定できます。

組織で確立された方法、ビジネス コンテキスト、接続された運用を、利用者が Copilot を使って行う業務に取り入れてください。

今すぐ[Microsoft Copilot](https://learn.microsoft.com/microsoft-365/copilot/extensibility/overview)または[Microsoft Copilot Studio](https://www.microsoft.com/en-us/copilot/products/copilot-studio)で構築を始め、ビジネス ニーズに合わせて AI を調整してください。

最初に着手する場所は、チームが毎週繰り返す 1 つのプロセスです。そのプロセスを skill として保存し、業務を行う人と共有してから、そこから構築を始めてください。

- **既存の機能を確認:** [Copilot Plugin Catalog](https://aka.ms/plugins)を参照します。
- **最初の skill を作成:** [skill ガイダンス](https://learn.microsoft.com/plugins/plugin-type-skills)を確認し、[Copilot Cowork をカスタマイズ](https://learn.microsoft.com/copilot/cowork/cowork-customize)します。
- **plugin を構築して共有:** [plugin に含められる内容](https://learn.microsoft.com/plugins/overview)と[開発ツールの選択](https://learn.microsoft.com/plugins/choose-plugin-development-tools)を参照します。
- **組織向けに plugin を管理:** [plugin、skill、MCP サーバーの管理](https://learn.microsoft.com/microsoft-365/admin/manage/manage-plugins-skills-mcp-servers)を参照します。
