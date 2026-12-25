---
title: "Microsoft Graph PowerShell のブラウザー サインインに対するセキュリティ変更"
date: 2026-12-25 12:08
tags:
  - General
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "1.0.0"
  source_url: https://devblogs.microsoft.com/microsoft365dev/upcoming-security-change-to-microsoft-graph-powershell-interactive-sign-in/
---
※ この記事は、[Upcoming security change to Microsoft Graph PowerShell interactive sign-in](https://devblogs.microsoft.com/microsoft365dev/upcoming-security-change-to-microsoft-graph-powershell-interactive-sign-in/) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

※ 訳者注: Microsoft Graph PowerShell SDK は、MIT ライセンスに基づくオープンソース ソフトウェアとして提供されています。サポート チームのサポート範囲に Microsoft Graph PowerShell SDK が含まれないため、お問い合わせいただいても回答できない場合があります。SDK 自体の問題や既知の不具合については、必要に応じて GitHub サイトでご確認いただくよう案内されています。

Microsoft は、既定の Microsoft Graph PowerShell アプリケーションにおけるブラウザー ベースの対話型サインインを強化しています。2027 年 2 月 23 日以降、localhost の URL クエリ文字列で承認コードを返せないよう制限するセキュアなブラウザー応答が必要になります。

ブラウザー ベースの対話型サインインを、Microsoft の既定アプリケーション経由で使用する場合は、Microsoft Graph PowerShell バージョン 2.36.0 以下を使用している方は、適用開始前にバージョン 2.37.0 以降へアップグレードしてください。アップグレードしない場合、サインインまたは再認証が失敗し、PowerShell が Microsoft Graph のアクセス トークンを取得できなくなります。

適用時刻は、2027 年 2 月 23 日午前 11 時 (太平洋標準時)、協定世界時では午後 7 時です。

## 必要な対応

インストールされている認証モジュールを確認します。

```powershell
Get-Module Microsoft.Graph.Authentication -ListAvailable |
    Sort-Object Version -Descending |
    Select-Object Name, Version, Path
```

最大バージョンが 2.37.0 より前の場合は、Microsoft Graph PowerShell モジュール全体を更新します。

```powershell
Update-Module Microsoft.Graph
```

更新後に PowerShell を閉じて再起動します。その後、ブラウザー ベースの対話型サインインと、組織で使用しているコマンドをテストします。

完全な手順、影響を受けるシナリオ、検証手順、トラブルシューティングについては、[Microsoft Graph PowerShell の認証ガイダンス](https://learn.microsoft.com/powershell/microsoftgraph/authentication-commands)を参照してください。

## 対象となるユーザー

この変更は、次の 3 つの条件をすべて満たすユーザーに影響します。

- Microsoft Graph PowerShell バージョン 2.36.0 以下を使用している
- ブラウザー ベースの対話型サインインを使用している
- Microsoft Graph PowerShell の既定アプリケーションを使用している

既定アプリケーションは、アプリケーション ID `14d82eec-204b-4c2f-b7e8-296a70dab67e` の **Microsoft Graph Command Line Tools**です。

ブラウザー ベースの対話型サインインは、macOS と Linuxで一般的に使用されます。ブローカー ベースのサインインを使用しない場合は、Windowsでも使用できます。

## 対象外の方法

次の認証方法と構成は、直接は影響を受けません。

- Windows ブローカー ベースのサインイン
- デバイス コード認証
- 証明書、クライアント シークレット、マネージド ID を使用するアプリ専用認証
- 利用者が所有するアプリケーション登録
- 呼び出し元が提供するアクセス トークン

## この変更を行う理由

従来のブラウザー ベースの対話型サインインでは、localhost の URL クエリ文字列から承認コードを返していました。更新後のフローでは、安全なフォーム POST 応答モード (form_post) を使用するため、コードが URL、ブラウザー履歴、URL ベースのログに公開されません。

この展開は、Microsoft Graph PowerShell バージョン 3や、将来の Windows PowerShell 5.x サポートの変更とは別です。Microsoft Graph PowerShell は廃止されません。

## 今すぐアップデート計画を立てる

適用を待って環境をテストしないでください。バージョン 2.37.0 以降へアップグレードし、PowerShell を再起動し、組織で使用するすべての OS と管理環境で代表的なスクリプトを検証してください。

更新情報と既知の問題については、[固定された GitHub Issue](https://github.com/microsoftgraph/msgraph-sdk-powershell/issues/3629)を確認してください。

Microsoft Graph PowerShell を初めて使用する場合は、[Microsoft Graph PowerShell リポジトリ](https://github.com/microsoftgraph/msgraph-sdk-powershell)で詳細と導入方法を確認できます。
