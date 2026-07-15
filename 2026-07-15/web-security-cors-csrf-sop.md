# Webセキュリティ: CSRF / CORS / Same-Origin Policyの関係整理（2026-07-15）

## テーマ
Same-Origin Policy（SOP）を軸に、CORSが「緩和」であって防御ではないこと、CSRFがなぜ別の脅威として残るのか、SameSite Cookieでの対策を含めて3者の関係を整理する。

## Same-Origin Policy（SOP）とは

- ブラウザの基本原則：「あるオリジンで読み込まれたスクリプトは、原則として別オリジンのリソースに自由にアクセスできない」
- オリジンの判定基準は **スキーム + ホスト + ポート** の3点のみ。**URLのパスは判定に影響しない**
  - 例: `https://example.com` と `http://example.com` → スキームが違う → 別オリジン
  - 例: `https://example.com` と `https://api.example.com` → ホストが違う → 別オリジン
  - 例: `https://example.com:443` と `https://example.com:8080` → ポートが違う → 別オリジン
- SOPが制限するのは主に「JavaScriptから他オリジンのレスポンス**内容を読み取ること**」
- `<img>` や `<form>` によるクロスオリジンへの**リクエスト送信自体**は、SOPでは止められていない（＝CSRFの伏線）

Q: オリジン判定にURLのパス部分は影響するか？ → A（自分の回答）: しないと思う → **正解**

## CORS（Cross-Origin Resource Sharing）とは

- CORSは「制限の**緩和**」であり、ブラウザ側の防御機構ではない
- サーバー側が `Access-Control-Allow-Origin` などのレスポンスヘッダーで「このオリジンからの読み取りを許可する」と能動的に許可を出す仕組み
- CORSが制御するのは「送信後のレスポンスをJSが読めるかどうか」であり、リクエスト送信の可否そのものではない（下記の「シンプルリクエスト」参照）

## CORSとCSRFの関係（誤解されやすいポイント）

CORSの設定を `Access-Control-Allow-Origin: *`（全オリジン許可）にすると、CSRF耐性はどうなるか？ → リクエストの**種類**によって答えが変わる。

- **① シンプルリクエスト**（`GET`、`Content-Type: application/x-www-form-urlencoded` などの通常フォームPOST）
  - ブラウザはCORS設定を確認せず、**リクエストをそのままサーバーに送信してしまう**
  - CORS設定値（`Access-Control-Allow-Origin` が何であれ）は攻撃の成否に**一切関係ない**
  - 攻撃者はレスポンスを読む必要がなく、「サーバー側で処理が実行されてしまう」こと自体が被害（古典的な `<form>` によるCSRF）
- **② プリフライトが必要なリクエスト**（`Content-Type: application/json`、独自ヘッダー付きなど）
  - ブラウザは本番リクエスト前に `OPTIONS` で確認を取り、サーバーが許可しなければ**本番リクエスト自体を送信しない**
  - 厳格なCORS設定が副次的にCSRFっぽい攻撃を防ぐ効果を持つ
  - `Access-Control-Allow-Origin: *` のように緩めると、この防波堤が外れて本番リクエストが通ってしまう

結論：JSON API限定では緩いCORSはCSRF耐性を「下げる」が、フォームベースの古典的CSRF（シンプルリクエスト）に対してCORS設定は**無関係**。「CORSを設定していればCSRFは防げる」は誤解。

Q: `Access-Control-Allow-Origin: *` にするとCSRF耐性は上がる/下がる/変わらない？ → A（自分の回答）: 下がると思う → **部分的に正解**（JSON API・プリフライト必須のリクエストでは正しいが、シンプルリクエストには当てはまらない、という条件付き）

## CSRF（Cross-Site Request Forgery）とは

- 本質：「ログイン済みユーザーのブラウザに、そのユーザーの意図しないリクエストを勝手に送らせる」攻撃
- 攻撃者のサイトに罠（自動送信される`<form>`や`<img>`）を仕掛け、被害者が踏むとブラウザが正規サイトへリクエストを送信
- ブラウザはそのサイト宛のCookieを自動的に付与するため、サーバー側は「本人からの正規リクエスト」と区別がつかない

### 対策①: CSRFトークン（Synchronizer Token Pattern）

- サーバーがセッションごとにランダムなトークンを発行し、フォームの隠しフィールド等に埋め込む
- リクエスト送信時にトークンも一緒に送らせ、サーバー側でセッションに紐づくトークンと一致するか検証
- 攻撃者のサイトはSOPにより正規ページのDOM（＝トークンの値）を読めないため、偽造リクエストにトークンを付けられない

