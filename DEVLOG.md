# Slideshow Tool — Development Log

**Project:** TikTok Live Studio browser source slideshow tool  
**User:** ミミ・スケレッタ  
**Developer:** しろくま (OpenClaw AI assistant, via Nicolas)  
**Period:** 2026-03-13  
**Final Release:** [v1.6 / SlideshowServer v9](https://github.com/nico-shiro/slideshow-tool/releases/tag/v1.6)

---

## 概要

TikTok Live Studio のブラウザソース用スライドショーツール。  
配信中にイベント情報・ゲームロゴ・配信ルール等の画像をローテーション表示する。

- 管理画面 (`/admin`) から画像をアップロード・並べ替え・間隔設定
- スライドショー画面 (`/`) を TikTok Live Studio のブラウザソースURLに指定
- Cloudflare Tunnel で HTTPS 公開URL を自動生成（TikTok Live Studio の要件）

---

## バージョン履歴と修正内容

### v1.0 — 初期リリース
- Node.js/Express サーバー (port 3030) 構築
- `/` スライドショー、`/admin` 管理画面
- Windows 向け `pkg` でスタンドアロン exe 化
- GitHub Releases で配布

**問題:** `install.bat` に日本語を含んでいたため Windows (CP932) で文字化け → ASCII のみに修正

---

### v1.1〜v1.2 — BASE_DIR バグ修正

**症状:** ファイル選択ダイアログは開くがアップロードが進まない / エラーなし

**原因:** `pkg` でバンドルした exe が `__dirname` として read-only な snapshot パス  
(`C:\snapshot\slideshow-build\server.js`) を参照してしまい、`uploads/` フォルダへの書き込みが失敗していた。

**修正:**
```js
const BASE_DIR = process.pkg ? path.dirname(process.execPath) : __dirname;
```
→ exe と同じディレクトリを基準に `uploads/` と `settings.json` を配置するよう変更。

---

### v1.3 (v6) — multipart パースバグ + JS Syntax Error 修正

**症状:** ファイル選択しても無反応、ドラッグ&ドロップも不動作、コンソールエラーあり

**根本原因1 — multipart name parsing:**  
`name="image"` の正規表現が `filename="image.png"` の `name` 部分にもマッチし、  
フィールド名が壊れて全ファイルが無言で破棄されていた。  
→ 負の後読み (`(?<![a-z])name=`) を追加して修正。

**根本原因2 — JS Syntax Error:**  
`renderList()` 内の削除ボタンで `onclick="deleteImage(\\'..."` という形のインライン JS を使っていたが、  
Node.js のテンプレートリテラル内でバックスラッシュが壊れ、ブラウザに届く HTML に  
SyntaxError が埋め込まれた状態になっていた。ページの JS 全体が起動時から動いていなかった。  
→ `data-属性 + addEventListener` 方式に完全書き直し。

---

### v1.4 (v7) — "Waiting for tunnel..." 問題修正

**症状:** 管理画面の TikTok Live Studio URL 欄が「Waiting for tunnel...」のまま固まる

**原因:** `cloudflared.exe` が同梱されていなかったため tunnel が起動せず、URL が表示されなかった。

**当初の対応:** `http://localhost:3030/` をデフォルト表示に変更  
**追加判明:** TikTok Live Studio は `localhost` URL を拒否する（HTTPS 必須）

---

### v1.5 (v8) — Cloudflare Tunnel 同梱

**対応:**
- `cloudflared.exe` (Windows x64) を zip に同梱
- サーバー起動時に自動でトンネルを張り、`https://xxxx.trycloudflare.com/` を管理画面に表示
- `spawn` の `error` イベントをハンドリングしてクラッシュを防止

**注意事項:** 無料の Cloudflare Quick Tunnel は再起動のたびに URL が変わる。

---

### v1.6 (v9) — 透過対応 + スライド切り替えバグ修正 ✅ **最終版**

**症状1:** TikTok Live Studio で背景が黒になる  
**修正:** `background: #000` → `background: transparent`

**症状2:** 画像切り替え時の挙動がおかしい（チラつき）  
**原因:** 画像の読み込み完了を待たずに `hidden` クラスを外していた  
**修正:** `Image()` オブジェクトで事前読み込みし、`onload` 後にフェードイン

```js
// Before (buggy)
setTimeout(() => { el.src = newSrc; el.classList.remove('hidden'); }, 250);

// After (fixed)
const tmp = new Image();
tmp.onload = () => { el.src = newSrc; el.classList.remove('hidden'); };
tmp.src = newSrc;
```

---

## アーキテクチャ

```
slideshow-server.exe          ← pkg でバンドルした Node.js サーバー
cloudflared.exe               ← Cloudflare Quick Tunnel (HTTPS 公開)
uploads/                      ← アップロード画像の保存先 (exeと同じディレクトリ)
settings.json                 ← スライド間隔・順序の設定

Routes:
  GET  /          → スライドショー本体（透過背景、TikTok Live Studio 用）
  GET  /admin     → 管理画面（アップロード・並べ替え・間隔設定・URL 表示）
  POST /upload    → 画像アップロード (multipart/form-data)
  GET  /images    → 画像リスト JSON
  GET  /settings  → 設定取得 JSON
  POST /settings  → 設定保存
  DELETE /images/:name → 画像削除
  GET  /uploads/:name  → 画像配信
  GET  /tunnel-url     → Cloudflare Tunnel URL 取得
```

---

## 使い方

1. zip を解凍して `install.bat` を実行
2. サーバーウィンドウに `Slideshow Server v9 started` と表示されるのを確認
3. ブラウザで `http://localhost:3030/admin` を開く
4. 管理画面上部に `https://xxxx.trycloudflare.com/` が表示されるまで待つ（約30秒）
5. その URL を **TikTok Live Studio → ブラウザソース → URL** に貼り付ける
6. 管理画面から画像をアップロードして順序・間隔を設定する

**注意:** サーバーを再起動するたびに公開 URL が変わります。変わったら TikTok Live Studio の URL も更新してください。
