---
title: "SharePoint のコンテンツ ガバナンスで Microsoft 365 Copilot と AI エージェントの導入準備と復元力を強化"
date: 2026-11-25 11:04
tags:
  - General
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "2.0.0"
  source_url: https://techcommunity.microsoft.com/blog/spblog/microsoft-365-copilot-and-ai-agent-readiness-and-resiliency-with-sharepoint-cont/4573034
---
※ この記事は、[Microsoft 365 Copilot and AI Agent readiness and resiliency with SharePoint Content Governance](https://techcommunity.microsoft.com/blog/spblog/microsoft-365-copilot-and-ai-agent-readiness-and-resiliency-with-sharepoint-cont/4573034) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

**AI の時代、ガバナンスはイノベーションの障壁ではありません。イノベーションを大規模に実現するための基盤です。**

Copilot と AI エージェントで成果を上げるには、スピードと規模だけでは不十分です。**AI を受け入れる準備と、問題が起きたときに回復できる復元力**が必要です。イノベーションを加速し、信頼を強め、AI への投資効果を最大化する。それが、AI ファーストのガバナンスの力です。

Microsoft Ignite 2026 では、AI エージェント、Autopilot、Microsoft Agent 365、Work IQ を使った組織の [Frontier Transformation](https://blogs.microsoft.com/blog/2026/03/09/introducing-the-first-frontier-suite-built-on-intelligence-trust/) を加速する、新しいコンテンツ ガバナンス機能を発表します。

## 大規模な AI 活用の復元力を支えるガバナンスの新機能

組織で AI エージェントを使い始める場合も、大規模に展開する場合も、適切なコンテンツ ガバナンスがますます重要になります。**SharePoint は、Microsoft 365 Copilot と AI エージェントで最も多く引用されるコンテンツの情報源です。** 導入準備と復元力という 2 つのテーマに加え、基盤となるセキュリティと企業のライフサイクル管理の観点から、SharePoint のコンテンツ ガバナンスの新機能を見ていきます。

**大規模な AI 活用への準備**では、過剰な共有、コンテンツのライフサイクル、コンテンツの乱立に対応します。これらは、取締役会が AI による変革の最大の障壁と見ているリスクです。新しいエージェント スキルが、これらに対応するセキュリティとストレージ管理の新機能を支えます。

**復元力のある AI** の中心は事業継続です。エージェントが働き手の重要な一員になる時代には、特に重要です。組織は、エージェントが意図しない動作をしてコンテンツを誤って削除するなど、予期しない状況に備える必要があります。

こうした背景を踏まえ、次の分野の新機能を紹介します。

- [Copilot と AI エージェントの大規模な活用への準備](#readiness)
- [SharePoint Admin Agent の機能強化](#enhancements)
- [Microsoft 365 リソースへのエージェントのアクセスを管理](#govern)
- [SharePoint の過剰な共有を制御する機能の強化](#oversharing)
- [復元力のある AI: エージェントが想定外の動作をしても事業を継続](#resilient)
- [エージェントの想定外の操作を巻き戻す](#rewind)
- [Microsoft 365 Backup の Teams 対応](#backup)
- [Entra のバックアップ](#entra)
- [SharePoint、OneDrive、Teams のセキュリティとコンプライアンス機能](#security)
- [Microsoft 365 のストレージ管理と企業のライフサイクル管理](#storage)

<a id="readiness"></a>

## Copilot と AI エージェントの大規模な活用への準備

導入準備では、コンテンツに適切な権限が設定され、管理しやすいグループに整理され、ライフサイクルのガードレールがあることを確認します。同時に、AI エージェントがコンテンツを使う*前に*、Microsoft 365 環境全体に対するエージェントのアクセスを把握します。

SharePoint Advanced Management (SAM) が支える Copilot ネイティブのガバナンス機能と、Microsoft 365 リソースの観点でエージェントを管理する機能に、多くの新機能を追加します。詳しく見ていきましょう。

<a id="enhancements"></a>

#### 1. SharePoint Admin Agent - 一般提供

[Microsoft 365 Conference 2026](https://www.m365conf.com/) では、Microsoft 365 全体で急速に拡大するデジタル環境を管理する、Microsoft 純正の AI アシスタント [SharePoint Admin Agent](https://aka.ms/M365-governance-agent) を紹介しました。

Microsoft 365 のコンテンツ基盤として、SharePoint は Teams、OneDrive、Loop、Copilot などを支えています。利用者、アプリ、そして AI エージェントにまたがる権限、ライフサイクル、復元力、関連性を扱う、コンテンツ ガバナンスの中心に位置しています。

SharePoint Admin Agent は、権限と過剰な共有の管理、ストレージ、ライフサイクル、Multi-Geo、カタログの強力なスキルを、シンプルな 1 つの会話型の体験にまとめます。今回、管理エージェントのさまざまな機能強化を発表します。

![](image-01.gif)

*SharePoint Admin Agent のスキル。*

#### SharePoint Admin Agent のスターター プロンプト

Catalog、Permissions、Lifecycle、Storage、Organizational Settings、Multi-Geo といったスキル別に分類された、さまざまなスターター プロンプトを試せます。

#### 権限と過剰な共有の管理スキル - 一般提供

管理者は、自然な言葉を使って、過剰な共有を検出し、誰が何にアクセスできるかを確認し、機密コンテンツを保護できます。<em>「テナント内で過剰に共有されているサイトを見つけて」</em>と依頼すると、サイトが数百でも数百万でも、エージェントが優先順位を付けた一覧を作成し、確認と対応につなげられます。

![](image-02.png)

*SharePoint 管理者が、SharePoint Management Agent の権限と過剰な共有のスキルの動作を確認しています。*

#### ライフサイクル スキル - 一般提供

コンテンツを最新に保つことは、Copilot が適切なコンテンツを提供し、ストレージを最適に利用するために重要です。このスキルは、非アクティブ、古い、所有者のいないサイトを特定し、レビューやアーカイブなどの操作を可能にします。管理者は、作成から利用終了までコンテンツを管理できます。たとえば、<em>「非アクティブなサイトと所有者のいないサイトを一覧にして」</em>と依頼できます。

![](image-03.png)

*SharePoint 管理者が、SharePoint Management Agent のライフサイクル スキルの動作を確認しています。*

#### ストレージ スキル - 一般提供

テナントのストレージの傾向と、アクティブなストレージ・アーカイブ ストレージの増加を明確に把握できます。管理者がコンテンツの乱立を特定し、容量を最適化し、安心して不要なコストを減らすために役立ちます。

今回の v2 リリースでは、次のようなプロンプトを使えます。今後も機能強化が予定されています。

*「アクティブな SharePoint ストレージとアーカイブ ストレージの増加を比較して」*

*「ファイルのアーカイブ ポリシーの設定を手伝って」*

*「テナント全体でバージョンの保存に使っているストレージはどのくらい?」*

![](image-04.gif)

*SharePoint 管理者が、SharePoint Management Agent のストレージ スキルの動作を確認しています。*

#### Multi-Geo スキル - 一般提供

[Microsoft 365 Multi-Geo](https://aka.ms/M365MultiGeo) は、利用者がいる特定の地域でその利用者のデータをホストすることで、組織のデータ所在地の要件を満たせるようにします。SharePoint Admin Agent の新しい **Multi-Geo スキル**は、利用者の優先データ所在地 (Preferred Data Location: PDL) への OneDrive の移動を支援し、次の機能を提供します。

- **移動するコンテンツの特定**
- **移動の開始:** OneDrive を利用者の優先データ所在地に移動します。
- **移動の監視:** OneDrive、SharePoint サイト、Microsoft 365 グループで進行中の移動の状態と進捗を追跡します。

![](image-05.gif)

*SharePoint 管理者が Multi-Geo スキルの動作を確認しています。*

#### カタログ スキル - 一般提供

カタログ スキルは、SharePoint Admin Agent を Catalog Management に接続し、業務の構造に沿ってテナントを理解できるようにします。Department や Locale などの組み込みカテゴリと、追加したカスタム カテゴリを使って、次の操作を行えます。

- **テナント内のコンテンツの整理状況を表示:** カタログ内のサイト数、サイト一覧、コンテンツのグループを確認します。
- **スキルを使ってコンテンツを整理:** 特定の部門の Highly Confidential なサイトをまとめるといった推奨を使い、SharePoint サイトと OneDrive アカウントの、業務に最も適したグループを作成します。
- **次のステップを推奨:** テナント全体ではなく、適切なサイトのグループに範囲を絞り、非アクティブなコンテンツの整理、アーカイブ、バージョン履歴の上限設定、権限のレビューなどを推奨します。

![](image-06.png)

*SharePoint 管理者がカタログ管理スキルの動作を確認しています。*

#### 管理者向け Governance Hub - 2026 年 12 月に一般提供

組織の AI による変革が加速すると、コンテンツ ガバナンスの作業はすぐに手が回らなくなりがちです。管理者に必要なのは、さらに多くのレポートではありません。何に注意が必要で、次に何をすべきかを把握し、簡単に対応できる方法です。

今回、**SharePoint Admin Agent を基盤とした、管理者向け Governance Hub** を紹介します。SharePoint 管理センターの Home タブで利用でき、評価、検出結果、推奨事項、実行可能なタスクを 1 つの体験にまとめます。管理者がインサイトから実際の対応へ進み、大規模にコンテンツを管理するために役立ちます。

![](image-07.gif)

*SharePoint Admin Agent を使って、1 つの体験からコンテンツを管理できます。*

<a id="govern"></a>

#### 2. Microsoft 365 リソースの観点からエージェントを管理: SharePoint、OneDrive、Teams

SharePoint と Teams の管理者からは、「極秘・機密のリソースにアクセスしているのはどのエージェントで、誰がインスタンス化したものか。許可するエージェントをサイトやチーム単位で制御できるか」という声がよく寄せられます。これに対応する機能を提供します。

Microsoft Agent 365 は、企業内のすべてのエージェントを広く見渡すビューを提供します。これを補完するため、Agent Lineage の一環として、SharePoint サイト、Teams、OneDrive など、Microsoft 365 リソースの観点からエージェントを詳しく確認するビューを導入します。

SharePoint 管理センターの新しい **Agent governance** 項目では、Microsoft 365 リソースに対するエージェントのガバナンス操作を 1 か所にまとめます。管理者は、レポートと設定を行き来せずに、状況の把握から対応へ進めます。

![](image-08.gif)

*エージェントとコンテンツのやり取りを管理します。*

**まずは Overview から。** Overview ページでは、Microsoft 365 コンテンツにアクセスしているエージェントの数、最も活発なエージェントとリソース、Microsoft 365 Copilot が最も多く使うコンテンツ、秘密度ラベルや部門別のアクセスの内訳を確認できます。制限付きアクセス制御 (RAC)、制限付きコンテンツ検出 (RCD)、サイト アクセス レビューなどの推奨操作を、ワンクリックで実行できます。

**Agent Access Heatmap で詳しく確認。** 数百万の SharePoint サイト、OneDrive サイト、Teams などの Microsoft 365 リソースと、エージェントのアクセスを全体的に把握できます。

#### SharePoint と OneDrive の Agent Access Heatmap - 2026 年 12 月に一般提供

Agent Access Heatmap は、コンテンツのコンテキストによって Microsoft Agent 365 の機能を拡張します。秘密度、部門、エージェントのプラットフォームなどの観点を加え、エージェントのアクセスに関する豊かな視覚的インサイトを、1 つのビューで提供します。管理者は、サイトへのエージェントのアクセスを一時停止したり、より細かくアクセス範囲を設定したりするなど、エージェントの操作を監視・管理するための効果的なツールを利用できます。最も利用の多い領域を見つけ、必要に応じて適切なコンテンツのガードレールを適用できます。

#### エージェント ユーザーの共同作業相手を制御 - 2026 年 12 月にパブリック プレビュー

組織内にエージェント ユーザーが増えると、人間の利用者と同様に、業務の中でコンテンツへの権限を蓄積し、そのコンテンツを組織内のほかの利用者に共有することがあります。エージェント ユーザーが安全に共同作業を進めるには、共同作業できる相手を簡単に制御する方法が必要です。そのための制御を導入します。

Microsoft Agent 365 ポータルで新しいエージェント テンプレートを登録するときに、**Restrict collaboration by agentic users** 設定を有効にできます。このテンプレートに関連付けられたエージェント ユーザーが、サイトとコンテンツを共有できる相手は、そのマネージャーだけになります。

![](image-09.png)

*エージェント ユーザーが共同作業できる相手を制御します。*

AI 管理者は Microsoft Agent 365 でエージェント テンプレートを登録するときに共同作業の境界を設定できます。一方、SharePoint 管理者は、SharePoint 管理センターの Agent Governance にある新しい Settings ページから、ほかのエージェント向けコンテンツ ガードレールとまとめて管理できます。Agent Access Heatmap で確認した状況に対し、**Settings** で対応できるようになります。

![](image-10.png)

*エージェントのガバナンス設定。*

#### サイト単位でアプリとエージェントのアクセスを制限 - 一般提供

Microsoft Entra に登録されたすべてのエージェントには、サード パーティ アプリケーションと同様に、ブループリント ID があります。組織内のすべてのサイトやチームに広くアクセスできる権限を持つエージェント ブループリントやアプリケーションは、データ漏えいのリスクを高める可能性があります。今回導入する、制限付きアプリ アクセス制御の[新しい設定](https://learn.microsoft.com/sharepoint/restrict-application-agent-access#:~:text=Application%20Restrictions%20helps%20prevent%20oversharing%20to%20applications%20by,they%20hold%20Microsoft%20Entra%20consent%20and%20SharePoint%20permissions.)では、業務上重要な特定のサイトや、重要な利用者の OneDrive データにアクセスできるサード パーティ アプリケーションやエージェント ブループリントを制限します。SharePoint 管理者は、よりきめ細かな権限設定を行えます。

SharePoint Online Management PowerShell で、次のコマンドレットを実行します。

```powershell
Set-SPOSiteRestrictedAppAccessControlList -Identity <SiteURL> -ListType DenyList -AddRestrictedAppIds <ApporAgentBlueprintIDs>
```

<a id="oversharing"></a>

#### 3. SharePoint Advanced Management (SAM) の過剰な共有を制御する機能の強化

#### Autopilot とグループの権限・過剰な共有レポート - 一般提供

サイト権限レポートの対象が、Microsoft 365 グループ、セキュリティ グループ、Autopilot に広がります。管理者は、利用者、グループ、Autopilot がアクセスできるすべてのサイトと、そのアクセスの範囲をすぐに把握できます。過剰な共有のガバナンスにおける重要な見落としを解消します。また、制限付きアクセス制御 (RAC) と制限付きコンテンツ検出 (RCD) のポリシーによる、明確な修正方法も提供されます。

詳しくは、[データ アクセス ガバナンス レポート](https://learn.microsoft.com/sharepoint/data-access-governance-reports)をご覧ください。

![](image-11.png)

*SharePoint 管理者が、利用者がインスタンス化した特定の Autopilot の権限レポートを確認しています。*

![](image-12.gif)

*SharePoint 管理者が、特定の大規模なセキュリティ グループの権限レポートを確認しています。*

#### カスタム SharePoint プロパティを使ったカタログ管理 - 一般提供

Microsoft 365 Conference 2026 では、[Catalog Management](https://aka.ms/CatalogManagement) V1 を紹介しました。部門、地域、プロジェクト、機能など、実際の業務に沿ってサイトをグループ化し、乱立する SharePoint 環境を整理します。サイトを理解・管理し、Copilot とエージェントへの準備を進めるための、中央のカタログになります。

今回は、さらに機能を拡張します。既に持っている情報を使って、テナントに合わせて Catalog Management を調整できるようになります。カタログをカスタマイズする新しい方法は 3 つです。

1. **カスタム SharePoint サイト プロパティ:** 既に管理しているサイトのメタデータを使います。
2. **Microsoft Entra ID の拡張属性:** ディレクトリに設定済みの属性を使ってサイトをグループ化します。
3. **CSV のサイト一覧:** 独自のサイト一覧をアップロードして、カスタム グループを作成します。

構造を一から作り直す必要はありません。カタログは、組織の既存の構造を反映し、メタデータの変更に合わせて更新されます。

![](image-13.gif)

*SharePoint 管理者が、カスタム SharePoint サイト プロパティを使ってカタログ グループを構成しています。*

#### サイト所有者向け Governance Hub - パブリック プレビュー

サイト所有者は、サイトの必要性、所有者、メンバー、権限、共有設定など、サイト情報の正確性を維持する重要な役割を担います。新しい **Governance Reviews Dashboard** は、所有するサイト全体で、**保留中のすべてのサイト ガバナンス レビュー** (非アクティブ状態、所有権、証明、アクセス レビュー) を確認し、対応できる一元的なビューです。

ダッシュボードには、*必要な操作、期限、サイトへの制御の適用状況*が表示され、所有者は 1 か所から直接対応できます。**統合されたポリシー通知**と組み合わせることで、複数のメールを、対応につながる 1 つのガバナンス画面に置き換えます。

![](image-14.gif)

*管理者がサイト ガバナンス レビューを実行しています。*

<a id="resilient"></a>

## 復元力のある AI: エージェントが想定外の動作をしても事業を継続

復元力の中心は事業継続です。ランサムウェアのインシデントや、エージェントの想定外の動作による誤削除といった予期しない状況は、実際に起こります。そのときにすばやく回復できるようにすることが重要です。

<a id="rewind"></a>

#### 1. Agent Rewind - プライベート プレビュー

セキュリティの基本は、「侵害を前提とする」ことです。同様に、AI エージェントの時代の第一原則は、「エージェントが意図しない動作をすることを前提とする」ことです。エージェントが想定外の動作をして、Microsoft 365 テナント内の大量のリソースを削除したり、読み取り専用にしたりした場合、どうすればよいでしょうか。そこで役立つのが Agent Rewind です。

今回、意図しない操作を巻き戻せる、AI エージェント時代に必要な重要な復元機能、Agent Rewind のプライベート プレビューを発表します。Microsoft 365 リソースを「巻き戻す」先の時点を選択すると、Agent Rewind がその正常な状態に戻します。適切な時点を提案することもできます。

このプレビューに合わせて、インラインの異常検出と、優先順位を付けた復旧も提供します。ランサムウェアや大量削除などの特定のイベントに対応し、直近で利用されていたコンテンツを優先して復旧することで、業務へすばやく戻れるようにします。

[プレビューへの登録はこちら](https://aka.ms/AgentandContentGovernancePreviews)から行えます。

![](image-15.gif)

*エージェントの操作を巻き戻します。*

<a id="backup"></a>

#### 2. Microsoft 365 Backup

AI の時代には、個人が仕事を進めるスピードが大幅に速くなっています。同時に、攻撃者がサイバー攻撃で弱点を悪用するスピードや、エージェントの意図しない操作が発生するスピードも速くなります。適切な復元機能を備えることは、これまで以上に重要です。Microsoft 365 Backup は、安全性、拡張性、性能を備えた独自の方法で、この課題に対応するために開発されました。

[Microsoft 365 Backup](https://aka.ms/m365backup) は、超高速で大規模なバックアップ (ほぼ初日からの保護) と復旧機能を提供します。Microsoft 365 を利用するお客様のサイバー レジリエンスを支える重要な要素です。Microsoft 365 管理センターからネイティブの Microsoft 365 Backup アプリケーションを導入するか、認定バックアップ パートナーが提供する Microsoft 365 Backup Storage ベースのアプリを利用できます。

プラットフォームの性能とセキュリティの利点を得るため、Microsoft 365 Backup Storage (MBS) を基盤としたパートナー アプリのバージョンを選んでください。たとえば、[**Veeam Data Cloud Premium**](https://aka.ms/Microsoft365Backup/Veeam) や [**AvePoint Express Recovery for Microsoft 365**](https://aka.ms/Microsoft365Backup/AvePoint) です。これらのベンダーは、機能やサービスの対応範囲のために速度を犠牲にしなくて済むよう、より充実した拡張機能を提供します。MBS を組み合わせたハイブリッド ソリューションで、必要な機能と、それ以上の機能を利用できます。

お客様やパートナーからは、ネイティブ プラットフォームの機能を拡張してほしいという声が寄せられています。

#### Teams Backup - プライベート プレビュー

Microsoft 365 Backup を拡張し、**Teams Channel Backup** をプライベート プレビューで提供します。業務を支える共同作業を保護するための機能です。管理者は、チーム内のチャネルと関連データを保護し、関連する SharePoint コンテンツを含めてチャネルを復旧できます。また、30 日間の復元期間内に、削除・編集されたチャネルのテキスト メッセージを復元できます。

保護されたチームに作成した新しいチャネルは自動的に保護されます。管理作業を減らし、誤削除や意図しない変更から安心して復旧できるようにします。なお、完全削除の保護・復旧には、まだ対応していません。

プレビューに興味がある場合は、[こちらから登録](https://forms.cloud.microsoft/Pages/DesignPageV2.aspx?subpage=design&FormId=v4j5cvGGr0GRqy180BHbR_mCQfArPllNo4NRhexFZxRUMlZYVFJaR01aQlhMUVJXTExVMkxWV0RFSi4u)できます。

![](image-16.gif)

*Teams をバックアップします。*

<a id="entra"></a>

#### Entra Backup and Recovery Premium - パブリック プレビュー

事業の復元力は、ID の復元力から始まります。今回、**Microsoft 365 Backup と統合された Microsoft Entra Backup and Recovery Premium** のパブリック プレビューを発表します。毎日のスナップショットによって、利用者、グループ、アプリケーション、条件付きアクセス ポリシー、エージェント ID、エージェント ブループリントに対して 30 日間の復元期間を提供し、エージェントの復元力を高めます。

これとは別に、完全削除の保護も有効にできるようになりました。詳しくは、[完全削除の保護の構成](https://learn.microsoft.com/entra/backup/configure-hard-deletion-protection)をご覧ください。

![](image-17.gif)

*Entra のリソースをバックアップ・復旧します。*

#### バックアップ復元ポイントの 90 日から 10 年の保持 - 一般提供

お客様によって、必要な復元期間は異なります。OneDrive アカウント、SharePoint サイト、Exchange Online メールボックスで、90 日から 2 年の保護・復元期間が一般提供されました。さらに、**SharePoint サイトと OneDrive アカウントでは、最大 10 年の復元期間**を利用できます。スナップショットを作成してから長い時間がたっても、業務上重要なコンテンツを復旧できます。

管理者は、バックアップ ポリシーごとの復元期間を、**3 か月、6 か月、または 1 年単位で 1 年から 10 年**に設定できます。長い復元期間はオプトイン方式で、復元履歴は時間の経過とともに蓄積されます。詳しくは、[バックアップ復元期間の構成](https://learn.microsoft.com/microsoft-365/backup/backup-view-edit-policies#configure-the-backup-recovery-window)をご覧ください。

![](image-18.gif)

*バックアップ期間を 3 か月から 10 年に設定します。*

<a id="security"></a>

## SharePoint、OneDrive、Teams のセキュリティとコンプライアンス機能

#### 1. SharePoint と OneDrive の App Intelligence - 2026 年 12 月に一般提供

※ 訳者注: 翻訳時点の原文では、この見出しに「2026 年 12 月に一般提供」、本文に「本日、世界中で一般提供」と記載されています。提供時期の表記が一致していないため、詳細と最新の情報は[原文](https://techcommunity.microsoft.com/blog/spblog/microsoft-365-copilot-and-ai-agent-readiness-and-resiliency-with-sharepoint-cont/4573034)をご確認ください。

AI ネイティブのアプリが増えると、「どのアプリがコンテンツにアクセスでき、そのアクセスは適切なのか」というシンプルな問いに、管理者は明確な答えを必要とします。これに対応する機能を提供します。

App Intelligence は、SharePoint 管理センターで世界中に一般提供されています。アプリケーションの権限と、利用可能なアクティビティ データを 1 か所にまとめ、注意が必要なアプリ、その理由、次に行うべきことを管理者が把握できるようにします。SharePoint Admin Agent と連携し、次の操作を行えます。

- **優先して確認するアプリのレビュー:** 権限の範囲、機密サイトへのアクセス範囲、観測されたアクティビティに基づき、すぐに注意が必要なアプリを確認します。
- **高い特権を持つアクセスの評価:** 広い権限やテナント全体の権限を持つアプリに焦点を当てます。アプリに許可されている操作と、実際に観測された操作を明確に区別できます。
- **アクセスの制限:** アプリのリスクへの対応が必要な場合、ガイドに従って制限付きアクセス制御を適用します。
- **評価レポートの表示:** セキュリティとコンプライアンスのチームがフォローアップするために必要な証拠をダウンロードします。

始めるには、SharePoint 管理センターで App Intelligence を開き、Copilot ペインで Review priority apps を選択してください。詳しくは、[App Intelligence によるアプリケーション アクセスのレビュー](https://learn.microsoft.com/sharepoint/app-intelligence)をご覧ください。

![](image-19.gif)

*App Intelligence のインサイト。*

#### 2. SharePoint Content Events - プライベート プレビュー

多くのセキュリティ インシデントは、被害が広がり、封じ込めが難しくなってから、チケットやレポートを通じて発見されます。**SharePoint Content Events** は、この状況を変えます。テナント全体のコンテンツのアクティビティを継続的に監視し、大量削除、大量ダウンロード、過剰な共有などの異常なアクティビティを管理者に通知します。管理者は、悪意ある攻撃と単純なミスをすばやく見分け、深刻化する前に対応できます。

今回、Content Events は SharePoint Advanced Management (SAM) の一部としてプレビューに入りました。[プライベート プレビュー](https://aka.ms/AgentandContentGovernancePreviews)に登録できます。

#### 3. Microsoft Baseline security mode (BSM) 2026 - 一般提供

セキュリティは、一度導入して終わりではなく、継続的な取り組みです。Ignite 2025 では、[Microsoft Baseline security mode 2025 を紹介](https://aka.ms/MicrosoftBaselineSecurityMode)しました。一度限りのセキュリティ強化から、環境の変化に合わせて既定で安全な保護を維持する形への移行を支援するものです。

今回、**Microsoft Baseline security mode (BSM) 2026 の一般提供**を発表します。Microsoft 環境全体で、既定で安全な保護を運用に組み込むための、BSM の次の大きな節目です。対象となる Microsoft サービスの構成を増やし、アプリケーションの柱も追加します。詳しくは、[Microsoft Baseline security mode のブログ](/blog/ignite26-spotlight-announcing-microsoft-baseline-security-mode-2026-general-ava/)をご覧ください。

#### 4. Microsoft 365 Information Barriers (IB) の機能強化

[Microsoft 365 Information Barriers (IB)](https://aka.ms/M365InfoBarriers) は、組織内の特定の人やグループが、Microsoft 365 サービスを通じて互いに通信・共同作業することを防ぐ、コンプライアンスの制御です。主に、利益相反の回避と FINRA の規制要件への対応に使われます。

Microsoft 365 Information Barriers に、次の機能強化を追加します。

- **Teams Explicit Mode - パブリック プレビュー**  
  Teams の IB の改善に関するフィードバックを受け、Teams Explicit Mode への対応をパブリック プレビューで提供します。この制御では、管理者が既存の Implicit モードのチームを Explicit モードに変更できます。関連するチームの SharePoint サイトと Microsoft 365 グループのアクセス・共有にも、Explicit モードの設定が適用されます。
- **Agent Builder のユーザー選択が Information Barriers を尊重 - 一般提供**  
  Agent Builder のユーザー選択が、Information Barriers (IB) を尊重するようになりました。この制御によって、利用者が宣言型エージェントを共有できる相手は、テナント内の互換性のある利用者だけになります。

詳しくは、[Information Barriers の解説 | Microsoft Learn](https://learn.microsoft.com/purview/information-barriers?view=o365-worldwide) をご覧ください。

<a id="storage"></a>

## Microsoft 365 のストレージ管理と企業のライフサイクル管理

#### 1. Microsoft 365 Archive

#### SharePoint のファイル単位の自動アーカイブ - 一般提供

SharePoint Admin Agent に、次のように依頼できるようになりました。

*「12 か月間アクセスされていないすべてのファイルをアーカイブする、非アクティブなファイルのアーカイブ ポリシーを作るのを手伝って。」*

これだけで、SharePoint の非アクティブなコンテンツをアーカイブできます。

ファイル単位のアーカイブでは、サイト全体をアーカイブせずに、非アクティブなファイルを検出して移動できます。ストレージ費用を定価から 75% 削減できます。アーカイブしたコンテンツは、利用者や管理者が引き続き検索できます。ファイルの読み取り権限を持つ利用者なら、その場で簡単に再アクティブ化でき、Purview の機能とも引き続きシームレスに連携します。さらに、ストレージの総使用量が事前に割り当てられた容量を超える場合にのみ、使用量に応じた料金が発生します。サイトのアーカイブと同様、再アクティブ化の料金はかかりません。

既存の手動操作や API ベースの制御も、引き続き利用できます。管理者、サイト、ファイル単位の UI に加え、Graph API や PowerShell からも制御できます。

![](image-20.gif)

*ファイル単位の自動アーカイブ。*

![](image-21.gif)

*ファイル単位のアーカイブを管理します。*

#### SAM (SharePoint Advanced Management) の非アクティブなファイルのポリシー - パブリック プレビュー

非アクティブなファイルを特定し、対応するためのポリシーを、SAM のライフサイクル管理製品に追加します。非アクティブ期間、ファイルの種類、対象サイトの範囲を設定すると、残りの処理は SAM のライフサイクル エンジンが行います。

新しい PowerShell コマンドレット [**`New-SPOFileArchivePolicy`**](https://learn.microsoft.com/powershell/module/microsoft.online.sharepoint.powershell/new-spofilearchivepolicy?view=sharepoint-ps) を使って、非アクティブな SharePoint ファイルを自動的にアーカイブするポリシーを作成できます。SharePoint Admin Agent にポリシーの作成を依頼することもできます。

#### 2. Microsoft 365 のストレージ管理の機能強化

#### SharePoint Admin Agent のストレージ スキル - 一般提供

前述のとおり、ストレージ管理をシームレスにしたいというフィードバックを受け、今回の Ignite では、エージェントを使ってストレージの増加を管理する方法を紹介します。SharePoint Admin Agent の一部であるストレージ エージェント スキルの一般提供を発表します。基本的なものから高度なものまで、ストレージに関する質問をすると、エージェントがテナント内のすべてのサイトを分析し、回答と、対応につながるインサイトを提供します。

#### テナント全体のバージョン削除と What-if 分析 - パブリック プレビュー

What-if 分析では、バージョン削除機能がどのバージョンを削除し、その操作がどのような影響を与えるかを事前に確認できます。その後、実際にテナント単位のバージョン削除ジョブを実行して、ストレージの空き容量を増やせます。既存のサイト単位・ドキュメント ライブラリ単位のバージョン削除機能に似ていますが、対象をテナント全体のジョブに拡張したものです。テナント全体のバージョン削除と What-if 分析は、Copilot を利用するすべてのお客様が利用できます。初期リリースは PowerShell のみで提供し、その後 SharePoint Admin Agent にも対応する予定です。詳しくは、[テナント単位のバージョン削除](https://learn.microsoft.com/sharepoint/trim-versions#trim-existing-versions-at-the-tenant-level)をご覧ください。

#### SharePoint の追加ストレージの従量課金メーター - 2027 年 1 月に一般提供

アクティブなデータの管理と支払いも、より簡単になります。

**Microsoft 365 SharePoint Storage はパブリック プレビューで、2027 年 1 月に一般提供される予定です。** この従量課金メーターによって、運用の負担をほとんど増やさずに、アクティブなストレージの使用量を拡大できます。Microsoft 365 Archive とシームレスに連携し、日々使っているストレージに対してのみ、アクティブとアーカイブを組み合わせた最も低い料金が適用されます (月次課金)。アクティブとアーカイブのストレージの合計使用量が、事前に割り当てられた容量を超える場合、アーカイブの使用量に対して料金が発生します。将来使うストレージ パックの費用を最大 1 年前に前払いしたり、予測によって前払いした容量を正確に管理しようとしたりする必要はありません。ストレージの支払いに関するコンプライアンス違反のリスクもなくなります。従量課金メーターの料金はストレージ パックと同じ、月額 0.20 米ドル/GB です。詳しくは、[Microsoft 365 SharePoint Storage の有効化](https://learn.microsoft.com/microsoft-365/commerce/add-storage-space?view=o365-worldwide#add-microsoft-365-sharepoint-storage)をご覧ください。

#### 3. Microsoft 365 の企業向けライフサイクル管理の機能強化

#### Multi-Geo の既定の地域の移動 - パブリック プレビュー

[Microsoft 365 Multi-Geo](https://aka.ms/M365MultiGeo) では、既存の 1 つの Microsoft 365 テナントを、複数の地理的な地域に拡張できます。Multi-Geo テナントには、データを保存する既定の地域と、1 つ以上のサテライト地域があります。

Microsoft が新しい国にデータセンターを開設すると、既定の地域を新しい場所に移したいと考えるお客様もいます。たとえば、データをドイツ国内に保存するため、既定の地域をヨーロッパのマクロ地域からドイツのローカル地域へ移す場合です。

今回、SharePoint と OneDrive のプライマリ地域を、ヨーロッパやアジア太平洋のような広い地域から、それぞれドイツや韓国のような特定のローカル地域に変更できるようにします。この機能は、現在パブリック プレビューです。

## 今すぐ始める

Microsoft 365 をこれから利用する場合は、[Microsoft 365 サブスクリプションの試用・購入方法](https://docs.microsoft.com/en-us/microsoft-365/commerce/try-or-buy-microsoft-365?view=o365-worldwide)をご覧ください。

この記事で紹介したすべてのプライベート プレビューには、[こちらから登録](https://aka.ms/AgentandContentGovernancePreviews)できます。

#### Ignite 2026 の関連セッション

1. [BRK218: SharePoint: AI 時代に向けたナレッジ プラットフォームのモダン化](https://ignite.microsoft.com/en-US/sessions/1787856606082001E6wr-1791588324221001CNQv?source=sessions) - 11 月 17 日 (火) 14:00-14:45、Moscone West | Level 2、Room 2002
2. [THR852: ナレッジ戦略がなければ AI が失敗する理由](https://ignite.microsoft.com/en-US/sessions/1787856575025001EQOe-1791587925698001FjVS?source=sessions) - 11 月 17 日 (火) 16:40-17:05、Moscone South | The Hub、Theater D
3. [BRK211: Microsoft Copilot と Copilot Cowork (Cowork) の保護とガバナンス](https://ignite.microsoft.com/en-US/sessions/1787856605022001Ezdz-1791588286877001CISo?source=sessions) - 11 月 19 日 (木) 11:30-12:15、Marriott Marquis | Lower B2、Yerba Buena Salon 9
4. [LTG1168: 信頼できる AI の基盤: SharePoint のセキュリティと復元力](https://ignite.microsoft.com/en-US/sessions/1787856662729001EkCU-1791588249758001CzTF?source=sessions) - 11 月 19 日 (木) 9:00-9:15、Moscone South | The Hub、Lightning Talk 2
5. [BRK219: 仕事の流れの中の AI: AI 時代の OneDrive](https://ignite.microsoft.com/en-US/sessions/1787856606232001EOEz-1791814921046001C62Q?source=sessions) - 11 月 19 日 (木) 14:45-15:30 PT、Marriott Marquis | Lower B2、Yerba Buena Salon 7
6. [BRK217: Copilot in SharePoint による実際の AI 変革](https://ignite.microsoft.com/en-US/sessions/1787856605931001EI5K-1791588217922001CW4I?source=sessions) - 11 月 19 日 (木) 16:00-16:45、AMC Metreon | Level 3、Theater 12
7. [LAB650: Copilot in SharePoint でナレッジに基づくワークスペースを構築](https://ignite.microsoft.com/en-US/sessions/1787856870612001hIPz-1791820466076001iPnQ?source=sessions) - 11 月 17 日 (火) 14:00-15:15、11 月 18 日 (水) 16:00-17:15、11 月 19 日 (木) 16:30-17:45、11 月 20 日 (金) 10:45-12:00
8. PREL39: Copilot と Cowork の準備・保護・ガバナンス - 11 月 16 日 (月) 13:00-17:00、Moscone West | Level 2 | Room 2016
9. Ignite オンデマンド セッション: [Agent Rewind](https://aka.ms/Ignite2026/OnDemand/AgentRewind) - Brad Gussin
10. Ignite オンデマンド セッション: [Microsoft 365 管理者向けのエージェント ガバナンス - Agent Lineage](https://aka.ms/ignite-mal) - Vinod Kurpad
