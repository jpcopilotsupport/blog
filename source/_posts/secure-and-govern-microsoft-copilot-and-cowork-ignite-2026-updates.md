---
title: "Microsoft Copilot と Cowork をセキュアに管理する: Ignite 2026 の更新"
date: 2026-12-25 11:14
cover: cover.png
tags:
  - AI Security
  - Copilot Cowork
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "1.0.0"
  source_url: https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/secure-and-govern-microsoft-copilot-and-cowork-ignite-2026-updates/4580096
---
※ この記事は、[Secure and govern Microsoft Copilot and Cowork: Ignite 2026 updates](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/secure-and-govern-microsoft-copilot-and-cowork-ignite-2026-updates/4580096) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

## Microsoft Copilot Chat と Cowork の最新セキュリティおよびガバナンス機能を紹介

AI 導入についての会話は、いずれ信頼に関する会話になります。管理者は Copilot の有用性をすでに理解していますが、データの管理を失うことなく幅広く利用を開始できるかを確認したいと考えています。Microsoft Copilot は、Microsoft が示す確約と保護、および利用者が構成するツールと制御を通じて、信頼を基盤に構築されています。今年の更新では、次のことを支援します。

1. AI がアクセスおよび使用できる情報を保護する
2. AI との対話中に機密データを保護する
3. AI 対応コンテンツのエステートを管理する

Ignite 2026 では、次の機能を発表しました。

- Copilot Cowork 向け Microsoft Agent 365 tool governance
- Microsoft Purview 構築済みの機密情報タイプ (SIT) の精度向上
- Purview 自動ラベル付けのスケーラビリティの改善
- SIT に基づく Copilot グラウンディング向け Purview データ損失防止 (DLP)
- 添付ファイルとリンクに対応した Copilot プロンプト向け Purview DLP
- Copilot メモリ向け Purview Data Lifecycle Management の保持および削除
- Microsoft Copilot 準拠 Web 検索
- Microsoft SharePoint Admin Agent、Content Governance Hub、Catalog management の更新

