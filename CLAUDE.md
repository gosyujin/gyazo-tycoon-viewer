# gyazo-tycoon-viewer

gyazo-tycoon の外出先用ビューア(静的ページ1枚。`index.html` + `app.js`(本体のコード) + `crypto.js`)。GitHub Pages に置く。データ・鍵は含まない。概要は README.md、詳細は docs/ を参照。

## ドキュメント運用ルール
- 作業開始時は CLAUDE.md と README の概要だけ読む。docs/ は「触る前に読む」に従い、該当作業のときだけ読む。CHANGELOG は全文を読まず直近のエントリだけ見る。
- README に経緯・実装ログ・機能の詳細を書かない。機能を追加したら README には一行、詳細は docs/features.md に書く。
- 実装完了時は CHANGELOG に1〜3行で追記する。調査や判断に経緯がある場合は docs/decisions/ に書き、CHANGELOG からリンクする。
- 触ると壊れる箇所・変更禁止の理由は docs/technical-notes.md に書き、CLAUDE.md の「触る前に読む」に1行で要約する。
- 実機確認が必要で未確認の項目は technical-notes.md の「未検証」に書く。確認できたら削除し、CHANGELOG に「確認済み」と1行残す。
- README が150行、CLAUDE.md が200行を超えたら、追記せず分割を提案する。

## 触る前に読む
- 暗号化した画像(docs/features.md): 形式は gyazo-tycoon 本体の `seal.py` と一致させる(`crypto.js`: PBKDF2-SHA256 → AES-256-GCM)。復号した画像・サムネイルはキャッシュに保存せずメモリのみ。暗号化画像は imgur アップロード不可・先読みもしない。
- 役割(gyazo-tycoon の docs/decisions/phone-roles.md): **凍結中(2026-10-22〜)**。新機能は gyazo-tycoon 本体だけに足し、このリポジトリは既存機能の不具合の修正だけ。残す理由はオフライン・圏外で使えること(本体は HTTP のため Service Worker が使えない)。判定・管理系は本体の `/judge`。2026-12-05 時点: 外出先では Tailscale 経由で本体を使っており、オフライン閲覧以外で不都合は出ていない。iOS ネイティブアプリへの換装も、凍結中なので行わない。
- 秘密の扱い(docs/features.md): Gyazo トークン・imgur Client-ID・Dropbox の鍵は端末の localStorage / IndexedDB にだけ置き、リポジトリに含めない。
- imgur アップロード(docs/technical-notes.md): 匿名アップロードは imgur 側に管理画面がなく、deletehash を持つ端末以外からは消せない。重複チェックはしない。
- オフライン(docs/features.md, docs/technical-notes.md): `sw.js` のナビゲーションは実URLではなく固定キー `'index.html'` で読み書きする(実URLに戻すと、完全終了→機内モードで起動したときにページが開けない)。新しい JS/CSS を足したら `sw.js` の `SHELL_FILES` に追加する。一覧の控え(`gt-index-v1` の `/__idx/_*`)は、通信エラー・タイムアウト・429/5xx のときだけ使う(認可切れは控えに逃げない)。暗号化画像のサムネ・原寸はオフラインでは見られない(復号後をキャッシュしない方針のため)。
- 公開・デプロイ(docs/technical-notes.md): 本番の URL は `https://gosyujin.com/gyazo-tycoon-viewer/`(Dropbox の Redirect URI もこれ)。Pages の公開元は GitHub Actions。
- Dropbox には書かない(docs/technical-notes.md): スコープは読み取り専用のまま。書き込みを要する機能は、提案する前にユーザーに聞く。
- 端末キャッシュ(docs/technical-notes.md): iOS はタブのままだと7日触らないとサイトデータを消すことがある。ホーム画面に追加して使う。
- CSP と外部 script(docs/technical-notes.md「CSP」): `index.html` の CSP meta は インライン script 禁止・通信先を Dropbox/imgur/Gyazo に限定している。外部 API・CDN・インライン script を足す時は CSP も同時に更新し、外部 script には SRI を付ける。heic2any のため `'unsafe-eval'` が入っている(経緯: [docs/decisions/csp-meta-and-app-js-split.md](docs/decisions/csp-meta-and-app-js-split.md))。
