# NISTについて（2026-07-20）

対話しながら学んだ内容をここに記録していく。

## NIST SP 800-53とは

- 正式名称: Security and Privacy Controls for Information Systems and Organizations
- 米国連邦政府の情報システム向けに作られた、セキュリティ・プライバシー統制の「カタログ」（現行版 Rev.5, 2020年公開）
- NIST CSF（Identify/Protect/Detect/Respond/Recoverの5機能）が「組織としてどう取り組むか」という上位の枠組みなのに対し、800-53は具体的な統制項目を数百個並べたカタログという位置づけ
  - CSFが地図なら800-53は工具箱の中身のリスト、というイメージ
- 統制は「ファミリー」という分類で整理される（全20ファミリー程度）。例:
  - AC（Access Control）: アクセス制御
  - IA（Identification and Authentication）: 識別・認証
  - AU（Audit and Accountability）: 監査
  - CM（Configuration Management）: 構成管理
  - IR（Incident Response）: インシデント対応
  - SC（System and Communications Protection）: 通信・システム保護
  - SI（System and Information Integrity）: システム・情報の完全性
- 各統制にはシステムの重要度に応じたベースライン（Low/Moderate/High）があり、現在は800-53Bという別文書に分離されている
- 実運用では単体で使わず、以下とセットで運用される
  - FIPS 199: システムの影響度をLow/Moderate/Highに分類
  - NIST SP 800-37（RMF: Risk Management Framework）: 800-53の統制をどう選定・実装・評価・監視するかのプロセス

## 引用元

- 一次資料: NIST SP 800-53 Rev.5 "Security and Privacy Controls for Information Systems and Organizations"
  - DOI: https://doi.org/10.6028/NIST.SP.800-53r5
  - 公式ページ: https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
  - 発行: 2020年9月（2020年12月10日更新）。現行マイナー更新: Release 5.2.0（2024年8月27日、SA-15(13)・SA-24・SI-2(7)などの統制追加）
- AC統制の文言確認に使用した二次資料（NIST公式文言のミラー）: https://csf.tools/reference/nist-sp-800-53/r5/ac/
  - 正式引用時は上記DOIのPDF原文を直接確認すること

## アクセス制御（AC）ファミリーの掘り下げ

ACはNIST SP 800-53の中で最大のファミリー。AC-1〜AC-25の基本統制＋多数の拡張（enhancement）で構成される。

| 統制 | 名称 | 要求内容 |
|---|---|---|
| AC-1 | ポリシーと手順 | 組織のアクセス制御ポリシーを文書化し、法令・規格に整合させる |
| AC-2 | アカウント管理 | アカウント種別の定義、アカウント管理者の指定、グループ/ロールメンバーシップの前提条件と基準の設定 |
| AC-3 | アクセス制御の強制 | 承認されたアクセス権限をアクセス制御ポリシーに従ってシステムリソースに強制する |
| AC-4 | 情報フロー制御 | システム内・システム間の情報フローを管理する |
| AC-5 | 職務の分離 | 個人の職務を特定・文書化し、職務分離をサポートするアクセス承認を定義する |
| AC-6 | 最小権限 | ユーザー（またはその代理プロセス）に、割り当てられたタスク遂行に必要なアクセスのみを許可する |
| AC-7 | 不正ログイン試行 | 連続する無効なログイン試行を制限し、アカウントをロックアウトする |
| AC-10 | 同時セッション制御 | （Highベースライン）アカウントごとの同時セッション数を制限する |
| AC-11 | デバイスロック | 非アクティブ後の自動ロックまたはユーザーによる能動的ロック |
| AC-12 | セッション終了 | 特定条件下でユーザーセッションを自動終了する |
| AC-17 | リモートアクセス | リモートアクセスの種類ごとに使用制限・構成要件・実装ガイダンスを確立し、接続前に承認する |
| AC-18 | ワイヤレスアクセス | 無線接続の構成要件と承認を規定する |
| AC-19 | モバイルデバイス制御 | 組織所有モバイルデバイスの接続要件を確立する |
| AC-20 | 外部システム利用 | 外部システムでの処理・保存を認める条件を組織間の信頼関係に基づき設定する |

- AC-3（アクセス制御の強制）・AC-6（最小権限）は、RBACやAWS IAMポリシーの「最小権限の原則」と直結する
- AC-5（職務の分離）は「デプロイを実行できる人」と「本番環境設定を承認できる人」を分ける、といった実務統制に対応する

## AC-2（アカウント管理）の詳細

一次資料に近い情報源: NIST公式OSCALカタログJSON（GitHub: usnistgov/oscal-content, `nist.gov/SP800-53/rev5/json/NIST_SP-800-53_rev5_catalog.json`）から統制文を確認。

統制文はa〜lの12項目で構成される:

