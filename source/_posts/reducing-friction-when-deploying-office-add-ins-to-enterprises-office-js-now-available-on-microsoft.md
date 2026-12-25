---
title: "企業向け Office Add-in の展開を簡素化する: Office.js が .microsoft で利用可能に"
date: 2026-12-25 11:18
tags:
  - Office Development
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "1.0.0"
  source_url: https://devblogs.microsoft.com/microsoft365dev/reducing-friction-when-deploying-office-add-ins-to-enterprises-office-js-now-available-on-microsoft/
---
※ この記事は、[Reducing friction when deploying Office Add-ins to enterprises: Office.js now available on .microsoft](https://devblogs.microsoft.com/microsoft365dev/reducing-friction-when-deploying-office-add-ins-to-enterprises-office-js-now-available-on-microsoft/) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

企業の利用者向けに Office Add-in を展開する際、IT 管理者との間で許可する URL に関する長い調整が必要になる場合があります。[Microsoft 365 Unified Domains](https://learn.microsoft.com/microsoft-365/enterprise/urls-and-ip-address-ranges?view=o365-worldwide#microsoft-365-unified-domains)は、信頼されるドメインをより少ないセットにまとめることで、許可リストの管理を簡素化することを目指しています。この取り組みの一環として、Office.js ライブラリ向けの新しい CDN エンドポイントを作成しました。

https://officeapis.public.onecdn.static.microsoft/1/office.js

[Microsoft 365 のネットワーク ガイダンス](https://learn.microsoft.com/microsoft-365/enterprise/urls-and-ip-address-ranges?view=o365-worldwide)に従っている管理者は、新しい Office.js エンドポイントに対して追加の許可リスト変更は原則不要です。`*.static.microsoft` はすでに含まれているためです。

できるだけ早く、開発者がこの新しいエンドポイントを使用してアドインをテストし、検証することを推奨します。Microsoft Marketplace に新しいアドインを提出する場合、Office.js の新しい URL を必須とするようにします。既存のアドインを更新する場合は、現時点では現在の Office.js URL を引き続き使用できます。2027 年 5 月以降、既存アドインの更新にも新しい URL が必要になる予定です。ソブリン クラウド環境向けのエンドポイントの更新については、別途案内します。それまでの間は、現在のドキュメントに記載されたエンドポイントを引き続き使用してください。

## 新しいエンドポイントで変更されること

新しいエンドポイントは、既存のエンドポイントと同じ Office.js API を提供し、さらにセキュリティで保護された既定値を有効にします。開発者は次の違いを考慮する必要があります。

- **Microsoft Ajax は自動で読み込まれなくなります:** アドインが Office.js から以前提供されていた Microsoft Ajax グローバルに依存している場合は、ライブラリの独自コピーを含めて読み込むか、依存関係を削除してください。
- **ExecuteFunction ハンドラーを登録する必要があります:** ExecuteFunction コマンドを使用するアドインでは、`Office.actions.associate(...)` を通じてハンドラーを登録する必要があります。この[以前発表されたセキュリティ要件](https://devblogs.microsoft.com/microsoft365dev/announcing-changes-to-office-add-ins-executefunction-commands/)は、新しいエンドポイントでは既定で適用されます。
- **Trusted Types 保護が既定で有効になります:** Office.js は動的に読み込むスクリプトに Trusted Types ポリシーを使用します。ほとんどのアドインでは変更は必要ありませんが、厳格な Trusted Types またはコンテンツ セキュリティ ポリシー構成を使用するアドインは、新しいエンドポイントを慎重にテストする必要があります。

## アドインを準備する方法

1. アドイン ページの `<head>` にある従来の Office.js 参照を置き換えます。

`<script src="https://appsforoffice.microsoft.com/lib/1/hosted/office.js" type="text/javascript"></script>`

を新しいリリース エンドポイントで置き換えます。

`<script src="https://officeapis.public.onecdn.static.microsoft/1/office.js" type="text/javascript"></script>`

2. アドインが Office.js の Microsoft Ajax 提供に依存しているかを確認します。依存している場合は、その依存関係を削除するか、必要なライブラリを明示的に含めて管理してください。
3. すべての `ExecuteFunction` コマンド ハンドラーが `Office.actions.associate(...)` を使用して登録されていることを確認します。
4. アドインまたは組織で制限的な CSP、Trusted Types、またはネットワーク許可リストを使用している場合、新しい Office.js エンドポイントが許可されていることを確認します。
5. サポート対象の Office アプリケーションと環境で、アクティブ化、コマンド、ダイアログ、その他の主要なシナリオを含めてアドインをテストしてください。

## 詳細

- [Office JavaScript API ライブラリの参照](https://learn.microsoft.com/office/dev/add-ins/develop/referencing-the-javascript-api-for-office-library-from-its-cdn)
- [Microsoft 365 Unified Domains](https://learn.microsoft.com/microsoft-365/enterprise/cloud-microsoft-domain?view=o365-worldwide)
- [Microsoft 365 URLs and IP address ranges](https://learn.microsoft.com/microsoft-365/enterprise/urls-and-ip-address-ranges?view=o365-worldwide)
- [ExecuteFunction コマンド登録ガイダンス](https://devblogs.microsoft.com/microsoft365dev/announcing-changes-to-office-add-ins-executefunction-commands/)
