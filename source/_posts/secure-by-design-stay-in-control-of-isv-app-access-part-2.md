---
title: "セキュア バイ デザイン: ISV アプリのアクセス権を管理する – 第 2 部"
date: 2026-12-25 11:32
tags:
  - SharePoint Embedded
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "1.0.0"
  source_url: https://devblogs.microsoft.com/microsoft365dev/secure-by-design-stay-in-control-of-isv-app-access-part-2/
---
※ この記事は、[Secure by design: Stay in control of ISV app access – Part 2](https://devblogs.microsoft.com/microsoft365dev/secure-by-design-stay-in-control-of-isv-app-access-part-2/) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

## SharePoint Embedded App を新しく作成する

SharePoint Embedded App をご自身のカスタム アプリや Power Platform ソリューションで使用できるように、新しく作成してみましょう。

[新しい SharePoint Embedded App を作成する](https://learn.microsoft.com/sharepoint/dev/embedded/admin/create-apps-sharepoint-admin-center?WT.mc_id=MTC-blogB-202610)

この全 3 回の「Secure by design」シリーズでは、[SharePoint Embedded](https://aka.ms/spe?WT.mc_id=MTC-blogC-202612) が、アプリケーションが顧客向けに保存するコンテンツを Microsoft 365 の利用テナント内で保持し、お客様のポリシー、ID、監査ログの下で管理できる仕組みを詳しく解説します。コンテナー タイプ、登録と同意、階層的な承認モデル、ISV アプリで SharePoint Embedded を使用する際のコンテンツ アクセスまでを順に説明します。第 1 回「SharePoint Embedded でデータをテナント内に保持する」では、SharePoint Embedded のコンテナー タイプ、管理者の同意、登録、課金について説明しました。

この第 2 回では、階層的な承認モデルについて説明します。仕組み、ISV のアプリケーションが実行できる操作と実行できない操作、アクセスの取り消し方法を扱います。

## コンテナーとリクエストはテナント内に留まる

ISV モデルでは、「ほかの顧客が自社のデータを参照できるのか」という問いが最も重要です。そのため、仕組みを正確に理解する必要があります。

![ContainerTypeArchitecture image](ContainerTypeArchitecture.webp)

*図 1: 1 つのコンテナー タイプと分離された複数の顧客テナント*

**コンテナー タイプは定義であり、データストアではありません。** ISV の[所有テナントがアプリ登録とコンテナー タイプ定義を保持](https://learn.microsoft.com/sharepoint/dev/embedded/plan/security-compliance-governance?WT.mc_id=MTC-blogC-202612)しますが、顧客のコンテンツは保持しません。アプリが顧客 A 向けに実行されると、顧客 A の Microsoft 365 テナント内にコンテナーが作成され、そのコンテナーは顧客 A のポリシーと管理者によって管理されます。顧客 B のコンテンツも、顧客 B のテナント内に同じ方法で保存されます。Microsoft の計画ガイダンスでは、ISV アプリでは各顧客テナントが自身の SharePoint Embedded コンテンツを管理することが明確に示されています。

**すべてのテナントが個別の信頼判断です。** [アプリには個別のサービス プリンシパル](https://learn.microsoft.com/sharepoint/dev/embedded/plan/app-tenant-architecture?WT.mc_id=MTC-blogC-202612)と、各顧客テナントの個別の同意レコードがあります。顧客 A の同意は、顧客 B の同意とは別です。顧客 B が同意しない場合、アプリには顧客 B のテナント内で ID はありません。

![ContainerTypeArchitecture2 image](ContainerTypeArchitecture2.webp)

*図 2: テナント固有のトークンが各顧客リクエストをそれぞれの境界内に保持する*

詳細については、[セキュリティ、コンプライアンス、ガバナンスの計画](https://learn.microsoft.com/sharepoint/dev/embedded/plan/security-compliance-governance?WT.mc_id=MTC-blogC-202612)、[認証とアクセス許可の計画](https://learn.microsoft.com/sharepoint/dev/embedded/plan/authentication-permissions?WT.mc_id=MTC-blogB-202612)、[SharePoint Embedded アプリとテナントのアーキテクチャ](https://learn.microsoft.com/sharepoint/dev/embedded/plan/app-tenant-architecture?WT.mc_id=MTC-blogC-202612)を参照してください。

Microsoft Entra でのマルチテナント アプリの同意については、[Microsoft Identity Platform のアクセス許可と同意を要求する開発者ガイド](https://learn.microsoft.com/entra/identity-platform/consent-types-developer?WT.mc_id=MTC-blogC-202612)を参照してください。

### ISV が実行できる操作とできない操作

重要なのは、ISV の従業員と ISV のアプリケーションを区別することです。[ISV スタッフはテナント内で自動的に ID またはアクセス権を受け取ることはありません](https://learn.microsoft.com/sharepoint/dev/embedded/build/configure-authentication-authorization?WT.mc_id=MTC-blogC-202612)。組織がゲストとして明示的に追加した場合にのみサインインできます。アプリケーションは、同意した Microsoft Graph アクセス許可とテナントに登録されたコンテナー タイプのアクセス許可で許可された操作だけを実行できます。アプリケーションがバックグラウンド処理にアプリ専用アクセス許可を使用する場合、サインイン ユーザーなしで動作できます。そのため、これらのアクセス許可はサービスに必要な特定のタスクに限定し、オンボーディング時にレビューしてください。

そのため、登録のレビューが重要になります。ISV に、アプリ専用アクセスが本当に必要な操作を確認し、それ以外では可能な限り委任アクセスを優先し、統合監査ログのコンテナー URL を使用してアプリの操作を監視してください。

詳細については、[認証と承認の構成](https://learn.microsoft.com/sharepoint/dev/embedded/build/configure-authentication-authorization?WT.mc_id=MTC-blogC-202612)、[認証とアクセス許可の計画](https://learn.microsoft.com/sharepoint/dev/embedded/plan/authentication-permissions?WT.mc_id=MTC-blogC-202612)、[監査イベントの確認](https://learn.microsoft.com/sharepoint/dev/embedded/admin/review-audit-events?WT.mc_id=MTC-blogC-202612)を参照してください。

### アクセス許可を取り消す方法

コンテンツはテナント内に保持されるため、アクセスの取り消しはお客様の管理下にあります。管理者はコンテナー タイプの登録を削除し、Microsoft Entra ID のアプリのエンタープライズ アプリケーション (サービス プリンシパル)を[削除または無効化](https://learn.microsoft.com/graph/api/filestorage-delete-containertyperegistrations?view=graph-rest-1.0&tabs=http?WT.mc_id=MTC-blogC-202612)し、SharePoint 管理センターまたは PowerShell を使用してアプリのコンテナーを管理、アーカイブ、削除できます。コンテンツ自体は、その間もお客様の保持ポリシーと保持ロックの対象です。

詳細については、[セキュリティ、コンプライアンス、ガバナンスの計画](https://learn.microsoft.com/sharepoint/dev/embedded/plan/security-compliance-governance?WT.mc_id=MTC-blogC-202612)、[セキュリティとコンプライアンス制御の適用](https://learn.microsoft.com/sharepoint/dev/embedded/admin/apply-security-compliance-controls?WT.mc_id=MTC-blogC-202612)を参照してください。

### リクエストの階層的なアクセス モデル

SharePoint Embedded は Microsoft Entra ID 認証の上に[2 つのアクセス許可レイヤー](https://learn.microsoft.com/sharepoint/dev/embedded/plan/authentication-permissions#permission-layers?WT.mc_id=MTC-blogC-202612)を使用します。両方のレイヤーが必要です。Microsoft Graph アクセス許可は、アプリが SharePoint Embedded エンドポイントを呼び出すことを許可します。登録で設定するコンテナー タイプ アプリケーション アクセス許可は、アプリが特定のコンテナー タイプのコンテナーにアクセスすることを許可します。Graph の同意だけでは、コンテナーへのアクセスは許可されません。

![PermissionsLayer image](PermissionsLayer.webp)

*図 3: すべてのリクエストが各レイヤーを通過する必要がある*

詳細については、[認証とアクセス許可の計画](https://learn.microsoft.com/sharepoint/dev/embedded/plan/authentication-permissions?WT.mc_id=MTC-blogC-202612)を参照してください。

### 委任アクセスとアプリ専用アクセス

Microsoft は、セキュリティ、説明責任、監査可能性、および利用者のコンテナー メンバーシップとの整合性を高めるため、[可能な限り委任アクセスを推奨](https://learn.microsoft.com/sharepoint/dev/embedded/build/configure-authentication-authorization#prefer-delegated-access-when-possible?WT.mc_id=MTC-blogC-202612)しています。

| 項目 | 委任 (ユーザーに代わって) | アプリ専用 (ユーザーなし) |
|---|---|---|
| **Graph アクセス許可** | FileStorageContainer.Selected (委任) | FileStorageContainer.Selected (アプリケーション) |
| **管理者の同意** | 不要。ユーザーごとの同意が適用 | 顧客テナントで必要 |
| **有効なアクセス** | アプリのアクセス許可と利用者のコンテナー ロールの積集合 | コンテナー タイプ アプリケーション アクセス許可の全スコープ |
| **ユーザー メンバーシップ** | 利用者はコンテナーのメンバーである必要がある | 該当なし |
| **監査の帰属** | サインイン ユーザーに操作を帰属 | アプリケーションに操作を帰属 |
| **推奨される用途** | 対話型の利用者エクスペリエンス (既定) | バックグラウンド サービス、移行、処理パイプライン |

また、[機密クライアント アプリケーションを推奨](https://learn.microsoft.com/sharepoint/dev/embedded/build/configure-authentication-authorization#prefer-delegated-access-when-possible?WT.mc_id=MTC-blogC-202612)しています。パブリック クライアントは利用者にユーザー トークンを公開し、アプリの制御外で操作を行えるためです。コンテナーの作成には機密クライアントが必要で、パブリック クライアントでは失敗します。

SharePoint Embedded は、組織ですでに使用している [Microsoft Entra ID 管理機能](https://learn.microsoft.com/sharepoint/dev/embedded/build/configure-authentication-authorization#configure-the-microsoft-entra-id-app?WT.mc_id=MTC-blogC-202612)を基盤とします。委任ユーザー アクセスでは、Microsoft Entra ID を通じてユーザーを認証します。Microsoft Entra B2B を通じて表される外部ユーザーも対象です。条件付きアクセス、MFA 要件、外部コラボレーション ポリシーなど、組織に適用される ID ポリシーは、アプリケーションと SharePoint Embedded の承認レイヤーが認証された利用者のアクセス範囲を判断する前に、認証を制御できます。SharePoint Embedded 内では、委任された有効なアクセスが、アプリケーションのアクセス許可とコンテナー上の利用者のアクセス許可によってさらに制限されます。

アプリ専用アクセスは異なります。バックグラウンド サービスはサインイン ユーザーではなくアプリケーションの ID を使用して認証するため、ユーザーを対象とする MFA 要件や条件付きアクセス要件は、同じ方法では適用されません。組織は、ワークロード ID に対する Microsoft Entra の制御などを通じて、アプリケーション ID を個別に管理できます。

詳細については、[認証と承認の構成](https://learn.microsoft.com/sharepoint/dev/embedded/build/configure-authentication-authorization?WT.mc_id=MTC-blogC-202612)、[認証とアクセス許可の計画](https://learn.microsoft.com/sharepoint/dev/embedded/plan/authentication-permissions?WT.mc_id=MTC-blogC-202612)、[セキュリティ、コンプライアンス、ガバナンスの計画](https://learn.microsoft.com/sharepoint/dev/embedded/plan/security-compliance-governance?WT.mc_id=MTC-blogC-202612)を参照してください。

### コンテナー タイプ アプリケーション アクセス許可

登録では、委任呼び出しとアプリ専用呼び出しについて、各アプリケーションに[次のアクセス許可セット](https://learn.microsoft.com/sharepoint/dev/embedded/build/configure-authentication-authorization#grant-container-type-application-permissions?WT.mc_id=MTC-blogC-202612)を個別に付与します。

| アクセス許可 | 許可される操作 |
|---|---|
| **None** | このコンテナー タイプのコンテナーまたはコンテンツへのアクセスなし |
| **ReadContent** | コンテナー コンテンツの読み取り |
| **WriteContent** | コンテナー コンテンツの書き込み (ReadContent が必要) |
| **Create** | コンテナーの作成 |
| **Delete** | コンテナーの削除 |
| **Read** | コンテナー メタデータの読み取り |
| **Write** | コンテナー メタデータの更新 |
| **EnumeratePermissions** | コンテナー メンバーとそのロールの一覧表示 |
| **AddPermissions** | コンテナーへのメンバー追加 |
| **UpdatePermissions** | 既存メンバーのロール変更 |
| **DeletePermissions** | その他のメンバーの削除 (本人を除く) |
| **DeleteOwnPermission** | 自分のメンバーシップの削除 |
| **ManagePermissions** | メンバーの追加、削除 (本人を含む)、更新 |
| **ManageContent** | WriteContent に加えて、アプリ専用モードでのチェックアウト破棄 |
| **Full** | このコンテナー タイプのコンテナーに対するすべてのアクセス許可 |

たとえば、ISV が開発中にアプリを登録し、委任呼び出しとアプリ専用呼び出しの両方に Full アクセス許可を付与したとします。構築中は便利なショートカットですが、本番環境への移行前に見直す価値があります。文書受付サービスを例にすると、アプリ専用には Create、ReadContent、WriteContent だけが必要な場合があります。一方、サインイン ユーザーのロールによってアプリが実行できる操作をさらに制限できる委任呼び出しには、より広い権限を予約します。

すべてのコンテナー タイプにまたがる管理機能 (列挙、復元、消去、アクセス許可管理)には、別のアクセス許可 `FileStorageContainer.Manage.All` が使用されます。サインイン ユーザーは、SharePoint Embedded 管理者またはグローバル管理者である必要があります。

詳細については、[認証と承認の構成](https://learn.microsoft.com/sharepoint/dev/embedded/build/configure-authentication-authorization?WT.mc_id=MTC-blogC-202612)、[認証とアクセス許可の計画](https://learn.microsoft.com/sharepoint/dev/embedded/plan/authentication-permissions?WT.mc_id=MTC-blogC-202612)、[利用テナント管理者](https://learn.microsoft.com/sharepoint/dev/embedded/admin/consuming-tenant-admin?WT.mc_id=MTC-blogC-202612)を参照してください。

## 次に確認すること

SharePoint Embedded を使用すると、ISV はコンテンツを Microsoft 365 テナント内に保持したまま文書操作を提供でき、管理者はアプリがアクセスできる範囲を決定できます。さらに、SharePoint Embedded はテナントごとに顧客コンテンツを分離し、テナント固有の承認制御を使用します。

**次のステップ:** ISV アプリの登録とアクセス許可を確認し、テナントの監査ログを使用して操作を監視してください。[SharePoint Embedded](https://aka.ms/spe?WT.mc_id=MTC-blogC-202612)の詳細を参照してください。

**第 3 部では、**アクセスを付与する 3 つの方法、共有を許可する共有設定 2 件、アクセスを決定した後に保持できる Purview と管理者による制御について説明します。

SharePoint Embedded が初めての方は、1 月 19 日午前 10 時 (太平洋時間) の Reactor イベントのライブ配信「[_Build enterprise-ready, AI-powered, collaborative apps with SharePoint Embedded_](https://developer.microsoft.com/en-us/reactor/events/27736/)」に参加してください。[ドキュメント ハブ](https://learn.microsoft.com/sharepoint/dev/embedded/overview?WT.mc_id=MTC-blogB-202610)でも、開発開始前に必要なアーキテクチャ、アプリ モデル、コンテナー タイプ、課金、認証、セキュリティ、ガバナンスのガイダンスを確認できます。

***公開に関する注記:** プレビューとして識別された機能は変更される可能性があります。本番環境に展開する前に、最新の Microsoft Learn のドキュメント、ライセンス、制限、リージョンの提供状況を確認してください。*
