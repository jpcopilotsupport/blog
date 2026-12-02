---
title: "アプリに適した文書管理プラットフォームを選ぶ: SharePoint Embedded"
date: 2026-11-30 12:00
tags:
  - SharePoint Embedded
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "1.0.0"
  source_url: https://devblogs.microsoft.com/microsoft365dev/choose-the-right-document-platform-for-your-app-sharepoint-embedded/
---
※ この記事は、[Choose the right document platform for your app: SharePoint Embedded](https://devblogs.microsoft.com/microsoft365dev/choose-the-right-document-platform-for-your-app-sharepoint-embedded/) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

文書管理プラットフォームの選択は、単なるストレージの選択ではなく、アーキテクチャ上の判断です。[SharePoint Embedded](https://aka.ms/spe-learn?WT.mc_id=MTC-blogC-202611) は、ユーザー エクスペリエンス、業務ロジック、ナビゲーションをアプリ内に保ちながら、Microsoft 365 水準のファイル・文書機能を必要とするアプリ向けに設計されています。

## SharePoint Embedded とは

SharePoint Embedded は、Microsoft 365 を基盤とする、API のみのクラウド型ファイル・文書管理プラットフォームです。利用体験を担うアプリを開発し、Microsoft Graph を通じてコンテナー、ファイル、フォルダー、メタデータ、バージョン、検索、アクセス許可、ライフサイクル操作にアクセスします。コンテンツは開発者のテナントへ移されるのではなく、利用する組織の Microsoft 365 テナント内に保持されます。

SharePoint サイトでも、ナビゲーションを非表示にした文書ライブラリでも、SharePoint Framework ソリューションでも、汎用のオブジェクト ストレージでもありません。単独で使えるエンド ユーザー向けインターフェイスや、ノーコードで利用する方法はありません。SharePoint Embedded は、アプリを開発または展開するチーム向けのものです。

## 選択のための簡単な判断基準

**文書が、利用者が移動する先ではなく、製品の利用体験の一部である場合に SharePoint Embedded を使用します。**

SharePoint Embedded が特に適しているシナリオの例を紹介します。

- **アプリに組み込む文書ワークフロー:** 案件管理、請求管理、契約、記録、オンボーディング、プロジェクト ワークスペース、業界向けアプリなど、ファイルが所定の業務プロセスを支えるもの。
- **マルチテナント SaaS:** ISV は、一貫したアプリの利用体験を提供しながら、各お客様の文書をそれぞれのお客様の Microsoft 365 テナント内に保持できます。
- **アプリ内での Microsoft 365 の共同作業:** 成熟した文書サービスを作り直すことなく、Office ファイルの表示、編集、共同編集、バージョン履歴、ごみ箱、アクセス許可、検索を追加できます。
- **コンプライアンス要件の厳しいソリューション:** ライセンスとサポートされる構成の条件に従い、保持、電子情報開示、監査、秘密度ラベル、データ損失防止など、適用可能な Microsoft Purview の機能を利用できます。
- **企業向け AI のグラウンディング:** 必要な検索・取得機能が有効で、ライセンスがあり、利用可能な場合 (一部はプレビュー)、ガバナンスが適用された企業のファイルを外部ベクトル データベースへ事前にコピーせずに、カスタム エージェントのグラウンディングに使用できます。

詳細は、[SharePoint Embedded のシナリオとユース ケース](https://learn.microsoft.com/sharepoint/dev/embedded/scenarios-and-use-cases?WT.mc_id=MTC-blogC-202611)を参照してください。

## 別のプラットフォームの方が適している場合

SharePoint Embedded は、アプリを中心とした文書の利用体験のために設計されていますが、すべてのワークロードに最適なわけではありません。選択する前に、利用者がどこで作業すべきか、アプリにどのような機能が必要かを検討します。

利用者が主に SharePoint や Teams で作業する場合は、通常、SharePoint Embedded よりも従来の SharePoint サイトやライブラリの方が適しています。

Microsoft 365 の文書、共同作業、検索、コンプライアンスの機能を必要とせず、オブジェクト ストレージが必要な場合は、SharePoint Embedded よりも Azure Blob Storage の方が適している可能性があります。

## アーキテクチャが検討に与える影響

SharePoint Embedded は、コンテンツを**コンテナー**に整理し、**コンテナー タイプ**でグループ化します。コンテナー タイプは、所有アプリと、アクセスの動作、構成可能な機能、課金責任を結び付けます。コンテナーは、その中のファイルとフォルダーに対するストレージ、セキュリティ、コンプライアンスの境界です。

この分離は、企業の業務アプリとマルチテナント SaaS の両方を支えます。開発者テナントはアプリ登録とコンテナー タイプを所有し、利用側テナントはコンテナーとコンテンツをホストします。1 つの所有アプリには 1 つのコンテナー タイプが関連付けられるため、この設計は意識的に判断する必要があります。

詳細は、[SharePoint Embedded のアプリとテナントのアーキテクチャ](https://learn.microsoft.com/sharepoint/dev/embedded/plan/app-tenant-architecture?WT.mc_id=MTC-blogC-202611)、および[コンテナー タイプとコンテナー](https://learn.microsoft.com/sharepoint/dev/embedded/plan/container-types-containers?WT.mc_id=MTC-blogC-202611)を参照してください。

## ガバナンスの盲点を作らずに分離する

アプリがユーザー エクスペリエンスを提供するため、利用者は通常、その背後にある SharePoint サイトへ移動しません。これにより、アプリのワークフロー ルールに沿って作業しやすくなります。同時に、テナント管理者は SharePoint 管理センターと PowerShell を通じたガバナンス機能を引き続き利用でき、権限のあるコンプライアンス チームは、サポートされる Microsoft 365 の制御を適用できます。

アクセス許可は、設計の中心となる要素です。検索と取得の範囲は、アプリのコンテナー タイプまたはコンテナーに限定する必要があり、結果はサインインした利用者のアクセス許可に基づいて絞り込まれます。コンテナーの境界、メンバーシップ、共有ポリシー、アプリのアクセス許可は、リリース後の設定作業ではなく、製品アーキテクチャの一部として扱います。

詳細は、SharePoint Embedded アプリの[認証とアクセス許可の計画](https://learn.microsoft.com/sharepoint/dev/embedded/plan/authentication-permissions?WT.mc_id=MTC-blogC-202611)、および[セキュリティ、コンプライアンス、ガバナンスの計画](https://learn.microsoft.com/sharepoint/dev/embedded/plan/security-compliance-governance?WT.mc_id=MTC-blogC-202611)を参照してください。

## ガバナンスが適用されたコンテンツを Copilot とエージェントで活用する

SharePoint Embedded のコンテンツは、Microsoft 365 Copilot に自動的に公開されるわけではありません。検出可能性はコンテナー タイプ単位で管理され、テナントの制御下にあります。有効化され、適切なライセンスがある場合、アプリは Microsoft Search、Microsoft 365 Copilot Retrieval API、または Microsoft Foundry の SharePoint ナレッジ ソース (プレビュー) を使用できます。これにより、お客様の Microsoft 365 テナント内に保持された[コンテンツをエージェントのグラウンディングに使用](https://learn.microsoft.com/sharepoint/dev/embedded/plan/ground-ai-without-a-vector-db?WT.mc_id=MTC-blogC-202611)できます。

ここが重要な違いです。SharePoint Embedded では、アプリが企業の文書のコピーを外部ベクトル データベースに別途保持しなくても、ガバナンスが適用された取得機能を提供できます。検索、取得、エージェントの機能の一部は引き続きプレビューのため、本番環境の設計では、現時点での提供状況、アクセス許可、課金、API バージョンを確認することが推奨されます。

詳細は、[Microsoft 365 Copilot とエージェント機能の追加](https://learn.microsoft.com/sharepoint/dev/embedded/build/agent-experiences?WT.mc_id=MTC-blogC-202611)、および[外部ベクトル データベースを使わない企業コンテンツによる AI のグラウンディング](https://learn.microsoft.com/sharepoint/dev/embedded/plan/ground-ai-without-a-vector-db?WT.mc_id=MTC-blogC-202611)を参照してください。

## コスト モデルを早い段階で理解する

SharePoint Embedded は従量課金制で、Azure サブスクリプションを通じて課金されます。[現在の課金メーター](https://learn.microsoft.com/sharepoint/dev/embedded/reference/billing-meters?WT.mc_id=MTC-blogC-202611)には、アクティブ ストレージ、アーカイブ済みストレージ、アプリが開始した Microsoft Graph トランザクション、エグレスが含まれます。ストレージの計測対象は、表示されるファイルだけではありません。メタデータ、バージョン、ごみ箱のコンテンツ、削除済みコンテナーのコレクション内のコンテンツも、使用量に算入される場合があります。

本番用コンテナー タイプは、[2 つの課金責任モデル](https://learn.microsoft.com/sharepoint/dev/embedded/plan/choose-billing-model?WT.mc_id=MTC-blogC-202611#billing-models)に対応しています。[**標準課金**](https://learn.microsoft.com/sharepoint/dev/embedded/plan/choose-billing-model?WT.mc_id=MTC-blogC-202611#standard-billing)では、開発者またはアプリを所有するテナントが支払います。[**パススルー課金**](https://learn.microsoft.com/sharepoint/dev/embedded/plan/choose-billing-model?WT.mc_id=MTC-blogC-202611#pass-through-billing)では、各利用側テナントが自身の使用分を支払います。課金モデルはコンテナー タイプの作成時に選択し、後から切り替えることはできません。変更するには、新しいコンテナー タイプが必要です。

プラットフォームを比較する際は、ワークロード全体をモデル化することが重要です。予想されるファイルの増加、バージョン管理、保持、Graph の呼び出し量、ダウンロード、ライフサイクルの状態、運用管理に加え、Microsoft 365 の共同作業とコンプライアンスのサービスを別の場所で再現するための開発コストも考慮します。

詳細は、[SharePoint Embedded の課金モデル](https://learn.microsoft.com/sharepoint/dev/embedded/plan/choose-billing-model#billing-models)と[課金メーター](https://learn.microsoft.com/sharepoint/dev/embedded/reference/billing-meters)を参照してください。

## 実践的な計画チェックリスト

1. アプリの利用体験を定義し、利用者が SharePoint へ移動するのではなく、アプリ内で作業すべきことを確認します。
2. シングルテナントまたはマルチテナントのアーキテクチャを選択し、開発者テナントと利用側テナントを特定します。
3. セキュリティ、コンプライアンス、ライフサイクル、規模、業務上の所有責任を踏まえて、コンテナーの境界を設計します。
4. コンテナー タイプを作成する前に、試用か本番か、標準課金かパススルー課金かを選択します。
5. ストレージ、バージョン、ごみ箱での保持、トランザクション、エグレス、アーカイブ利用の可能性をモデル化します。
6. 認証、アプリのアクセス許可、利用者のロール、外部共有、テナント管理を計画します。
7. シナリオに必要な Office、検索、Purview、Copilot、エージェントの機能を、ライセンスやプレビューの状況も含めて確認します。
8. 本番リリース前に、使用量、コスト、障害、スロットリング、ライフサイクル操作を把握するための可観測性を組み込みます。

## 文書戦略を実行に移す

SharePoint Embedded が特に力を発揮するのは、Microsoft 365 の境界、共同作業、ガバナンスを維持しながら、文書を製品に組み込まれた一部として扱う必要があるアプリです。お客様がコンテンツを Microsoft 365 の外に移すことなく、開発者が利用体験を制御できます。

すべてのファイル ワークロードに対して、自動的に最適な答えとなるわけではありません。適切な選択は、構築する利用体験、必要なコンプライアンス機能、コンテンツを保持すべき場所、サービスを運用し費用を負担する主体によって変わります。判断は早い段階で行い、終盤でのストレージの置き換えではなく、製品アーキテクチャ上の判断として行います。

## アプリの構築を始める

SharePoint Embedded がアプリに適している場合は、コーディング アシスタントを [**SharePoint Embedded MCP server**](https://learn.microsoft.com/sharepoint/dev/embedded/build/sharepoint-embedded-mcp-server?WT.mc_id=MTC-blogC-202611) (プレビュー) に接続し、自然言語でリソースをプロビジョニング・管理するところから始められます。`npx` と [`@microsoft/spe-mcp`](https://github.com/microsoft/SharePoint-Embedded-MCP-Server) を使って `npx @microsoft/spe-mcp` を実行し、SharePoint Embedded プロジェクトと、ファイルをアップロードできるサンプル アプリを作成するよう依頼します。

ガイド付きの画面から始めたい場合は、[**SharePoint Embedded Visual Studio Code extension**](https://marketplace.visualstudio.com/items?itemName=SharepointEmbedded.ms-sharepoint-embedded-vscode-extension) を使用できます。コンテナー タイプの作成、所有アプリと課金の構成、コンテナー タイプの登録、コンテナーの作成、サンプル アプリの読み込みを行えます。

**ESPC26 に参加する場合**は、12 月 1 日 15:15 CET の [Modernize Legacy Systems for the Copilot Era with SharePoint Embedded セッション](https://espc.tech/conference/espc-2026/programme/modernize-legacy-systems-for-the-copilot-era-with-sharepoint-embedded/)を予定に追加してください。Microsoft の James Eccles と Shreyas Saravanan が、ユーザー エクスペリエンスの制御を維持しながら、コンテンツ中心のアプリをモダナイズするための、安全でスケーラブルな API 駆動のコンテンツ基盤を SharePoint Embedded で提供する方法を紹介します。

**どこから始めるか迷った場合**は、[SharePoint Embedded のドキュメント ハブ](https://learn.microsoft.com/sharepoint/dev/embedded/sharepoint-embedded-documentation?WT.mc_id=MTC-blogC-202611)で、SharePoint Embedded の詳細と、[アプリに適しているかどうか](https://learn.microsoft.com/sharepoint/dev/embedded/scenarios-and-use-cases?WT.mc_id=MTC-blogC-202611)を確認してください。

***公開時の注意事項:*** *プレビューと記載された機能は変更される可能性があります。本番環境への展開前に、最新の Microsoft Learn ドキュメント、ライセンス、制限、リージョン別の提供状況を確認してください。*
