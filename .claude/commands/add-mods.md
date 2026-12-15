# MODホワイトリスト追加

ユーザーから渡されたDiscordメッセージ（またはテキスト）に含まれるCurseForge URLを抽出し、ヘッド有りブラウザでJARをダウンロードした上で、既存スクリプトを使って `docs/modlicense.json` を更新する。

## 入力

$ARGUMENTS

## 手順

### 1. URL抽出
入力テキストから `https://www.curseforge.com/minecraft/mc-mods/` で始まるURLを全て抽出する。

### 2. 既存チェック
各URLのslug部分（例: `spell-engine`）を使い、`docs/modlicense.json` 内に該当するURLが既に存在するか確認する（Grepで検索）。
既に登録済みのURLはスキップ対象としてユーザーに報告し、未登録のURLのみ以降の処理対象とする。

### 3. check-result.json の作成
未登録URLから `scripts/check-result.json` を生成する。形式は以下の通り：

```json
[
  {
    "curseforgeUrl": "https://www.curseforge.com/minecraft/mc-mods/spell-engine",
    "status": "none"
  }
]
```

### 4. CurseForge からJARをダウンロード（Playwright ヘッド有りブラウザ）
以下のコマンドでブラウザを起動し、MOD JARファイルを `scripts/mods/` に自動ダウンロードする：

```bash
node scripts/curseforge-dl.js scripts/check-result.json
```

- ヘッド有り（`headless: false`）でChromiumが起動する
- Cloudflareチャレンジは自動待機する（最大15回リトライ）
- 1.20.1 Forge向けの最新ファイルを優先してDLする
- 結果は `scripts/dl-result.json` に保存される

**注意**: ブラウザが開いてDLが完了するまで待機すること。タイムアウトは長めに設定する（600秒）。

### 5. JARからメタデータを抽出
ダウンロードしたJARファイルから `mods.toml` を読み取り、modid・ライセンス・作者名などを抽出する：

```bash
npm run generate
```

- `scripts/mods/` 内のJARを処理
- Claritas.jar でgroup情報を取得し、mods.toml からmodid等を読み取る
- 結果は `scripts/output/` に `.link.json` として出力される
- mods.toml のライセンス表記は参考値として扱う。最終的なライセンスの判定は「ライセンス確認と PR 作成の判断」に従う

### 6. modlicense.json の更新
抽出したメタデータとDL結果を統合して `docs/modlicense.json` を更新する：

```bash
node scripts/update-modlicense.js
```

**重要**: このスクリプトは `check-result.json` のパスが `D:/Users/Owner/Downloads/check-result.json` にハードコードされている。実行前にステップ3で作成した `scripts/check-result.json` をそのパスにコピーするか、スクリプト内のパスを一時的に変更すること：

```bash
cp scripts/check-result.json "D:/Users/Owner/Downloads/check-result.json"
```

スクリプトが mods.toml から入れたライセンス値は、「ライセンス確認と PR 作成の判断」での確認結果と照らし合わせ、食い違う場合は確認結果に合わせて直す。確認できていない値を推測で埋めない。

### 7. 検証
- JSONの妥当性を検証する：
  ```bash
  node -e "JSON.parse(require('fs').readFileSync('docs/modlicense.json','utf8')); console.log('Valid')"
  ```
- 追加されたエントリをGrepで確認する

### 8. クリーンアップ
処理完了後、一時ファイルを削除する：
- `scripts/check-result.json`
- `scripts/dl-result.json`
- `scripts/output/*.link.json`
- `scripts/mods/*.jar`（DLしたJARファイル）

### 9. 結果報告と承認待ち
追加・更新したMODの一覧を表形式で報告し、ユーザーの承認を待つ（コミット・push・PR 作成はまだ行わない）：

| MOD名 | modid | URL | 判定したライセンス | 根拠にした文面 | 不明な点 | 要確認かどうか | 状態（新規/更新/既存） |
|-------|-------|-----|------------------|--------------|---------|--------------|---------------------|

## ライセンス確認と PR 作成の判断

- mods.toml のライセンス表記だけで判断しない。配布サイト (CurseForge 等) の License 欄・説明文・リンク先のライセンス文書も読む。
- 次のいずれかに当てはまる MOD は「要確認」とする。
  - ライセンスの記載がない、Custom License で本文が読めない、mods.toml と配布サイトで食い違う
  - 動画撮影・配信・収益化の可否が読み取れない、または条件付き
- 常に、コミット・push・PR 作成の前に、全 MOD の一覧 (MOD 名 / URL / 判定したライセンス / 根拠にした文面 / 不明な点 / 要確認かどうか) をユーザーに提示して承認を待つ。全件が明確な場合も同じ。
- PR を作るかどうか、どの MOD を含めるかはユーザーが確認して決める。指示があるまで PR は作らない。
- 推測でライセンスを埋めない。

## 注意事項
- Playwright が未インストールの場合は `npx playwright install chromium` を先に実行する
- CurseForgeはCloudflare保護があるため、ヘッド有りブラウザでの操作が必須
- ブラウザDL実行時のBashタイムアウトは `600000`（10分）に設定する
- modlicense.json のエントリはmodidのアルファベット順を維持する（update-modlicense.js が自動ソートする）
- `scripts/mods/` ディレクトリが存在しない場合は curseforge-dl.js が自動作成する
