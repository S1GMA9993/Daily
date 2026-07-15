# TOPICS

対話のネタ帳。次回以降のテーマ候補や、途中で切り上げた話の続きなどをここに書き溜める。

## 候補（未消化）

- 量子情報の続き：格子暗号（LWE問題）の仕組み、PQCへの実務的な移行の話
- 量子力学の基礎（重ね合わせ・テンソル積・測定など）の整理
- AIセキュリティ
- LLMの作成方法
- セキュリティのフレームワーク（例: NISTなど）
- MCPについての深掘り（Skills・サブエージェントとの3者比較）
- `daily-memo-template`スキルを`.claude/skills/`に本採用するか、自動/手動どちらの起動にするか決める
- 徳丸浩氏が挙げている「CORSプリフライトがあってもCSRF攻撃が成立する例」を調べる（2026-07-15のCSRF/CORS/SOP回の続き。プリフライト自体は本来CSRF対策目的の仕組みではないため、成立するケースがあるはず）

## 消化済み

- 2026-07-07: 量子情報（誤り訂正の基礎、no-cloning定理）→ [2026-07-07/quantum-information.md](./2026-07-07/quantum-information.md)
- 2026-07-08: 量子情報（PQCとShorのアルゴリズムの繋がり、QFTによる周期抽出、NIST 2024年PQC標準）→ [2026-07-08/summary.md](./2026-07-08/summary.md)
- 2026-07-14: Claude Code Skills・サブエージェント（仕組み・ベストプラクティス・両者の違い、Skill試作）→ [2026-07-14/summary.md](./2026-07-14/summary.md)
- 2026-07-15: Webセキュリティ（CSRF/CORS/Same-Origin Policyの関係整理、フレームワーク実装パターン、httpOnly/SameSiteとCSRFの誤解の切り分け）→ [2026-07-15/summary.md](./2026-07-15/summary.md)
