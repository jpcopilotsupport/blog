---
title: "セキュア バイ デザイン: SharePoint Embedded でスマートに共有し、安心してガバナンスする – 第 3 部"
date: 2026-12-25 12:00
tags:
  - SharePoint Embedded
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "1.0.0"
  source_url: https://devblogs.microsoft.com/microsoft365dev/secure-by-design-share-smart-govern-with-confidence-with-sharepoint-embedded-part-3/
---
※ この記事は、[Secure by design: Share smart, govern with confidence with SharePoint Embedded – Part 3](https://devblogs.microsoft.com/microsoft365dev/secure-by-design-share-smart-govern-with-confidence-with-sharepoint-embedded-part-3/) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

## SharePoint Embedded App を新しく作成する

SharePoint Embedded App をご自身のカスタム アプリや Power Platform ソリューションで使用できるように、新しく作成してみましょう。

[新しい SharePoint Embedded App を作成する](https://learn.microsoft.com/sharepoint/dev/embedded/admin/create-apps-sharepoint-admin-center?WT.mc_id=MTC-blogD-202612)

この全 3 回シリーズでは、[SharePoint Embedded](https://aka.ms/spe?WT.mc_id=MTC-blogD-202612) が、アプリケーションが顧客向けに保存するコンテンツを Microsoft 365 テナント内で保持し、お客様のポリシー、ID、監査ログの下で管理できる仕組みを詳しく解説します。コンテナー タイプ、登録と同意、階層的な承認モデル、ISV アプリで SharePoint Embedded を使用する際のコンテンツ アクセスまでを順に説明します。

第 1 回「SharePoint Embedded でデータをテナント内に保持する」では、SharePoint Embedded のコンテナー タイプ、管理者の同意、登録、課金について説明しました。第 2 回「ISV アプリのアクセス権を管理する」では、階層的な承認モデル、ISV のアプリケーションが実行できる操作と実行できない操作、アクセスの取り消し方法について説明しました。

第 3 回では、アクセスを付与する 3 つの方法、共有を許可する 2 つの共有設定、決定後に利用できる Purview と管理者による制御について説明します。

## コンテナー権限、招待、共有リンク

アプリが信頼され、登録された後の日常的な課題は、人にコンテンツへのアクセス権をどのように付与するかです。SharePoint Embedded は、[3 つの方法](https://learn.microsoft.com/sharepoint/dev/embedded/build/share-files-manage-permissions?WT.mc_id=MTC-blogD-202612)を提供します。これらは互換性がありません。シナリオごとに適切な方法を選択すると、展開を整理し、アクセス許可の拡散を抑えられます。

アクセスを付与する方法は 3 つです。チームにはコンテナー ロール、特定の 1 人と 1 ファイルには招待、広範囲での配布には共有リンクを使用します。

| 項目 | コンテナー権限 | 招待 (追加) | 共有リンク |
|---|---|---|---|
| **アクセス** | メンバーシップとロール | DriveItem / invite | DriveItem / createLink |
| **スコープ** | コンテナー全体 | 1 つのファイルまたはフォルダー | 1 つのファイルまたはフォルダー |
| **継承** | チーム全体に継承 | 名前付きのサインイン済み ID | リンクの種類と対象ユーザー |
| **ロール** | Reader、Writer、Manager、Owner | Reader または Writer | 共有機能で制限 |
| **メモ** | アプリまたは管理者がロールを設定 | コンテナーのルートにはアクセス許可を適用できない | アクセス許可を一覧表示および取り消し可能 |
| **最適な用途** | 継続的なチームまたは案件 | 外部の相手と 1文書 | 大規模な迅速な配布 |

詳細については、[ファイルの共有とアクセス許可の管理](https://learn.microsoft.com/sharepoint/dev/embedded/build/share-files-manage-permissions?WT.mc_id=MTC-blogD-202612)を参照してください。

### コンテナー権限: セキュリティ境界

分離はコンテナー レベルで行います。コンテナーはスケール単位であると同時に、セキュリティ境界でもあります。[コンテナー ロール](https://learn.microsoft.com/sharepoint/dev/embedded/build/share-files-manage-permissions?WT.mc_id=MTC-blogD-202612)は、そのコンテナー内のすべてのコンテンツに継承されるベースライン アクセスを提供します。

| ロール | アクセス |
|---|---|
| **Reader** | コンテナーのプロパティとコンテンツを読み取る |
| **Writer** | Reader アクセスに加えて、コンテンツの作成、更新、削除、および適用可能なコンテナー プロパティの更新を行う |
| **Manager** | Writer アクセスに加えて、コンテナー メンバーシップを管理する |
| **Owner** | Manager アクセスに加えて、コンテナーを削除する |

ユーザーがコンテナー メンバーシップを取得する方法は 2 つあります。直接追加する方法と、コンテナーのメンバーである Microsoft 365 グループを通じて間接的に追加する方法です。委任呼び出しでユーザーがコンテナーを作成すると、そのユーザーは自動的に Owner になります。

**設計ルール**

SharePoint Embedded のコンテンツはコンテナーからアクセス許可を継承し、任意のファイルまたはフォルダーで継承を解除できません。* そのため、コンテナーで対象ユーザーの境界を設定します。相互にコンテンツを参照すべきでない 2 つのグループがある場合は、同じコンテナー内の別のフォルダーではなく、別のコンテナーに所属させる必要があります。* アイテム レベルで継承を解除する機能は SharePoint Embedded のロードマップに含まれており、提供時期は近日発表予定です。

プロジェクト チーム、法務案件チーム、deal room、クレーム対応チームなど、定義されたグループが業務内容へ継続的にアクセスする必要がある場合は、コンテナー権限を使用します。参加者と退出者は既存の ID ライフサイクルで管理されるため、可能な限りグループを使用してメンバーシップを管理します。

詳細については、[ファイルの共有とアクセス許可の管理](https://learn.microsoft.com/sharepoint/dev/embedded/build/share-files-manage-permissions?WT.mc_id=MTC-blogD-202612)を参照してください。

### 招待: 名前付きユーザーへの追加のアイテム レベル アクセス

コンテナーには参加せずに、特定の人物に 1 つの文書へのアクセス権を付与する必要がある場合があります。SharePoint Embedded は、[Microsoft Graph driveItem invite エンドポイント](https://learn.microsoft.com/graph/api/driveitem-invite?view=graph-rest-1.0&tabs=http?WT.mc_id=MTC-blogD-202612)を使用して、追加のアクセス許可を付与します。

**Invite エンドポイント**

```http
POST https://graph.microsoft.com/v1.0/drives/{drive-id}/items/{item-id}/invite
{
  "recipients": [
    { "email": "user@contoso.com" }
  ],
  "requireSignIn": true,
  "sendInvitation": false,
  "roles": ["write"]
}
```

セキュリティ レビュー担当者が確認すべき[主要な動作](https://learn.microsoft.com/sharepoint/dev/embedded/build/share-files-manage-permissions?WT.mc_id=MTC-blogD-202612)は次のとおりです。

- 権限は追加型です。継承された Reader アクセスを持つユーザーが 1 つの文書への編集アクセスを受け取る場合があります。後で権限を削除しても、継承されたコンテナー ロールは削除されません。
- 閲覧アクセスには roles read、編集アクセスには roles write を使用し、sendInvitation を false に設定します。アプリが通知体験を所有します。
- [アイテムを共有しても](https://learn.microsoft.com/sharepoint/dev/embedded/build/configure-authentication-authorization?WT.mc_id=MTC-blogD-202612#understand-container-permissions)、コンテナーまたはコンテナー内のほかのアイテムへのアクセスは付与されません。
- 追加のアクセス許可はコンテナーのルート フォルダーには適用できません。すべてのコンテンツへのアクセスが必要な場合は、コンテナー ロールに追加してください。
- アプリ専用リクエストでは既存のユーザーとゲストを招待できますが、新しいゲストを招待することはできません。
- 追加のアクセス許可は、元々追加されたアイテムだけで削除できます。削除後もユーザーのアクセスが残っている場合は、継承されたコンテナー ロール、グループ メンバーシップ、親フォルダーの権限を確認してください。

特定の名前付きサインイン ID が特定のファイルまたはフォルダーへのアクセスを必要とする場合、招待を使用します。たとえば、社外の弁護士が契約の 1 つを確認する場合、監査担当者が 1 つのワークペーパーを編集する場合、対象分野の専門家が 1 つの成果物に参加する場合です。

![ContainerInvite image](ContainerInvite.webp)

*図 1: 招待によってコンテナーのベースラインにアイテムレベルのアクセスが追加される方法*

詳細については、[ファイルの共有とアクセス許可の管理](https://learn.microsoft.com/sharepoint/dev/embedded/build/share-files-manage-permissions?WT.mc_id=MTC-blogD-202612)を参照してください。

### 共有リンク: ガバナンスされた配布

[共有リンク](https://learn.microsoft.com/graph/api/driveitem-createlink?view=graph-rest-1.0&tabs=http?WT.mc_id=MTC-blogD-202612)は、driveItem createLink エンドポイントで作成され、名前付きの権限ではなくリンクを通じてファイルまたはフォルダーへアクセスできます。最も便利な方法であり、ポリシーによる制限も最も厳しい方法です。利用可能なリンクの対象ユーザーは、アプリケーションに適用されている共有機能によって異なります。既定では利用テナントの SharePoint 共有設定または、利用テナントの SharePoint Embedded 管理者が設定したアプリケーションレベルの上書き設定が適用されます。

| 共有機能 | メールによる外部共有 (招待) | ゲスト リンク共有 |
|---|---|---|
| ExternalUserAndGuestSharing | 有効 | 有効 |
| ExternalUserSharingOnly | 有効 | 無効 |
| ExistingExternalUserSharingOnly | ディレクトリに既存のゲストのみ | 無効 |
| Disabled | 無効 | 無効 |

コンテンツを多数の社内利用者へすばやく配布する必要がある場合、たとえば最終レポートを閲覧専用で配布する場合、テナントのポリシーで意図するリンクの種類が許可されている場合は、共有リンクを使用します。リンクはアイテム上のアクセス許可であるため、同じアクセス許可 API で一覧表示および削除でき、共有アクティビティは統合監査ログに記録されます。

### 誰が共有できるか

[2 つの設定](https://learn.microsoft.com/sharepoint/dev/embedded/build/share-files-manage-permissions?WT.mc_id=MTC-blogD-202612)によって、特定のユーザーが招待またはリンクを作成できるかが決まります。

最初の設定は、ISV がコンテナー タイプに設定します。既定である open モデルでは、編集アクセス許可を持つコンテナー メンバーとゲストがファイルに新しいアクセス許可を追加できます。[isSharingRestricted](https://learn.microsoft.com/sharepoint/dev/embedded/build/create-container-type?WT.mc_id=MTC-blogD-202612#configure-container-type-behavior) を有効にした restrictive モデルでは、Owner と Manager だけが新しいアクセス許可を追加できます。規制対象コンテンツでは、ISV に restrictive モデルが有効かを確認し、現在のユーザーのロールで共有できない場合はアプリの UI で共有操作を非表示にします。

2 つ目の設定は利用テナントで行います。既定では、SharePoint Embedded アプリケーションの共有は利用テナントの共有設定に従います。テナントでゲスト共有を無効にすると、アプリはゲストをコンテナー ロールに追加したり、追加権限を付与したりできません。利用テナントの SharePoint Embedded 管理者は[アプリケーションごとに上書き](https://learn.microsoft.com/sharepoint/dev/embedded/reference/powershell?WT.mc_id=MTC-blogD-202612)できます。

```powershell
Set-SPOApplication -OwningApplicationId <id> -OverrideTenantSharingCapability $true -SharingCapability Disabled
```

上書きは両方向で機能します。SharePoint の広範な設定に関係なく、特定のアプリケーションを社内共有だけに制限できます。また、SharePoint やほかのすべてのアプリケーションを制限したまま、スコープの狭い 1 つのアプリケーションでゲスト コラボレーションを許可できます。SharePoint Embedded アプリにゲスト招待するには、Microsoft Entra B2B 統合を有効にする必要があります。

![WhoIsAllowedToShare image](WhoIsAllowedToShare.webp)

*図 2: ISV の共有モデルとテナントの共有機能の両方で共有が許可される必要がある*

詳細については、[ファイルの共有とアクセス許可の管理](https://learn.microsoft.com/sharepoint/dev/embedded/build/share-files-manage-permissions?WT.mc_id=MTC-blogD-202612)を参照してください。

### 適切な方法を選ぶ

| 使用例 | 推奨される方法 | 理由 |
|---|---|---|
| 数か月にわたって協力する社内プロジェクト チーム | Microsoft 365 グループ経由のコンテナー権限 | ID ライフサイクルにメンバーシップが連動し、アクセスを一か所で確認できる |
| 社外弁護士を関与させる法務案件 | 案件ごとに 1コンテナー、社外弁護士をゲスト Writer として追加 | コンテナーが境界となり、弁護士のアクセスをこの案件に限定できる |
| クライアント文書を収集する監査・税務会社 | クライアント案件ごとに 1コンテナー、クライアント担当者をそのコンテナーの Writer に設定 | 各クライアントの証拠を専用コンテナーに分離できる |
| 社外の専門家が 1 つの契約を確認 | そのファイルに read または write の招待 | 名前付きサインイン済みユーザーに 1 アイテムだけを公開し、コンテナーへの露出を避ける |
| 多数の社内利用者へ閲覧専用で最終レポートを共有 | テナント ポリシーで許可される場合は組織スコープの view リンク | コンテナー メンバーシップを変更せずに迅速に配布できる |
| オンボーディング時にアップロードされる身分証明書 | 応募者ごとのコンテナー、restrictive モード、共有機能 Disabled | 機密性が高く、Owner と Manager がアクセスを制御し、Reader と Writer は転送共有を制限される |
| 公開サイトから送信される請求や申請 | リクエスト検証後、アプリ専用バックエンドがコンテナーへ書き込む、ユーザー メンバーシップなし | 提出者には常設のアクセスを持たせず、バックエンド資格情報はサーバー側に保持できる |
| 取締役会または役員向け資料 | Reader グループのコンテナー、コンテナーに秘密度ラベルとダウンロード ブロックを設定 | コンテナー レベルで閲覧専用、ラベル付き、ダウンロード ブロック |

詳細については、[ファイルの共有とアクセス許可の管理](https://learn.microsoft.com/sharepoint/dev/embedded/build/share-files-manage-permissions?WT.mc_id=MTC-blogD-202612)、[コンテナー権限について](https://learn.microsoft.com/sharepoint/dev/embedded/build/configure-authentication-authorization?WT.mc_id=MTC-blogD-202612#understand-container-permissions)を参照してください。

### 利用テナントが保持するガバナンス制御

SharePoint Embedded のコンテンツは利用テナントに保存されるため、既存の[SharePoint セキュリティおよびコンプライアンス制御](https://learn.microsoft.com/sharepoint/dev/embedded/plan/security-compliance-governance?WT.mc_id=MTC-blogD-202612)が適用されます。ただし、ISV のアプリは、保持ラベルの適用、業務上の理由が必要な DLP オーバーライド、ポリシー ヒントなど、利用者との対話で制御を表示する必要があります。SharePoint Embedded は API のみであり、組み込み UI がないためです。

| 制御 | SharePoint Embeddedへの適用 |
|---|---|
| 統合監査ログ | ユーザーと管理者の操作を捕捉および保持し、イベントに ContainerInstanceId と ContainerTypeId を含めてフィルター可能 |
| eDiscovery | 検索、保留、エクスポート。「すべての SharePoint サイト」にはコンテナーが含まれ、特定のコンテナー URL を対象にできる |
| 保持と保留 | すべての SharePoint サイト向けポリシーがすべてのコンテナーを対象にし、コンテナー URL に選択ポリシーを適用できる |
| データ損失防止 | すべてのサイトまたは特定のコンテナーに適用し、アプリが必要な利用者との対話を提供する |
| 秘密度ラベル | Set-SPOContainerでコンテナーに設定し、条件付きアクセスやゲスト共有などコンテナー設定を制御する。既存ファイルのラベルは変更しない |
| ダウンロード ブロック | Set-SPOContainer -BlockDownloadPolicy。SharePoint Advanced Management ライセンスが必要 |
| 条件付きアクセス | コンテナーごとに AllowFullAccess、AllowLimitedAccess、BlockAccess を設定 |
| 情報バリア | ベータ版の fileStorageContainer リソースで公開。まだ本番利用は想定されていない |
| 共有機能 |既定ではテナント設定に従い、Set-SPOApplicationでアプリごとに上書き可能 |

管理者は 2 つの管理画面を使用します。SharePoint 管理センター (SharePoint Embedded、Apps、Active containers)では、インストール済みアプリ、発行元、課金状態、コンテナー詳細、メンバーシップ、ラベル、ストレージを確認し、アーカイブ、復元、消去を実行できます。SharePoint Online Management Shellでは、繰り返し可能なインベントリとポリシー作業を実行でき、Purview ポリシーに必要なコンテナー URL を検出するために、Get-SPOApplication と Get-SPOContainer -OwningApplicationId から始めます。

責任は明確に分かれています。

| 領域 | アプリ所有者 (ISV) | 利用テナント管理者 |
|---|---|---|
| ファイルの利用体験 | アプリ UI を提供 | ポリシーの要件を確認 |
| コンテナー検出 | 適切な場所で ID を公開 | PowerShell と管理ツールを使用 |
| Purview ポリシー | ポリシーによる利用者操作を処理 | 監査、eDiscovery、DLP、保持、ラベルを構成 |
| アクセス モデル | 最小権限を要求 | 同意を付与し、テナント設定を管理 |
| コンプライアンス証拠 | アプリのコンテキストと監査可能性を保持 | 統合監査ログと Purview tools を使用 |

詳細については、[セキュリティ、コンプライアンス、ガバナンスの計画](https://learn.microsoft.com/sharepoint/dev/embedded/plan/security-compliance-governance?WT.mc_id=MTC-blogD-202612)、[セキュリティとコンプライアンス制御の適用](https://learn.microsoft.com/sharepoint/dev/embedded/admin/apply-security-compliance-controls?WT.mc_id=MTC-blogD-202612)、[SharePoint 管理センターでコンテナーを管理](https://learn.microsoft.com/sharepoint/dev/embedded/admin/manage-containers-sharepoint-admin-center?WT.mc_id=MTC-blogD-202612)を参照してください。

### Copilot に関する注意事項

Microsoft Copilotで SharePoint Embedded コンテンツを使用する場合、Copilot の結果は、認証されたユーザーが既存の Microsoft 365 アクセス制御を通じてすでに参照できるコンテンツに基づいて絞り込まれます。そのため、上記のアクセス許可設計は AI のグラウンディング境界でもあります。Copilot はコンテナー メンバーシップと共有の判断を継承します。

詳細については、[Microsoft 365 Copilot とエージェント体験の追加](https://learn.microsoft.com/sharepoint/dev/embedded/build/agent-experiences?WT.mc_id=MTC-blogD-202612)を参照してください。

## CISO が問う質問と回答

| 質問 | 回答 |
|---|---|
| データはどこに保存されますか。 | Microsoft 365 テナント境界内のコンテナーに保存され、テナントのポリシーと管理者によって管理されます。 |
| ISV のスタッフはコンテンツを参照できますか。 | ゲストとして追加しない限り参照できません。ISV のアプリケーションは、同意したアクセス許可と登録で付与された権限の範囲内で操作できます。 |
| ISV の別の顧客がコンテンツにアクセスできますか。 | アクセス経路はありません。顧客ごとに同意、サービス プリンシパル、登録、コンテナーが分離され、トークンはテナントごとに発行されます。 |
| 何に承認していますか。 | 所有アプリのサービス プリンシパルと要求する Graph アクセス許可、その後に委任およびアプリ専用権限、ゲスト アプリを設定するコンテナー タイプ登録です。 |
| MFA と条件付きアクセスは適用されますか。 | 適用されます。ユーザーは Microsoft Entra ID を通じて認証し、コンテナー レベルの条件付きアクセス設定を利用できます。 |
| このアプリだけ外部共有をブロックできますか。 | はい。Set-SPOApplicationと共有機能の上書きを使用し、SharePoint の広範な設定とは別に制御できます。 |
| アプリが何を実行しているか確認できますか。 | ContainerTypeId と ContainerInstanceIdでフィルターする統合監査ログ、および SharePoint 管理センターのコンテナー インベントリを使用できます。 |
| 法的保留と保持を適用できますか。 | はい。Purview eDiscovery と保持はテナント全体またはコンテナー URL ごとにコンテナーを対象にできます。 |
| アクセスを取り消す方法は。 | コンテナー タイプ登録を削除し、エンタープライズ アプリを無効化または削除し、コンテナーを直接管理します。保持ポリシーは引き続き適用されます。 |
| 誰が課金を確認しますか。 | pass-through 課金では利用テナントの Azure Cost Management、standard 課金では ISV が確認します。 |

詳細については、[認証とアクセス許可の計画](https://learn.microsoft.com/sharepoint/dev/embedded/plan/authentication-permissions?WT.mc_id=MTC-blogD-202612)、[認証と承認の構成](https://learn.microsoft.com/sharepoint/dev/embedded/build/configure-authentication-authorization?WT.mc_id=MTC-blogD-202612)、[Set-SPOApplication Permission](https://learn.microsoft.com/powershell/module/microsoft.online.sharepoint.powershell/set-spoapplicationpermission?view=sharepoint-ps)を参照してください。

## 次に確認すること

SharePoint Embedded を使用すると、ISV はコンテンツを Microsoft 365 テナント内に保持したまま文書操作を提供でき、管理者はアプリがアクセスできる範囲を決定できます。コンテナー タイプは ISV に安定した不変の契約を提供します。同意と登録により、管理者がテナント内の共有境界を決定できます。

**次のステップ:** ISV アプリを確認し、コンテナーのロール、招待、共有リンクのどれを使用するかを決定し、共有設定と Purview ポリシーを確認します。[SharePoint Embedded](https://aka.ms/spe?WT.mc_id=MTC-blogD-202612)の詳細を参照してください。

SharePoint Embedded が初めての方は、2 月 3 日午前 10 時 (太平洋時間) の Reactor イベントのライブ配信「[_Build enterprise-ready, AI-powered, collaborative apps with SharePoint Embedded_](https://developer.microsoft.com/en-us/reactor/events/27736/)」に参加してください。[ドキュメント ハブ](https://learn.microsoft.com/sharepoint/dev/embedded/overview?WT.mc_id=MTC-blogB-202610)でも、開発開始前に必要なアーキテクチャ、アプリ モデル、コンテナー タイプ、課金、認証、セキュリティ、ガバナンスのガイダンスを確認できます。

***公開に関する注記:** プレビューとして識別された機能は変更される可能性があります。本番環境に展開する前に、最新の Microsoft Learn のドキュメント、ライセンス、制限、リージョンの提供状況を確認してください。*
