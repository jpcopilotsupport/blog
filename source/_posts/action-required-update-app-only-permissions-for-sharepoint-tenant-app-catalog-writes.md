---
title: "対応が必要: SharePoint テナントの App Catalog への書き込みに使うアプリ専用アクセス許可の更新"
date: 2026-11-30 12:17
tags:
  - Microsoft Graph SharePoint/OneDrive
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "1.0.0"
  source_url: https://devblogs.microsoft.com/microsoft365dev/action-required-update-app-only-permissions-for-sharepoint-tenant-app-catalog-writes/
---
※ この記事は、[Action required: Update app-only permissions for SharePoint tenant App Catalog writes](https://devblogs.microsoft.com/microsoft365dev/action-required-update-app-only-permissions-for-sharepoint-tenant-app-catalog-writes/) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

アプリ専用認証を使用して SharePoint テナントの App Catalog の特定の箇所に直接書き込むアプリに対し、追加の認可要件が導入されます。

**2027 年 1 月 31 日**から、対象となるアプリ専用ワークフローには、**Office 365 SharePoint Online** リソースの **SharePointTenantSettings.ReadWrite.All** アプリケーションのアクセス許可が必要になります。この日以降、**Sites.ReadWrite.All** だけでは、対象となるテナントの App Catalog への書き込みが認可されなくなります。この変更は、CI/CD パイプライン、無人実行スクリプト、パートナーの展開サービスなど、自動化された展開やプロビジョニングのプロセスに影響する可能性があります。

権限のある管理者が App Catalog のユーザー インターフェイスで対話的に行う操作は、この新しいアプリケーションのアクセス許可要件の影響を受けません。委任認証を使用するワークフローにも、既存のユーザーおよび委任の認可が引き続き適用されます。

## 何が変わるのか

追加のアクセス許可チェックは、次のテナントの App Catalog 操作をアプリ専用認証で直接書き込む場合に適用されます。

- **Apps for SharePoint** へのパッケージの追加。
- 既存のパッケージの置き換えまたは更新。カタログ アイテムの更新も含まれます。
- **Tenant-Wide Extensions** のエントリの追加または更新。

パッケージのチェックは、App Catalog の追加・更新のエントリ ポイントで実行されます。そのため、パッケージがテナント全体の拡張機能を登録しない場合でも、アプリ専用認証でパッケージをアップロードまたは更新する際に、新しいアクセス許可が必要になる場合があります。

ワークフローが影響を受けるかどうかは、ツールだけでなく、認証モードと実行する操作によって決まります。

| **シナリオ** | **影響** |
|---|---|
| 権限のある管理者が App Catalog の UI でパッケージをアップロードまたは更新する | 新しいアプリケーションのアクセス許可要件は適用されません。既存のユーザーの認可が引き続き適用されます。 |
| PnP PowerShell がユーザー認証または委任認証を使用する | 新しいアプリ専用の要件は適用されません。既存のユーザーおよび委任の認可要件が引き続き適用されます。 |
| PnP PowerShell が、証明書ベースの無人実行タスクなどでアプリ専用認証を使用する | 対象となるテナントの App Catalog への書き込みに、新しい要件が適用されます。 |
| カスタム アプリがアプリ専用認証で SharePoint REST または CSOM を使用する | 対象の書き込みに同じ要件が適用されます。この変更は PnP PowerShell 固有のものではありません。 |
| 統合処理が Microsoft Graph を使用する | 個別の API と認証フローを評価してください。この告知は、すべての Microsoft Graph 操作が影響を受けると示すものではありません。 |

## 必要なアプリケーションのアクセス許可

対象となるアプリ専用認証での直接書き込みでは、呼び出し元アプリに、**Office 365 SharePoint Online** リソースの **SharePointTenantSettings.ReadWrite.All** アプリケーションのアクセス許可が必要です。

2027 年 1 月 31 日以降、**Sites.FullControl.All** や **Sites.ReadWrite.All** などのアクセス許可だけでは、この追加の認可チェックを満たせません。これは、SharePointTenantSettings.ReadWrite.All がそれらのアクセス許可を置き換えるという意味ではありません。ほかの操作のために、既存のサイトのアクセス許可が引き続き必要になる場合があります。

Microsoft Graph と Office 365 SharePoint Online は、同じ SharePointTenantSettings.ReadWrite.All という名前のアクセス許可を公開していますが、それぞれ別のリソース上にある、別のアプリケーション ロールです。PnP PowerShell、SharePoint REST、CSOM から SharePoint を呼び出す場合、Microsoft Graph のアクセス許可だけを付与しても、SharePoint の認可チェックは満たせません。アプリには Office 365 SharePoint Online リソースのアクセス許可が必要で、そのアクセス許可が SharePoint のアクセス トークンに含まれている必要があります。

ほかの認可チェックと、パッケージやコンポーネントの検証も引き続き適用されます。

## 対応が必要なワークフロー

次のように、アプリ専用認証による自動化でテナントの App Catalog に書き込む場合は、構成を見直してください。

- SharePoint Framework パッケージをアップロードまたは更新する CI/CD パイプライン。
- 証明書ベースの無人実行 PnP PowerShell スクリプト。
- Tenant-Wide Extensions を更新するプロビジョニング ソリューション。
- アプリ専用認証で SharePoint REST または CSOM を使用するカスタム アプリ。
- お客様に代わってこれらの操作を行う、パートナー運営の展開サービス。

SharePoint Framework や PnP PowerShell を使用しているだけで、ワークフローが影響を受けるわけではありません。アプリ専用認証を使用し、対象となる書き込み操作のいずれかを実行するワークフローが対象です。

## 対応手順

対象となる各ワークフローで、次の対応を行います。

1. アプリ専用ワークフローが使用する Microsoft Entra ID のアプリ登録を特定します。
2. **Office 365 SharePoint Online** リソースの **ReadWrite.All** アプリケーションのアクセス許可を付与します。
3. そのアクセス許可について、テナント管理者の同意を取得します。
4. 再接続または認証の更新を行い、ワークフローが新しい SharePoint アクセス トークンを取得するようにします。
5. 関連するパッケージのアップロード、パッケージの更新、Tenant-Wide Extensions の操作を再テストします。
6. ワークフローに必要なほかのアクセス許可は維持します。

ワークフローが SharePoint を直接呼び出す場合は、Office 365 SharePoint Online のロールの代わりに Microsoft Graph のロールを付与しないでください。

## 影響を受けない操作

この変更では、次の操作に新しいアプリケーションのアクセス許可要件は追加されません。

- 権限のある管理者が対話的に行う App Catalog の操作。
- ユーザー認証または委任認証を使用する要求。必要な場合の **ManageWeb** を含め、既存の認可要件は引き続き適用されます。
- App Catalog の読み取り専用操作。
- 削除操作。この変更で明示された範囲には含まれません。
- サイト コレクションの App Catalog 操作に対する既存の認可。テナント設定のアプリケーションのアクセス許可は、それらの要件の代わりにはなりません。
- 既に展開済みの SharePoint Framework ソリューションの実行時の利用。その後のパッケージや構成の自動更新は、引き続き影響を受ける場合があります。
- 信頼された内部の展開操作。これらは別の認可経路を使用します。

## スケジュール

- **2027 年 1 月 31 日:** 対象となる、アプリ専用認証でのテナントの App Catalog への直接書き込みに、**ReadWrite.All** だけを使用できる予定の最終期限です。
- **2027 年 1 月 31 日以降:** 対象のワークフローには、**Office 365 SharePoint Online** リソースの **SharePointTenantSettings.ReadWrite.All** アプリケーションのアクセス許可を含める必要があります。**Sites.ReadWrite.All** だけに依存するワークフローは、拒否される場合があります。

お客様とパートナーは、2027 年 1 月 31 日より前に、アプリ専用認証での展開の自動化を見直し、再テストすることが推奨されます。

## 詳細情報

- [テナントの App Catalog 操作に必要なアプリ専用アクセス許可の構成](https://learn.microsoft.com/sharepoint/dev/spfx/tenant-app-catalog-app-only-permissions)
- [Microsoft Entra ID のアプリ専用認証によるアクセス権の付与](https://learn.microsoft.com/sharepoint/dev/solution-guidance/security-apponly-azuread)
- [Microsoft Graph の SharePoint テナント設定のアクセス許可](https://learn.microsoft.com/graph/api/sharepointsettings-get?view=graph-rest-1.0)

注意: この参照先は Microsoft Graph リソースについて説明しています。同じ名前の Microsoft Graph のアクセス許可は、SharePoint の直接呼び出しで必要な Office 365 SharePoint Online のアプリケーション ロールの代わりにはなりません。