### 対策②: SameSite Cookie属性

- Cookie発行時に `SameSite=Strict` / `Lax` / `None` を指定
  - `Strict`: 他サイトからの遷移・リクエストでは一切Cookieを送らない
  - `Lax`（多くのブラウザのデフォルト）: トップレベルのGETナビゲーション（リンククリック等）ではCookieを送るが、他サイトのフォームからのPOST等では送らない
  - `None`: 制限なし（`Secure`属性必須）

Q: `SameSite=Lax` が設定されたセッションCookieがある場合、攻撃者サイトの`<form method="POST" action="https://bank.example.com/transfer">`自動送信によるCSRFは成功するか？ → A（自分の回答）: しないと思う → **正解**（`Lax`はクロスサイトの`POST`にはCookieを付与しないため、セッションなし＝未ログイン扱いとなり攻撃は失敗する。`Lax`がCookieを送るのはトップレベルGETナビゲーションのみ）

## 実際のWebフレームワークでのCSRF対策実装パターン（Next.js / Express）

### ① SameSite Cookie（土台）

- Express + `express-session`: `session({ cookie: { sameSite: 'lax', secure: true, httpOnly: true } })`
- Next.js（`next-auth`等）のセッションCookieもデフォルトで`SameSite=Lax`
- ただし「トップレベルGETナビゲーション」は素通りするため、GETで状態変更するAPI設計だと防げない（別途要検討の課題として残る）

### ② トークンベース対策（Express）＝ダブルサブミットCookie方式

- 旧定番の`csurf`は**非推奨・メンテナンス終了**（内部の`cookie`パッケージの脆弱性対応停止のため）。現在は`csrf-csrf`等の後継パッケージが推奨
- 仕組み:
  1. サーバーがランダムなトークンを生成し、Cookieとして送る（**`httpOnly: false`にしてJSから読めるようにする**）
  2. クライアントはCookieの値をJSで読み取り、カスタムヘッダー（例: `X-CSRF-Token`）に載せて送信
  3. サーバーはCookieの値とヘッダーの値が一致するか検証するだけ（**サーバー側にトークン保存不要＝ステートレス**）
- 防げる理由: 攻撃者サイトはSOPによりクロスオリジンのCookieをJSで読み取れないため正しい値を送れない。かつカスタムヘッダー付きリクエストはCORSプリフライト対象になるため、厳格なCORS設定があればそもそも送信自体がブロックされる（CORSの話と接続）

### ③ Next.js特有の挙動

- **Server Actions**（App Router, Next.js 13.4+）: Next.jsが内部で`Origin`ヘッダーと`Host`ヘッダーを比較する仕組みを標準搭載 → **追加実装なしでCSRF対策済み**
- **従来のAPI Routes**（`app/api/*`・`pages/api/*`）: 組み込みのCSRF対策は**なし**。②のダブルサブミット方式を自前実装するか、`Origin`/`Referer`ヘッダー検証を挟むのが一般的

Q: ダブルサブミットCookie方式で、トークンを載せるCookieに`httpOnly: true`を付けると機能するか？ → A（自分の回答）: 機能しない、JSで読み込めなくなるから → **正解**（サーバー・クライアント双方がトークン値にアクセスできることが前提の方式であるため）

## CSRF対策まとめ（一次資料参照）

### 1. CSRFトークン（最も堅牢） — OWASP
- CSPRNGで生成
- **per-request**（リクエスト毎に新規発行）の方が**per-session**（セッション中固定）より安全（盗用時の悪用可能時間が短い）が、ブラウザの「戻る」で無効化されUX低下というトレードオフあり
- **トークンをCookieに載せてはいけない**：ブラウザが自動送信するため攻撃者も一緒に送れてしまい対策が無意味になる
- 送信は隠しフォームフィールド/POSTボディで。URLクエリ文字列は避ける（ログ・Refererヘッダーへの漏洩リスク）

### 2. SameSite Cookie — OWASPは`Strict`をデフォルト推奨
- 「`Strict`をデフォルトとし、必要な場合のみ`Lax`に下げる」戦略を推奨。`None`は避けるべき

