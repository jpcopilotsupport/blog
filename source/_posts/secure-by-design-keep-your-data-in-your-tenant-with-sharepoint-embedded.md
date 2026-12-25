---
title: "セキュア バイ デザイン: SharePoint Embedded でデータをテナント内に保持する – 第 1 部"
date: 2026-12-23 16:24
tags:
  - SharePoint Embedded
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "1.0.0"
  source_url: https://devblogs.microsoft.com/microsoft365dev/secure-by-design-keep-your-data-in-your-tenant-with-sharepoint-embedded/
---
※ この記事は、[Secure by design: Keep your data in your tenant with SharePoint Embedded – Part 1](https://devblogs.microsoft.com/microsoft365dev/secure-by-design-keep-your-data-in-your-tenant-with-sharepoint-embedded/) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

## SharePoint Embedded App を新しく作成する

SharePoint Embedded App をご自身のカスタム アプリや Power Platform ソリューションで使用できるように、新しく作成してみましょう。

[新しい SharePoint Embedded App を作成する](https://learn.microsoft.com/sharepoint/dev/embedded/admin/create-apps-sharepoint-admin-center?WT.mc_id=MTC-blogB-202612)

ISV が「アプリケーションは文書を [SharePoint Embedded](https://aka.ms/SPE?WT.mc_id=MTC-blogB-202612) に保存する」と説明した場合、セキュリティ チームからは次のような質問が出ます。データはどこに保存されるのか。ISV はデータを参照できるのか。同じ ISV の別の顧客がデータにアクセスできるのか。どのような権限が要求され、どうやって権限を取り消せるのか。

簡潔に答えると、Microsoft は SharePoint Embedded を、アプリケーションが顧客向けに保存するコンテンツをお客様自身の Microsoft 365 テナント内に保持し、お客様のポリシー、ID、監査ログの下で管理できるよう設計しました。ISV はコードと構成定義を提供します。お客様は、そのコードをテナントに対して実行してよいか、どのようなアクセス許可を付与するか、対象となるユーザーを誰にするかを決定します。

この全 3 回のシリーズでは、コンテナー タイプ、登録と同意、階層的な承認モデル、コンテンツへのアクセスまでを順に説明します。第 1 回は、SharePoint Embedded のコンテナー タイプ、管理者の同意、登録、課金から始めます。その中で、利用テナントが保持できる管理機能と、アプリを承認する前に CISO が確認すべき事項を紹介します。

## 最初に確認するのはコンテナー タイプ

SharePoint Embedded ソリューションは、[コンテナー タイプ](https://learn.microsoft.com/sharepoint/dev/embedded/plan/container-types-containers?WT.mc_id=MTC-blogB-202612)から始まります。コンテナー タイプは、アプリケーションが作成するコンテナーのアクセス、課金責任、および特定の動作を定義します。アプリケーションとプラットフォームの間の契約であり、セキュリティ レビュー担当者が最初に理解すべき要素です。

### 所有アプリとコンテナー タイプは 1 対 1

コンテナー タイプは、所有アプリケーションと呼ばれる正確に 1 つの Microsoft Entra ID アプリケーションと強く関連付けられます。SharePoint Embedded では、両者が 1 対 1 の関係になります。コンテナー タイプ ID は、すべてのコンテナーに不変のプロパティとして設定されます。プラットフォームは、この ID をアクセス承認、課金、および構成可能な動作に使用します。コンテナー タイプ ID と所有アプリケーション ID は、作成後に変更できません。SharePoint Embedded コンテンツの監査イベントにはコンテナー タイプ ID が記録されるため、どのアプリケーションのコンテンツを確認しているかを判別できます。

詳細については、[コンテナー タイプとコンテナー](https://learn.microsoft.com/sharepoint/dev/embedded/plan/container-types-containers?WT.mc_id=MTC-blogB-202612)、[コンテナー タイプの作成と構成](https://learn.microsoft.com/sharepoint/dev/embedded/build/create-container-type?WT.mc_id=MTC-blogB-202612)、[監査イベント](https://learn.microsoft.com/sharepoint/dev/embedded/reference/audit-events?WT.mc_id=MTC-blogB-202612)を参照してください。

### コンテナー タイプを作成できるユーザー

コンテナー タイプは、次の 4 つの方法で作成できます。

1. **SharePoint および SharePoint Embedded 管理者**は、SharePoint 管理センターで SharePoint Embedded > Apps を開き、ノーコードの操作でアプリとコンテナー タイプを作成できます。
2. 適切なアクセス許可を持つ **開発者**は、Visual Studio Code 用 SharePoint Embedded 拡張機能を使用できます。この拡張機能では、コンテナー タイプの作成、所有 Microsoft Entra ID アプリケーションと課金の構成、ローカル開発向けの登録を案内するフローを利用できます。
3. **開発者**は、SharePoint Embedded MCP サーバー (プレビュー) を使用することもできます。MCP 互換のコーディング エージェントに接続し、テナント管理者アカウントでサインインして、自然言語プロンプトでアプリとコンテナー タイプをプロビジョニングします。
4. 直接自動化する場合、所有テナントのゲスト以外のメンバー (**管理者ロールを持たないユーザーを含む**) は、委任された `FileStorageContainerType.Manage.All` アクセス許可を使用する Microsoft Graph `fileStorageContainerType` API を呼び出せます。このゲスト以外のメンバーは、自動的に所有者として割り当てられます。

コンテナー タイプに設定できる所有者は最大 3 名で、ゲスト以外の Microsoft Entra ユーザーだけがその役割を持てます。SharePoint Embedded 管理者とグローバル管理者は、所有テナント内のすべてのコンテナー タイプを表示および管理できます。それ以外のユーザーには、所有するコンテナー タイプだけが表示されます。

Microsoft は、最小権限の原則に従い、日常的な SharePoint Embedded の操作ではグローバル管理者ではなく SharePoint Embedded Administrator ロールを割り当てることを推奨しています。

![CreateContainerType image](CreateContainerType.webp)

*図 1: 作成パスと各パスの ID 要件*

詳細については、[コンテナー タイプの作成と構成](https://learn.microsoft.com/sharepoint/dev/embedded/build/create-container-type?WT.mc_id=MTC-blogB-202612)、[認証とアクセス許可の計画](https://learn.microsoft.com/sharepoint/dev/embedded/plan/authentication-permissions?WT.mc_id=MTC-blogB-202612)を参照してください。[VS Code を使用して最初のアプリを構築する方法](https://learn.microsoft.com/sharepoint/dev/embedded/build/quickstart-vscode?WT.mc_id=MTC-blogB-202612)と、[コーディング エージェントで MCP サーバーを使用してアプリを構築する方法](https://learn.microsoft.com/sharepoint/dev/embedded/build/sharepoint-embedded-mcp-server?WT.mc_id=MTC-blogB-202612)も確認できます。

### 目的と課金モデルを事前に選択する

コンテナー タイプには、Standard と Trial の 2 種類があります。Standard コンテナー タイプは課金対象で、Standard 課金 (所有テナントまたは ISV テナントへの課金) または Pass-through 課金 (利用テナントまたは顧客テナントへの課金) のいずれかを選ぶ必要があります。各テナントで作成できる Standard コンテナー タイプは合計 25 個までで、そのうち 1 個を無料トライアルとして利用できます。

コンテナー タイプの目的は作成時に固定されます。Trial コンテナー タイプを本番環境に変更することはできず、Standard 課金を後から Pass-through 課金に変更することもできません。誤った選択をした場合は、コンテナー タイプを再作成する必要があります。

| 課金対象 | 実行場所 |
|---|---|
| **Standard 課金**<br>開発者 / ISV | 開発者テナントと利用テナントで実行 |
| **Pass-through 課金**<br>顧客 | 利用テナントで実行 |
| **Trial**<br>無料 | 所有テナントのみ<br>30 日後に期限切れ |

CISO にとって、[課金モデル](https://learn.microsoft.com/sharepoint/dev/embedded/plan/choose-billing-model?WT.mc_id=MTC-blogB-202612)はコスト以外の理由でも重要です。Pass-through 課金では、顧客の課金管理者またはグローバル管理者が、ユーザーがコンテナーを作成できるようになる前に SharePoint Embedded の課金を有効にする必要があります。これにより、顧客側に明示的な承認ゲートがもう 1 つ追加されます。Standard 課金では顧客側の課金手順が不要になりますが、同意、登録、検証は不要になりません。

詳細については、[コンテナー タイプとコンテナー](https://learn.microsoft.com/sharepoint/dev/embedded/plan/container-types-containers?WT.mc_id=MTC-blogB-202612)、[コンテナー タイプの作成と構成](https://learn.microsoft.com/sharepoint/dev/embedded/build/create-container-type?WT.mc_id=MTC-blogB-202612)、[SharePoint Embedded の課金モデル](https://learn.microsoft.com/sharepoint/dev/embedded/plan/choose-billing-model?WT.mc_id=MTC-blogB-202612)を参照してください。

### セキュリティに影響する動作

作成後、[isSharingRestricted](https://learn.microsoft.com/sharepoint/dev/embedded/plan/container-types-containers?WT.mc_id=MTC-blogB-202612#container-type-configuration) (共有可能なユーザー)、isDiscoverabilityEnabled、urlTemplate など、Microsoft Graph を通じて更新できるコンテナー タイプの設定があります。[設定の変更は、すべての利用テナントに反映されるまで最大 24 時間かかります](https://learn.microsoft.com/graph/api/filestoragecontainertype-update?view=graph-rest-1.0&tabs=http&WT.mc_id=MTC-blogB-202612)。また、利用テナントで上書きされた設定は更新されません。この最後の点は重要です。ISV が既定値を設定しても、顧客側の上書き設定が優先されます。

## ISV アプリがテナントに入り込む仕組み: 同意、登録、課金

アプリを構築する組織は所有テナントです。アプリを実行してコンテンツを保存するすべての組織は利用テナントです。単一テナントの基幹業務アプリでは、両者が通常は同じテナントです。マルチテナントの ISV アプリでは、顧客テナントごとに利用テナントが作成され、顧客のファイルは顧客自身の Microsoft 365 テナント境界内に保持されます。

![RegisterContainerType image](RegisterContainerType.webp)

*図 2: コンテナー タイプから最初のコンテナーまでの 5 構成ステップ*

### ステップ 1: ISV がコンテナー タイプを作成する

ISV はアプリを作成し、アプリと顧客にとって Standard 課金と Pass-through 課金のどちらが適切かを判断します。作成後は、コンテナー タイプの目的と課金モデルは設定値が固定され、変更できません。

### ステップ 2: 管理者の同意でサービス プリンシパルを作成する

所有アプリケーションが利用テナントで動作するには、次の 2 点が満たされている必要があります。アプリのサービス プリンシパルがテナントにインストールされていること、コンテナー タイプを登録してコンテナーにアクセスするために必要なアクセス許可を持っていることです。通常、テナント管理者が所有アプリケーションに管理者の同意を付与すると、両方の要件が満たされます。

同意は Microsoft ID プラットフォームの管理者同意エンドポイントから要求します。

https://login.microsoftonline.com/{consuming-tenant-id}/v2.0/adminconsent?client_id={owning-app-clientid}&scope=https://graph.microsoft.com/.default&redirect_uri={spe-app-redirect-uri}

Microsoft は管理者に対し、[組織が信頼するアプリと発行元に対してのみ同意を付与する](https://learn.microsoft.com/sharepoint/dev/embedded/admin/grant-admin-consent-permissions?WT.mc_id=MTC-blogB-202612)よう明確に案内しています。クライアント ID の値を確認するまで、コピーした URL を使って同意しないでください。同意 URL は、その ID が示すアプリケーションにアクセス許可を付与します。各アクセス許可が要求される理由を理解できない場合は同意しないでください。

承認前に、ISV とともに次の表の項目を確認してください。

| 確認項目 | 重要な理由 |
|---|---|
| アプリケーション クライアント ID | 意図した所有アプリに同意していることを確認 |
| 発行元 | 信頼とサポートの所有権を確認 |
| アクセス許可の一覧 | 同意後にアプリが実行できる操作を確認 |
| コンテナー タイプ ID | アプリが所有するコンテナー タイプを特定 |
| ゲスト アプリ アクセス | 登録を通じてアクセスを受ける可能性がある他のアプリを特定 |
| 課金モデル | ユーザーがアプリを使用する前にテナントで課金を構成する必要があるかを確認 |

同意後は、Microsoft Entra 管理センター (エンタープライズ アプリケーション)で、アプリが想定された発行元とアプリケーション ID で存在すること、アクセス許可が想定された同意状態を示していること、予期しないアクセス許可が付与されていないことを確認します。サービス プリンシパルがない場合は、同意が完了していません。

詳細については、[管理者の同意とアクセス許可の付与](https://learn.microsoft.com/sharepoint/dev/embedded/admin/grant-admin-consent-permissions?WT.mc_id=MTC-blogB-202612)を参照してください。

### ステップ 3: コンテナー タイプの登録でアプリが実行できる操作を定義する

同意と登録は別々のゲートです。[管理者の同意](https://learn.microsoft.com/sharepoint/dev/embedded/admin/grant-admin-consent-permissions?WT.mc_id=MTC-blogB-202612)によって所有アプリケーションのサービス プリンシパルが利用テナントにインストールされ、オンボーディングに必要な Microsoft Graph アクセス許可が付与されます。ただし、SharePoint Embedded コンテナーへのアクセスは許可されません。[登録](https://learn.microsoft.com/sharepoint/dev/embedded/build/register-application-permissions?WT.mc_id=MTC-blogB-202612)は、1 つのコンテナー タイプに対するテナント固有の承認レコードです。参加可能な所有アプリケーションとゲスト アプリケーションを指定し、各アプリケーションに委任アクセス許可とアプリ専用アクセス許可を個別に割り当てます。登録が存在しないか不完全な場合、その後のコンテナーおよびコンテンツの呼び出しでアクセス拒否エラーが発生することがあります。

所有テナントは、アプリケーション、コンテナー タイプ ID、登録するアクセス許可モデルを提供します。そのコンテナー タイプの所有アプリケーションだけが登録 API を呼び出せます。登録 API を呼び出す前に、アプリケーションには利用テナントのサービス プリンシパルと管理者の同意が必要です。また、`FileStorageContainerTypeReg.Selected` を保持し、そのテナント向けの Microsoft Graph トークンを取得する必要があります。登録はユーザーに代わって実行でき、この場合はサインイン ユーザーが利用テナントの SharePoint Embedded 管理者またはグローバル管理者である必要があります。クライアント資格情報フローを使用するアプリ専用呼び出しでも実行できます。

利用テナントは承認レコードの管理を引き続き制御でき、利用テナントの管理者は登録を確認、変更、削除できます。所有テナントが必要なアクセスを提案し、各顧客はそれぞれの利用テナントについてアクセスを個別に承認、制限、または取り消すことができます。

![AuthorizeContainerType image](AuthorizeContainerType.webp)

*図 3: 所有テナントと利用テナントがアクセスを作成、登録、管理する仕組み*

詳細については、[管理者の同意とアクセス許可の付与](https://learn.microsoft.com/sharepoint/dev/embedded/admin/grant-admin-consent-permissions?WT.mc_id=MTC-blogB-202612)、[アプリケーション アクセス許可の登録](https://learn.microsoft.com/sharepoint/dev/embedded/build/register-application-permissions?WT.mc_id=MTC-blogB-202612)を参照してください。[SharePoint Embedded アプリとテナントのアーキテクチャ](https://learn.microsoft.com/sharepoint/dev/embedded/plan/app-tenant-architecture?WT.mc_id=MTC-blogB-202612)も確認できます。

### ステップ 4: 課金を有効化する

Pass-through アプリでは、利用テナントの課金管理者またはグローバル管理者が、[Microsoft 365 管理センターで pay-as-you-go サービス](https://learn.microsoft.com/sharepoint/dev/embedded/admin/setup-billing-microsoft-365-admin-center?WT.mc_id=MTC-blogB-202612) (Setup、Billing and licenses、Activate pay-as-you-go services) を有効化し、Azure サブスクリプションとリソース グループを接続します。この操作は課金管理者またはグローバル管理者ロールで実行できます。課金が有効になるまで、ユーザーは Pass-through アプリで新しいコンテナーを作成できません。その後の消費量は、顧客自身の Azure Cost Management に、ストレージ、アーカイブ ストレージ、API トランザクション、エグレスの 4 つのメーターで表示されます。

Microsoft は、最小権限の原則に従い、日常的な SharePoint Embedded の操作ではグローバル管理者ではなく SharePoint Embedded Administrator ロールを割り当てることを推奨しています。

詳細については、[Microsoft 365 管理センターで課金を設定する方法](https://learn.microsoft.com/sharepoint/dev/embedded/admin/setup-billing-microsoft-365-admin-center?WT.mc_id=MTC-blogB-202612)を参照してください。

### ステップ 5: コンテナーを作成する

これで、ユーザーは新しいコンテナーを作成し、アプリケーションの使用を開始できます。詳細はこのシリーズの第 2 回で説明します。

詳細については、[コンテナーの作成と管理](https://learn.microsoft.com/sharepoint/dev/embedded/build/create-manage-containers?WT.mc_id=MTC-blogB-202612)を参照してください。

## 次に確認すること

SharePoint Embedded により、ISV はデータを Microsoft 365 テナント内に保持したまま文書操作を提供でき、管理者はアプリがアクセスできる範囲を決定できます。

**チェックリストを使って次のステップに進みましょう。** 次の ISV アプリを承認する前に、ベンダーとクライアント ID、発行元、アクセス許可の一覧、コンテナー タイプ ID、ゲスト アプリ アクセス、課金モデルを確認してください。[SharePoint Embedded](https://aka.ms/spe?WT.mc_id=MTC-blogB-202612)の詳細を参照してください。

**第 2 回では、**階層的な承認モデルについて説明します。具体的には、仕組み、ISV のアプリケーションが実行できる操作と実行できない操作、アクセスの取り消し方法を扱います。

SharePoint Embedded が初めての方は、1 月 19 日午前 10 時 (太平洋時間) の Reactor イベントのライブ配信「[_Build enterprise-ready, AI-powered, collaborative apps with SharePoint Embedded_](https://developer.microsoft.com/en-us/reactor/events/27736/)」に参加してください。[ドキュメント ハブ](https://learn.microsoft.com/sharepoint/dev/embedded/overview?WT.mc_id=MTC-blogB-202610)でも、開発開始前に必要なアーキテクチャ、アプリ モデル、コンテナー タイプ、課金、認証、セキュリティ、ガバナンスのガイダンスを確認できます。

***公開に関する注記:** プレビューとして識別された機能は変更される可能性があります。本番環境に展開する前に、最新の Microsoft Learn のドキュメント、ライセンス、制限、リージョンの提供状況を確認してください。*