これらの機能の詳細とデモについては、[Ignite セッション BRK 211: Secure and Govern Microsoft Copilot and Cowork](https://ignite.microsoft.com/en-US/sessions/1787856605022001Ezdz-1791588286877001CISo)をご覧ください。

### 1. AI がアクセスおよび使用できる情報を保護する

#### Copilot Cowork の Tool governance

**Microsoft Agent 365** は、Microsoft 365 管理センターでプラグインと skill のガバナンスを一元管理します。利用可能な機能、ブロック、特定のユーザーまたはグループへの割り当てを制御できます。また、組織固有の機能向けに独自のプラグインを持ち込むこともできます。Copilot と Cowork の Tool governance は、現在一般提供されています。

### 2. AI との対話中に機密データを保護する

Copilot は、利用者が持つアクセス権をすでに尊重します。ただし、機密コンテンツが分類されていない場合でも、公開される可能性があります。Copilot を導入する準備はデータを整えることから始まります。データの検出・分類、ラベル付け、ナレッジ ソースの制御、対話時の適用を行う必要があります。

#### より正確な大規模な分類とラベル付け

- **構築済みの機密情報タイプの精度向上。** 400 を超える構築済み SIT の精度を改善し、まず人気の高い 100 を超える分類子を対象にしています。すぐに利用できる正確な検出、手動調整の削減、自動でポリシーに反映されるより優れた結果を提供します。この機能は、2027 年 1 月に展開開始予定です。
- **自動ラベル付けのスケーラビリティの改善。** 管理者は、テナントあたり SharePoint と OneDrive の 1 日あたり最大 500,000 ファイルにラベルを付けられるようになりました。従来の 100,000 ファイルから拡大しています。シミュレーションの規模は、最大 2,000 万件の一致アイテムまで拡大されました。従来は 400 万件でした。また、Adaptive scope により、サイトを個別に選択する代わりに属性で対象に指定できるようになり、この機能は現在一般提供されています。既定のライブラリ ラベルを使用すると、保存データにラベルを付けられ、現在パブリック プレビューです。

#### Copilot 向け DLP: グラウンディング、プロンプト、Web 検索を保護

機密データはラベルが付いていないファイルやメールに存在することがよくあります。ラベルだけを基にするポリシーは、認識できないコンテンツに対しては動作できません。新しい Purview DLP for Copilot の機能がこのギャップを埋めます。

- **SIT に基づく Copilot グラウンディング向け DLP。** 選択した SIT に一致するコンテンツを、ラベルを使用せずに Copilot のグラウンディングから除外します。残りの許可されたコンテキストは引き続き使用され、ユーザーのアクセス権は変更されません。2027 年 1 月にパブリック プレビューを開始します。
- **添付ファイルとリンクに対応した Copilot プロンプト向け DLP。** プロンプトに追加されたファイルを SIT に照らしてスキャンします。一致した場合、Copilot はそれらのファイルを処理しません。2027 年 1 月にパブリック プレビューを開始します。
- **URL を含むポリシー ヒント。** DLP ポリシーが Copilot の処理をブロックした場合、ポリシー ヒントに URL を追加して利用者に詳細なコンテキストを提供し、組織内での説明に役立てることができます。2027 年 1 月にパブリック プレビューを開始します。

すでに一般提供されています。

- ラベル付きファイルとメールをグラウンディングからブロック
- 機密情報タイプを含むプロンプトをブロック
- 機密情報タイプを含むプロンプトが外部 Web 検索に送信されることをブロック

外部送信者からのメールを除外する機能は、**パブリック プレビュー**です。

ヒント: グラウンディングルールとプロンプトルールは、1 つの DLP ポリシーで構成できます。

#### Copilot メモリの保持と削除

検出と保護は Copilot が参照するデータをセキュリティで保護し、ライフサイクル管理は Copilot が保持するデータを対象にします。**Purview Data Lifecycle Management による Copilot メモリの保持および削除**は、現在一般提供されています。Teams メッセージなどの他の場所と同じ方法で Copilot メモリの保持ポリシーを作成し、一定期間 Copilot メモリを保持、削除、またはその両方を選択できます。

[Microsoft Purview を使用した AI を支えるデータの保護](https://techcommunity.microsoft.com/blog/microsoft-security-blog/secure-the-data-that-fuels-ai-with-microsoft-purview/4573266)で、Purview の革新的な機能と発表の詳細を確認できます。

#### Microsoft Copilot 準拠 Web 検索

Web コンテンツは Copilot の回答の品質を向上させます。Microsoft は、[Microsoft Copilot および Microsoft Copilot Chat の Web 検索におけるデータ、プライバシー、セキュリティ](https://learn.microsoft.com/copilot/plan/manage-public-web-access)を提供しています。ただし、規制対象や政府機関のお客様には、Microsoft の境界外でクエリ データをログ記録または保持しないことなど、追加のコンプライアンス要件があります。Ignite では、次の機能を提供する **Microsoft Copilot 準拠 Web 検索**を発表しました。

1. **クエリ データをゼロ ログ記録。** 準拠境界外にクエリ コンテンツ、プロンプト、識別子を保存またはログ記録しません。
2. **クエリをリージョン内で処理。** キュレートされた検索インデックスはリージョン内に保存され、動的に更新されます。クエリ データはリージョン内で処理されます。
3. **準拠 Web インデックス。** インデックスは Microsoft の準拠境界内に保存され、クエリも準拠境界内で処理されます。

準拠 Web 検索では、Microsoft の準拠境界内で Web IQ を実行し、キュレートされた検索インデックスとして利用します。インデックスは、一方向のオフライン インジェストを通じて継続的に更新されます。クエリ データが Microsoft の境界外に出ることはありません。有効化すると、Copilot の Web グラウンディングはこのキュレートされたインデックスだけから行われます。

Copilot 準拠 Web 検索は、次のクラウドで利用可能になります。

- **商用クラウド**: CY2027 第 1 四半期に一般提供
- **政府クラウド** (GCC および GCC-High): CY2027 第 2 四半期に一般提供

### 3. AI 対応コンテンツのエステートを管理する

**SharePoint Advanced Management (SAM)** は、過剰な共有を検出して修正し、サイト所有者に対応を促し、ガバナンスを自動化します。これにより、コンテンツを AI 対応の状態に保ちます。

#### SharePoint Admin Agent

SharePoint Admin Agent は現在一般提供されています。管理者は、過剰な共有を検出し、コンテンツ ライフサイクルとストレージを管理できます。たとえば「テナント内の過剰共有されたサイトを検索する」といった自然言語を使用できます。

#### Content Governance Hub

**Content Governance Hub** は、SAM レポート、agent の推奨事項、管理者の操作を SharePoint 管理センターに統合します。承認前に影響を試算したり、承認前に予想される影響を確認したり、承認者の操作を追跡したりできます。この機能は現在一般提供されています。

**サイト所有者向けの Content Governance Hub**では、サイトの非アクティブ化、確認、所有権など、管理者が割り当てたレビューを 1 つのビューにまとめ、ワンクリックで操作できます。この機能は現在パブリック プレビューです。

#### Catalog management

Catalog management は、Microsoft 365 のメタデータを使用して、部門、ロケール、ユーザー タイプなどのカテゴリにサイトを自動的にグループ化します。管理者は CSV をアップロードするか、サイト プロパティ バッグの値や Microsoft Entra の拡張属性を使用してグループをカスタマイズしたうえで、グループ単位で一括操作を実行できます。たとえば、コンテンツの検出を制限して、レビュー中のコンテンツが Copilot の推論対象外になるようにできます。カスタム SharePoint プロパティを使用する Catalog management は、本日一般提供されています。

[Microsoft 365 Copilot と AI Agent の準備状況および復元性に関する SharePoint コンテンツ ガバナンス](https://techcommunity.microsoft.com/blog/spblog/microsoft-365-copilot-and-ai-agent-readiness-and-resiliency-with-sharepoint-cont/4573034)で、SharePoint コンテンツ ガバナンスの更新の詳細を確認できます。

### まとめ

セキュリティおよびガバナンス機能の強化を進める中で、Microsoft は Copilot Chat と Cowork を管理するための堅牢なツールを提供し、信頼を築いています。Microsoft 365 Copilot ライセンスに含まれる Agent 365、Microsoft Purview、SharePoint Advanced Management の機能を使用して、誰にアクセスを許可するか、どの情報を共有できるか、データをどのように保護するか、その証明をどのように行うかを決定できるため、組織は AI 対応の職場で安全に共同作業できます。

**関連**

- Secure & Govern Copilot deployment guide: [aka.ms/Copilot/SecureGovern](https://aka.ms/Copilot/SecureGovern)
- [Microsoft Copilot の Claude モデルを EU Data Boundary に組み込む](https://www.microsoft.com/en-us/copilot/blog/2026/11/05/bringing-claude-models-in-microsoft-copilot-into-the-eu-data-boundary/)
- [Microsoft Purview](https://learn.microsoft.com/purview/)
- [SharePoint Advanced Management](https://learn.microsoft.com/sharepoint/advanced-management)
