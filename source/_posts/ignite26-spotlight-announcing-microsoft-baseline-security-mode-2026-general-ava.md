---
title: "Microsoft Baseline security mode 2026 が一般提供へ: 新しい設定とプレビュー機能"
date: 2026-11-25 10:55
tags:
  - General
cover: cover.png
editorial:
  authors:
    - tyamauch1
  type: translation
  version: "1.0.0"
  source_url: https://techcommunity.microsoft.com/blog/microsoft_365blog/ignite%e2%80%9926-spotlight-announcing-microsoft-baseline-security-mode-2026-general-ava/4572694
---
※ この記事は、[Ignite’26 Spotlight: Announcing Microsoft Baseline security mode 2026 General Availability](https://techcommunity.microsoft.com/blog/microsoft_365blog/ignite%e2%80%9926-spotlight-announcing-microsoft-baseline-security-mode-2026-general-ava/4572694) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft 365 Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

**セキュリティは Microsoft の最優先事項です。**

[Secure Future Initiative (SFI)](https://www.microsoft.com/en-us/trust-center/security/secure-future-initiative) の取り組みを、お客様が使える推奨セキュリティ設定につなげるのが Microsoft Baseline security mode (BSM) です。Microsoft 365 管理センターから利用でき、既定のセキュリティ水準やテナントの保護状態の確認を支援します。

[Ignite 2025](https://aka.ms/BSM2025Blog) での初公開に続き、Microsoft Ignite 2026 では **BSM 2026 の一般提供**が発表されました。世界中のサポート対象の Microsoft 365 クラウド環境に段階的に展開されます。

**BSM は継続的に進化する基準です。**

BSM 2025 の Office、SharePoint、Teams、Exchange、Microsoft Entra に、BSM 2026 では Intune、Purview、Dynamics 365 が加わります。[Azure](https://aka.ms/AzureBSMLearn) と [Windows](https://aka.ms/WinSecurity26IgniteBlog_WindowsBaselineProtection) はプライベート プレビューです。

新しい **Applications** カテゴリが加わり、カテゴリは Applications、Authentication、Devices & Endpoints、Files の 4 つになりました。マクロや COM アドイン、ゲストの多要素認証、Intune の重要操作の承認、クラシック SharePoint ページなどに関する推奨設定も拡充されます。

## Microsoft 365 管理センターで BSM を有効にする

グローバル管理者として、**Microsoft 365 管理センター > 組織の設定 > セキュリティとプライバシー > Baseline security mode** を開きます。

![](enable-baseline-security-mode.png)

図 1. BSM の利用開始画面。既定のポリシーとレポートに関する同意の選択肢。

**BSM 2026 の新しい設定は 24 個です。** 各設定を個別に適用するか、**シミュレーション モード**でテナントへの影響を評価できます。段階的に設定を導入することで、管理者が制御を維持しながら、より安全な既定の構成に移行できます。

## Microsoft Baseline security mode 2026 の設定

### Applications

アプリの権限やデータへのアクセスを扱うカテゴリです。**16 個の設定が一般提供**されます。以下は主な設定であり、全一覧は [Microsoft Learn](https://aka.ms/BSM2025) を参照してください。

- **新しいアプリにアクセスできるテナントを指定する (Microsoft Entra)**: アプリのインスタンス化を許可するテナントを制御します。

![](allowed-tenants.png)

図 2. 新しいアプリにアクセスを許可するテナントの指定。

- **管理者の許可リストにない COM アドインをブロックする (Office)**。
- **外部ユーザーが会議に参加する前にロビーで待機することを必須にする (Teams)**。
- **ゲスト ユーザーへの eDiscovery ロールの付与を無効にする (Purview)**: [eDiscovery ロール](https://learn.microsoft.com/purview/edisc-permissions)は広い範囲のコンテンツ検索と結果のエクスポートを許可するため、外部ゲストがこのロールを持つことを既定でブロックします。
- **クラシック SharePoint ページの作成・編集をブロックする (SharePoint)**: 発行ページ、Wiki ページ、Web パーツ ページが対象です。既存の公開済みページは閲覧でき、削除されません。
- **Exchange App RBAC 権限なしでアクセスするアプリを報告する (Exchange)**: 権限レビューや、必要なメールボックスへのアクセスに限定するための検討を支援します。
- **高い権限を持つアプリ (HPA) のファイル・サイトへのアクセス範囲を限定する (SharePoint)**: OneDrive と SharePoint に対する組織全体への無制限のアクセスではなく、定義された範囲でのアクセスを要求します。

### Authentication

**一般提供される認証設定は 4 個です。**

- Microsoft 365 試用版テナントとのフェデレーションを許可しない (Teams)。
- 外部アプリによる事前認証済みトークンを使った OneDrive・SharePoint コンテンツへのアクセスをブロックする (SharePoint)。
- 継続的アクセス評価 (CAE) を有効にする (Dynamics 365)。
- ゲストと外部ユーザーに多要素認証 (MFA) を必須にする (Microsoft Entra)。

BSM 2025 の管理者向け MFA に続き、外部ユーザーにも対象を広げます。原文では外部ユーザーの MFA 必須化を強く推奨しています。

![](guest-mfa.png)

図 3. ゲストと外部ユーザー向けの MFA 設定。

### Devices & Endpoints

Intune によるデバイス保護の設定は次の 4 個です。

- 新しいデバイスの登録時に利用者へ通知する。
- デバイス コンプライアンス ポリシーを必須にする。
- 利用者が登録できるデバイス数を制限する。
- セキュリティ上重要な操作に 2 人目の管理者の承認を必須にする。

最後の設定は、権限のない変更や誤操作を防ぐため、重要な Intune の変更を別の管理者が承認する仕組みです。

![](intune-approval.png)

図 4. Intune のセキュリティ上重要な操作の承認と、レポート・設定のコントロール。

## Azure の BSM 設定 (プライベート プレビュー)

Azure Storage と Azure Key Vault の **7 個の設定**がプライベート プレビューで提供されます。

Storage では、安全な転送、匿名のパブリック アクセスの防止、最小 TLS バージョン、Shared Key 認証の禁止を扱います。Key Vault では、パブリック ネットワーク アクセスの制限、消去保護、論理的な削除を扱います。Azure Policy を基盤に、適用前の保護状態とワークロードへの影響を確認できます。

[Azure の設定の詳細](https://aka.ms/AzureBSMLearn) / [プレビューへの登録](https://aka.ms/M365BaselineSecurityModeEnroll)

![](azure-storage.jpg)

図 5. ストレージ アカウントのパブリック アクセス設定。

## Windows の BSM 設定 (プライベート プレビュー)

Windows では、**仮想化ベースのセキュリティ (VBS)、セキュア ブート、セキュリティ プロセッサの有効化**の 3 個がプライベート プレビューで提供されます。

それぞれ、セキュリティ上重要な処理の分離、起動時の悪意あるソフトウェアの読み込み防止、専用ハードウェアによる資格情報やキーなどの保護を支援します。

[Windows ベースライン保護の詳細](https://aka.ms/WinSecurity26IgniteBlog_WindowsBaselineProtection) / [プレビューへの登録](https://aka.ms/M365BaselineSecurityModeEnroll)

![](windows-secure-boot.jpg)

図 6. Windows のセキュア ブートの有効化。

## セキュリティ対策を支援する BSM の機能拡充 (プライベート プレビュー)

次の 4 機能がプライベート プレビューで提供されます。**対象のお客様は限定され、一般提供までに変更される可能性があります。**

- **対応すべき設定を中心にしたダッシュボード**。
- **ダウンロード可能なセキュリティ・コンプライアンス レポート**。
- **規制フレームワークとの対応付け**。ただし、**BSM は法律や規制フレームワークへの準拠を保証しません。コンプライアンス上の義務はお客様自身の責任です。**
- **Multi-Geo テナントの地理的な場所の情報**。

[プレビューへの登録](https://aka.ms/M365BaselineSecurityModeEnroll)

![](baseline-dashboard.gif)

図 7. 保護状態の概要、カテゴリ別の進捗、規制フレームワークの対応範囲を示すダッシュボード。

![](baseline-reports.png)

図 8. Executive、Admin、GRC のレポート選択肢と Executive レポートの例。

## ロードマップ: 新しい Microsoft 365 テナントの既定を BSM 2025 に

BSM 2025 は、今後、新しいすべての Microsoft 365 テナントの既定構成になります。既存の Microsoft 365 と Microsoft Entra のお客様には、BSM 2025 のすべての設定を有効にすることが強く推奨されています。

## オンプレミスの Baseline security mode

[2026 年 11 月初旬に発表された取り組み](https://techcommunity.microsoft.com/blog/microsoft-security-blog/new-investments-to-reduce-on-premises-security-risk/4570381)では、[サポート対象](https://learn.microsoft.com/lifecycle/products/)の Exchange Server、SharePoint Server、Skype for Business Server から、オンプレミスの Baseline Security Mode による製品の保護強化を進めます。

初期展開時から検証・テスト済みの安全な既定構成を使い、管理者の制御を維持しつつ、手動で設定・保守する項目の負担を減らすことを目指します。

## 利用を始める

BSM 2026 の展開後、グローバル管理者アカウントで Microsoft 365 管理ポータルにサインインし、[Baseline security mode の設定](https://admin.cloud.microsoft/?source=applauncher#/baselinesecuritymode)を開いてください。Microsoft 365 を初めて利用する場合は、[サブスクリプションの試用・購入方法](https://docs.microsoft.com/en-us/microsoft-365/commerce/try-or-buy-microsoft-365?view=o365-worldwide)を参照できます。

組み込みのダッシュボードとテレメトリで設定状況を把握でき、従来のリスクの低減とコンプライアンス・監査への備えを支援します。

**参考情報**

- [Microsoft Baseline security mode のドキュメント](https://aka.ms/BSM2025)
- [Microsoft Secure Future Initiative](https://www.microsoft.com/en-us/trust-center/security/secure-future-initiative)
- [Azure Baseline security mode](https://aka.ms/AzureBSMLearn)
- [Windows ベースライン保護の発表](https://aka.ms/WinSecurity26IgniteBlog_WindowsBaselineProtection)
- [Microsoft 社内での BSM 導入](https://aka.ms/msd-baselinesecuritymode)
- [FastTrack による支援](https://aka.ms/BSMFastTrack)
- [LTG1168: The foundation of Trusted AI: SharePoint security and resiliency](https://ignite.microsoft.com/en-US/sessions/1787856662729001EkCU-1791588249758001CzTF?source=sessions): 11 月 19 日 (木) 9:00-9:15、Moscone South、The Hub、Lightning Talk 2。
- [BRK211: Secure and Govern Microsoft Copilot and Cowork](https://ignite.microsoft.com/en-US/sessions/1787856605022001Ezdz-1791588286877001CISo?source=sessions): 11 月 19 日 (木) 11:30-12:15、Marriott Marquis、Lower B2、Yerba Buena Salon 9。