### 3. Origin/Refererヘッダー検証 — PortSwigger
- リクエストの`Origin`/`Referer`がサーバー自身のドメインと一致するか検証する軽量な手法
- 弱点：ヘッダーが欠落するケースがあり、「ヘッダーが存在しない場合は許可してしまう」実装ミスが典型的な回避手口（PortSwigger Academyに実例あり）

### 4. Fetch Metadataヘッダー（`Sec-Fetch-Site`） — PortSwigger
- ブラウザが自動付与する比較的新しいヘッダー群で、リクエストがどの関係性のオリジンから来たかを示す
- Origin/Refererと違いブラウザ自身が付与し偽装が困難。「明らかなクロスサイトリクエストを弾く軽量かつ信頼性の高い手段」

### 5. 署名付きダブルサブミットCookie — OWASP
- 素朴なダブルサブミット方式には脆弱性があり得るため、**HMAC署名版**（サーバー秘密鍵＋セッションID＋ランダム値のハッシュ）を推奨
- Cookie名に`__Host-`プレフィックスを付けることも推奨（Cookieインジェクション対策）

### 重要な注意（OWASP）
> Cross-Site Scripting (XSS) can defeat all CSRF mitigation techniques

XSS脆弱性があれば上記どの対策もすべて無効化されうる。CSRF対策はXSS対策が健全であることが前提。

