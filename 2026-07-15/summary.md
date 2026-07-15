# まとめ: CSRF / CORS / Same-Origin Policyの関係整理（2026-07-15）

## 全体像

SOP・CORS・CSRFは混同されやすいが、それぞれ守っている対象が異なる。

| 仕組み | 制御する対象 | 何を守るか |
|---|---|---|
| Same-Origin Policy | JSが他オリジンの**レスポンス内容を読めるか** | データの読み取り |
| CORS | SOPの読み取り制限を**サーバーが能動的に緩和**する仕組み | 正当なクロスオリジン読み取りの許可（防御機構ではない） |
| CSRF対策 | 状態変更リクエストが**正規ページの意図で送られたか** | リクエストの真正性 |

SOPは「リクエスト送信自体」は止めない（`<form>`や`<img>`は昔から自由に送れる）。この隙間を突くのがCSRF。CORSはあくまで「読み取り可否」の話であり、「CORSを設定していればCSRFは防げる」は誤解（JSON API等プリフライト必須のリクエストでは副次的に効くが、フォームベースの古典的CSRFには無関係）。

## CSRF対策の到達点

1. **CSRFトークン**（Synchronizer Token PatternまたはDouble Submit Cookie Pattern）が主防御
2. **SameSite Cookie**は多層防御の一つ。`Strict`/`Lax`はクロスサイトPOSTでのCookie自動送信を防ぐが、同一サイト内の別サブドメイン攻撃・GET状態変更設計・`SameSite=None`が必要なケースでは守れない
3. `httpOnly`は**XSSによる盗聴対策**であり**CSRFの自動送信対策ではない**（軸が違う）
4. Double Submit Cookie方式の安全性はSameSiteと無関係（Same-Origin Policyによる「クロスオリジンからCookie値を読み取れない」ことに依拠する）。`SameSite=None`が必要でも方式を変える必要はない
5. XSS脆弱性があるとCSRF対策は全て無効化されうる（前提条件）

## 今日押さえた誤解ポイント（自分がつまずいた箇所）

- CORSを緩めるとCSRFに弱くなる、は「プリフライトが必要なリクエストに限る」という条件付きが正しい
- 「トークンをCookieに載せてはいけない」はSynchronizer Token Pattern限定の注意であり、Double Submit Cookie Patternとは矛盾しない
- `httpOnly`はCookie値の「窃取」を防ぐが、Cookieの「自動送信」は防がない（CSRFが悪用するのは後者）
- 素の「Cookie自動添付」シナリオは`SameSite=None`前提であり、`Strict`/`Lax`があれば緩和されるが、サブドメイン攻撃等の抜け道は残る
- `SameSite=None`が必要でも、Double SubmitからSynchronizer（ボディパラメータ方式）への切り替えは不要（両方式ともSameSiteと独立して機能する）

## 参考文献

- [Cross-Site Request Forgery Prevention - OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [What is CSRF (Cross-site request forgery)? | Web Security Academy (PortSwigger)](https://portswigger.net/web-security/csrf)
- [How to prevent CSRF vulnerabilities | Web Security Academy (PortSwigger)](https://portswigger.net/web-security/csrf/preventing)
- [Cross-site request forgery (CSRF) - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF)
- [Cross-site request forgery (CSRF) - The Copenhagen Book](https://thecopenhagenbook.com/csrf)
- [Why CSRF token cookies don't need to be httpOnly | Josh Karamuth](https://joshkaramuth.com/blog/csrf-token-cookies-dont-need-httponly/)

## 次回への持ち越し

- `SameSite=Lax`でも防げないCSRFのケースのうち、GET状態変更API設計ミス以外の実例は未深掘り
- 徳丸浩氏が挙げている「CORSプリフライトがあってもCSRF攻撃が成立する例」→ `TOPICS.md`に追加済み