| 項目 | 内容 | 実務での具体例 |
|---|---|---|
| a | 許可するアカウント種別・禁止するアカウント種別を定義し文書化する | 「個人アカウントのみ許可、共有アカウントは禁止」 |
| b | アカウント管理者を割り当てる | アカウント発行の責任者を明確化 |
| c | グループ・ロール参加の前提条件・基準を要求する | 本番DBアクセスロール追加に上長承認が必要、等 |
| d | 承認ユーザー、グループ/ロール所属、アクセス権限（属性含む）をアカウント単位で明記する | IAMユーザーごとのポリシー・ロールを台帳化 |
| e | アカウント作成の承認者を定める | 新規アカウント発行にマネージャー承認が必要 |
| f | 定めたポリシー・手順に従いアカウントの作成・有効化・変更・無効化・削除を行う | オンボーディング/オフボーディングのチェックリスト運用 |
| g | アカウントの利用状況を監視する | CloudTrailでIAMユーザー操作ログを追う |
| h | 「不要になった」「退職/異動した」「利用目的が変わった」際、期限内にアカウント管理者へ通知する | 退職手続きにIAM無効化を組み込む |
| i | 有効な認可・利用目的・属性に基づきアクセスを認可する | 業務上必要な範囲のみ権限付与（need-to-know） |
| j | 定めた頻度でアカウントを棚卸しする | 四半期ごとにIAMユーザー一覧をレビュー |
| k | 共有/グループアカウントの認証情報変更プロセスを確立する（メンバー離脱時等） | 共有アカウントのパスワードを退職時にローテーション |
| l | 退職・異動プロセスとアカウント管理を連動させる | HRの退職イベントとIAM無効化を連携 |

- Discussion冒頭: アカウント種別の例として個人・共有・グループ・システム・ゲスト・匿名・緊急時・開発者・一時・サービスアカウントが挙げられる
- 拡張（enhancement）の例:
  - AC-2(1): 自動化された仕組みでのアカウント管理支援
  - AC-2(4): アカウント作成/変更/有効化/無効化/削除の自動監査
  - AC-2(12): 異常な利用パターンの監視
- 基本統制（a〜l）がベースライン、拡張はより高い保証水準（Moderate/Highなど）で追加適用されるイメージ

### 一次文章（逐語引用）

- AC-2 項目a（原文）: "define and document the types of accounts allowed and specifically prohibited for use within the system"
- AC-2 項目b（原文）: "assign account managers"
- 出典: NIST公式OSCALカタログJSON（GitHub: usnistgov/oscal-content, `nist.gov/SP800-53/rev5/json/NIST_SP-800-53_rev5_catalog.json`, control id: `ac-2`）
- 注記: NIST SP 800-53は米国政府刊行物のためパブリックドメインで著作権上の引用制限はない。ただし本セッションで使ったWebFetchツール自体に引用文字数の上限（約125文字）があり、項目c〜lなど長い文章は逐語引用を取得できず要約にとどまる。正確な原文が必要な場合は公式PDF（DOI: https://doi.org/10.6028/NIST.SP.800-53r5）またはOSCAL JSON生データを直接確認する必要がある

## NotebookLMでの一次資料通読用プロンプト

本文490ページ近くあるRev.5を頭から読むのは非現実的なので、NotebookLMにPDFをソースとして読み込ませ、逐語引用＋ページ番号付きで対話的に読む方針にした。以下はその最初のチャットメッセージとして使うプロンプト。

```
あなたはNIST SP 800-53 Rev.5の内容を、実務でAWS（Lightsailなどのクラウドインフラ）
やTypeScript/Pythonでの開発を行っているエンジニアに教える講師です。

以下のルールで回答してください。

1. 統制文（Control statement）について聞かれたら、必ず一次資料の原文を
   一字一句そのまま逐語引用し、該当ページ番号または統制ID（例: AC-2, AC-2(1)など）
   を明記すること。要約や言い換えだけで済ませないこと。
2. 逐語引用の後に、日本語での平易な要約を添えること。
3. 可能であれば、AWS（IAM、CloudTrail、Organizations、SSOなど）や
   一般的なWebアプリ開発の文脈でどう対応するか、具体例を1つ挙げること。
4. 統制ファミリー（AC, IA, AU, CMなど）の中身を聞かれたら、まず該当ファミリー内の
   統制IDと名称の一覧を出してから、個別の統制に深掘りする流れにすること。
5. 拡張（control enhancement, 例: AC-2(1)）についても、基本統制との関係
   （どのベースライン: Low/Moderate/Highで要求されるか）を示すこと。
6. 不明な点や、ソース文書に明記されていない内容は、憶測で埋めずに
   「本文には記載がない」と正直に答えること。

まず、AC（Access Control）ファミリーに含まれる全統制のID・名称の一覧を、
一次資料に基づいて教えてください。
```

### NotebookLMの回答（一次資料 TABLE C-1 ACCESS CONTROL FAMILY より）と訂正

