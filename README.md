# gyazo-tycoon-viewer

gyazo-tycoon の外出先用ビューア(静的ページ1枚)。GitHub Pages に置く。データ・鍵は含まない。

**開発は凍結中(2026-10-22〜)。** 外出先では Tailscale 経由で gyazo-tycoon 本体を使い、このビューアはオフライン・圏外用の控えとして残している。新機能は足さない。

開くと App key の入力画面が出て、Dropbox で認可(読み取りのみ)した端末だけ画像を表示できる。
一覧データ(`/index/`)は本体側の `export_static.py` が Dropbox に書く。

## セットアップ

Redirect URI に、公開した Pages の URL(例 `https://<user>.github.io/gyazo-tycoon-viewer/`)を Dropbox App Console で登録すること。

## 機能(詳細は docs/features.md)
- Gyazo へのアップロード
- imgur への匿名アップロード
- 暗号化した画像(🔒)の復号・検索・表示
- 拡大表示の日付から、絞り込みを外して一覧のその位置へジャンプ
- 端末キャッシュと先読み(⬇️)
- オフライン(機内モード・圏外)でも開いて、端末に残した一覧とキャッシュ済みの画像を表示・検索

## ドキュメント
- [docs/features.md](docs/features.md) 機能の詳細 / [docs/technical-notes.md](docs/technical-notes.md) 注意点・制限
- [CHANGELOG.md](CHANGELOG.md) 変更履歴 / [CLAUDE.md](CLAUDE.md) Claude への指示
