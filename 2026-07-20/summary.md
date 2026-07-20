# まとめ（2026-07-20：NIST SP 800-53）

## 今日のテーマ

NIST SP 800-53 Rev.5（Security and Privacy Controls for Information Systems and Organizations）と、その中のAC（Access Control）ファミリー、特にAC-2（Account Management）の内容を掘り下げた。

## 学んだこと

1. **800-53の位置づけ**
   NIST CSF（5機能で構成される上位の枠組み）に対して、800-53は具体的な統制項目を並べた「カタログ」。実運用ではFIPS 199（影響度分類）・NIST SP 800-37（RMF）とセットで使う。ベースライン（Low/Moderate/High）は800-53本体ではなく別冊の800-53Bに分離されている。

2. **AC（Access Control）ファミリー**
   全25統制（AC-1〜AC-25）で構成される800-53最大のファミリー。うちAC-13・AC-15はRev.5で「Withdrawn（廃止・他統制へ統合）」となっている。

3. **AC-2（Account Management）の統制文**
   a〜lの12項目で構成され、アカウントの発行から棚卸し・無効化までのライフサイクル管理を要求する。特にh・l（退職/異動時の速やかな通知・連携）とj（定期棚卸し）は、AWS IAM Identity CenterのSCIM連携や、未使用IAMユーザーの定期検出スクリプトといった実装に直結する内容だった。

4. **引用の限界と対処**
   WebFetchツールには約125文字の引用制限があり、長い統制文を逐語引用できなかった。NotebookLMに公式PDFを直接読み込ませることで、この制限を回避し、AC-2の統制文全文を正確に取得できた。この経験から、一次資料を正確に読み込む用途にはNotebookLM＋原本PDFという組み合わせが有効という実践知が得られた。

## 参照した一次資料

- NIST SP 800-53 Rev.5, DOI: https://doi.org/10.6028/NIST.SP.800-53r5
- 公式ページ: https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
- ダウンロード原本PDF: `2026-07-20/NIST.SP.800-53r5.pdf`（492ページ、Zone.Identifier付きでダウンロード確認済み）

詳細な対話ログは [nist.md](./nist.md) を参照。