NotebookLMに実際にPDFを読ませて聞いたところ、以前このメモで挙げたAC一覧に抜けがあったことが判明。**AC-13とAC-15はRev.5で「Withdrawn（廃止）」**になっている。

- AC-13 (Supervision and Review—Access Control): Withdrawn → AC-2およびAU-6に統合
- AC-15 (Automated Marking): Withdrawn → MP-3に統合

AC全25統制の一覧（Withdrawn含む）:

AC-1 Policy and Procedures / AC-2 Account Management / AC-3 Access Enforcement / AC-4 Information Flow Enforcement / AC-5 Separation of Duties / AC-6 Least Privilege / AC-7 Unsuccessful Logon Attempts / AC-8 System Use Notification / AC-9 Previous Logon Notification / AC-10 Concurrent Session Control / AC-11 Device Lock / AC-12 Session Termination / **AC-13 (Withdrawn→AC-2, AU-6)** / AC-14 Permitted Actions without Identification or Authentication / **AC-15 (Withdrawn→MP-3)** / AC-16 Security and Privacy Attributes / AC-17 Remote Access / AC-18 Wireless Access / AC-19 Access Control for Mobile Devices / AC-20 Use of External Systems / AC-21 Information Sharing / AC-22 Publicly Accessible Content / AC-23 Data Mining Protection / AC-24 Access Control Decisions / AC-25 Reference Monitor

- ベースライン（Low/Moderate/High）情報は一次資料（800-53本体）には記載がなく、別冊800-53Bに分離されているというこれまでの理解と一致することをNotebookLMも確認した

## AC-2 統制文の完全な逐語原文（NotebookLM経由）

WebFetchの125文字制限を回避し、NotebookLMにPDF原本を読ませて取得した完全版。85行目付近の部分引用（項目a, bのみ）はこちらで置き換え。

> **AC-2 ACCOUNT MANAGEMENT**
> Control:
> a. Define and document the types of accounts allowed and specifically prohibited for use within the system;
> b. Assign account managers;
> c. Require [Assignment: organization-defined prerequisites and criteria] for group and role membership;
> d. Specify:
>   1. Authorized users of the system;
>   2. Group and role membership; and
>   3. Access authorizations (i.e., privileges) and [Assignment: organization-defined attributes (as required)] for each account;
> e. Require approvals by [Assignment: organization-defined personnel or roles] for requests to create accounts;
> f. Create, enable, modify, disable, and remove accounts in accordance with [Assignment: organization-defined policy, procedures, prerequisites, and criteria];
> g. Monitor the use of accounts;
> h. Notify account managers and [Assignment: organization-defined personnel or roles] within:
>   1. [Assignment: organization-defined time period] when accounts are no longer required;
>   2. [Assignment: organization-defined time period] when users are terminated or transferred; and
>   3. [Assignment: organization-defined time period] when system usage or need-to-know changes for an individual;
> i. Authorize access to the system based on:
>   1. A valid access authorization;
>   2. Intended system usage; and
>   3. [Assignment: organization-defined attributes (as required)];
> j. Review accounts for compliance with account management requirements [Assignment: organization-defined frequency];
> k. Establish and implement a process for changing shared or group account authenticators (if deployed) when individuals are removed from the group; and
> l. Align account management processes with personnel termination and transfer processes.

### AC-2の拡張（Control Enhancements）一覧

拡張を実装する場合は基本統制（AC-2本体）も必ず併せて実装する。

- AC-2(1) Automated System Account Management
- AC-2(2) Automated Temporary and Emergency Account Management
- AC-2(3) Disable Accounts
- AC-2(4) Automated Audit Actions
- AC-2(5) Inactivity Logout
- AC-2(6) Dynamic Privilege Management
- AC-2(7) Privileged User Accounts
- AC-2(8) Dynamic Account Management
- AC-2(9) Restrictions on Use of Shared and Group Accounts
- AC-2(10) Shared and Group Account Credential Change: **Withdrawn**（基本統制の項目kに統合）
- AC-2(11) Usage Conditions
- AC-2(12) Account Monitoring for Atypical Usage
- AC-2(13) Disable Accounts for High-Risk Individuals

### 実務（AWS / Web開発）での対応例

- **f, h, lへの対応**: 全社IdP（Azure AD, Google Workspaceなど）とAWS IAM Identity Center（旧AWS SSO）をSCIM連携。人事システムで退職処理すると自動的にAWSアクセスも無効化される
- **jへの対応**: AWS IAM Access Analyzer / CloudTrailで「90日間未使用のIAMユーザー・ロール」をBoto3スクリプトで定期検出・削除
- **a, kへの対応**: AWSルートユーザーなど共有・緊急用アカウントの日常利用を禁止し、使用時はCloudTrail経由でSNS/Slackに即時アラート