**参考文献:**
- [Cross-Site Request Forgery Prevention - OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [How to prevent CSRF vulnerabilities | Web Security Academy (PortSwigger)](https://portswigger.net/web-security/csrf/preventing)
- [What is CSRF (Cross-site request forgery)? | Web Security Academy (PortSwigger)](https://portswigger.net/web-security/csrf)
- [Cross-site request forgery (CSRF) - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF)

## 補足: Synchronizer Token Pattern vs Double Submit Cookie Pattern（トークンをCookieに載せる/載せないの整理）

「CSRFトークンをCookieに載せてはいけない」という上記OWASPの記述は、正確には**Synchronizer Token Pattern**（サーバーがセッションストアにトークン保管、クライアントにはフォームの隠しフィールド等で渡す方式）に対する警告。もし同じトークンをCookieにも入れ、「Cookieが存在する＝正規リクエスト」という検証をしてしまうと、Cookieは自動送信されるため攻撃者の偽造リクエストにも勝手に付いてしまい対策が無意味になる。

一方**Double Submit Cookie Pattern**（`X-CSRF-Token`方式）は意図的にトークンをCookieに入れるが、検証は「Cookieの**存在**」ではなく「**Cookie値とヘッダー値の一致**」を見る。`document.cookie`はそのCookieを発行したオリジンの文書からしか読めない（CORS/SOPとは別の、Cookieストレージ自体のオリジン分離ルール）ため、攻撃者は一致するヘッダー値を組み立てられない。これが矛盾なく両立する理由。

### `httpOnly`属性はCSRFを防がない（軸の違い）

`httpOnly`はCSRF対策として機能しない。理由は防御対象の軸が異なるため：

- **軸①: JSがCookie値を「読める」か** → `httpOnly`が制御。防ぐのはXSSによる**窃取（値を盗んで攻撃者サーバーに送信される）**
- **軸②: ブラウザがCookieを「送る」か** → `Domain`/`Path`/`SameSite`が制御。`httpOnly`の有無に関係なく、ブラウザはリクエスト先ドメインに一致するCookieを自動添付する（JS非関与のネットワーク層の挙動）。CSRFはこの**自動送信**を悪用する攻撃であり、攻撃者はCookie値を知る必要すらない

「Cookieが存在する＝正規リクエスト」という素朴な検証は、`httpOnly`を付けていても無力（攻撃者は値を盗まなくても、被害者のブラウザに正規サイト宛リクエストを送らせるだけでブラウザが自動的に正しいCookieを添付してしまうため）。`httpOnly`はXSS盗聴対策、CSRF自動送信対策ではない、という脅威モデルの違いが本質。

**参考文献:**
- [Why CSRF token cookies don't need to be httpOnly | Josh Karamuth](https://joshkaramuth.com/blog/csrf-token-cookies-dont-need-httponly/)

## 補足2: 同期トークン方式でCookie値を検証すれば十分では？（なぜダメか）

Q: 同期トークン方式でも、Cookieの値をサーバー保存値と照合しさえすれば問題ないのでは？

A: 成立しない。CSRFトークン検証が本来証明したいのは「このリクエストは正規ページが意図的に送信したものである」ことであり、「有効なセッションを持つブラウザからのリクエストである」ことではない（後者はセッションCookie自体が既に証明しており、CSRFはまさに有効なセッションを持つブラウザに勝手にリクエストを送らせる攻撃なので無意味）。

もしトークンをCookieとして渡し、「Cookie値とセッション保存値が一致するか」で検証すると、攻撃者の偽造リクエストにもブラウザが（宛先ドメイン一致だけを見て）本物のCookieを自動添付してしまうため、比較する2つの値が両方とも本物になり検証を通過してしまう。

**Double Submitとの違い**: 比較対象の2値が両方とも自動送信される経路（Cookie）から来ているか、片方だけ手動（同一オリジンJSでしか実行できない`document.cookie`読み取り＋ヘッダー付与）な経路から来ているか、という具体的な差。ヘッダー側は自動送信されないため攻撃者は再現できない。

### ただし上記シナリオは`SameSite=None`（または未設定）前提だった点の訂正

`SameSite=Strict`/`Lax`が正しく設定されたCookieであれば、クロスサイトPOSTではそもそもCookieが送信されないため、上記の「Cookie自動添付」シナリオは緩和される。しかしSameSiteだけでは防げないケースが残るため、CSRFトークンは「SameSiteがあっても不要にならない」防御として推奨され続けている（OWASPも主防御はトークン、SameSiteは多層防御の一つと位置づけ）：

1. **同一サイト内の別サブドメインからの攻撃**：SameSiteの判定基準は「eTLD+1（登録可能ドメイン）」単位。`evil.bank.example.com`のような同じ`example.com`配下の別サブドメイン（乗っ取りやXSS経由）からのリクエストは「同一サイト」とみなされ、`Strict`でもCookieが送られる
2. **GETで状態変更するAPI**：`Lax`はトップレベルGETナビゲーションではCookieを送るため、設計ミスでGETに状態変更処理を持たせているAPIは`Lax`では守れない
3. **`SameSite=None`が必要な正当なケース**：サードパーティ埋め込みやOAuthフロー等、意図的にクロスサイトでCookieを送る必要がある場面では`None`を使わざるを得ず、その場合SameSiteによる保護は最初からない

## 補足3: `SameSite=None`が必要な場合、Double Submitではなくボディパラメータ方式（Synchronizer）に切り替える必要があるか？ → No

Q: `SameSite=None`が正当な場合は、`X-CSRF`のようなDouble Submitでなくトークンをボディパラメータ等で送るSynchronizer方式が必要になるのでは？

A: 成立しない。Double Submit方式の安全性は「攻撃者がCookie値をクロスオリジンで読み取れない」という**Same-Origin Policyそのもの**に依存しており、「Cookieがクロスサイトで送られるか否か」（＝SameSiteが制御する範囲）とは別レイヤーの話。

- Cookieが自動送信されるか／されないか → **SameSite**が制御
- Cookieの値をJSが読み取れるか／読み取れないか → **オリジン分離**が制御（SameSiteとは無関係。`httpOnly`とも別軸）

Double Submitの防御ロジックは最初から「Cookieは自動送信されてくる（＝攻撃者のリクエストにも付く）ことを前提」に設計されている。それでも安全なのは、攻撃者がヘッダー（or ボディの別パラメータ）に正しい値を詰められないから（＝Cookie値を読めないため）。この根拠はSameSiteがStrictだろうがNoneだろうが変わらない。

**結論**：`SameSite=None`が必要＝そのCookie自体からはCSRF耐性を一切得られない、という前提に立つ必要があるだけで、Double SubmitからSynchronizer（ボディパラメータ方式）への切り替えが必要になるわけではない。両方式ともSameSiteとは独立に機能する。

**参考文献:**
- [Cross-Site Request Forgery Prevention - OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [Cross-site request forgery (CSRF) - The Copenhagen Book](https://thecopenhagenbook.com/csrf)

## 理解確認: Double Submit Cookie方式の要点整理

- **Cookie**：サーバー発行のトークン値を保持（`httpOnly: false`でJSから読める）
- **独立したチャネル**：カスタムヘッダー（`X-CSRF-Token`等）または**ボディパラメータ（隠しフォームフィールド）**のどちらでも可
- サーバーは「Cookieの値」と「独立したチャネルの値」の**一致**を検証。サーバー側にトークン保存不要（ステートレス）
- ヘッダー方式の方がCORSプリフライトによる多層防御が追加で効くため、現代的にはより推奨される
