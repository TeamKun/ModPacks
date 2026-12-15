# MODホワイトリスト追加

ユーザーから渡されたDiscordメッセージ（またはテキスト）に含まれるCurseForge URLを抽出し、配信CDNからJARをダウンロードした上で、既存スクリプトを使って `docs/modlicense.json` を更新する。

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

### 4. CurseForge からJARをダウンロード（cfwidget + 配信CDN）
CurseForge のページ本体は Cloudflare のボット検証があるため開かない。ファイル一覧は cfwidget、JAR 本体は CurseForge の配信 CDN から取得する。

1. 各 slug のファイル一覧を取得する：
   ```bash
   curl -s "https://api.cfwidget.com/minecraft/mc-mods/<slug>"
   ```
2. `files` のうち `versions` に `1.20.1` と `Forge` の両方を含むものから、`uploaded_at` が最新のファイルを選ぶ。該当が無ければユーザーに報告し、その MOD は処理しない。
3. ファイル `id` の末尾3桁とそれより前で分け、CDN から `scripts/mods/` に保存する（例: id `7232063` → `7232/063`、id `10312950` → `10312/950`）：
   ```bash
   curl -L -o "scripts/mods/<name>" "https://edge.forgecdn.net/files/<idの末尾3桁より前>/<idの末尾3桁>/<name>"
   ```
   - ファイル名に空白や `+` などが含まれる場合は URL エンコードする
   - 403/404 の場合は、末尾3桁の先頭の 0 を除いた形（`063` → `63`）も試す
4. 保存したファイルのサイズが cfwidget の `filesize` と一致し、先頭2バイトが `PK` であることを確認する。
5. `scripts/dl-result.json` を次の形式で作成する（`update-modlicense.js` が slug と JAR の対応付けに使う）：
   ```json
   [
     { "slug": "spell-engine", "file": "spell_engine-forge-1.20.1.jar", "status": "ok" }
   ]
   ```

**代替（ユーザーが実行）**: CDN から取得できない場合は、ユーザーに次のコマンドの実行を依頼する。Playwright のヘッド有りブラウザで Cloudflare の検証を通過する処理のため、Claude からは実行しない。完了後、`scripts/dl-result.json` を確認してステップ5から続ける。

```bash
node scripts/curseforge-dl.js scripts/check-result.json
```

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
- CurseForge のページ本体は Cloudflare のボット検証があり、Claude からは開けない。License 欄など cfwidget で取れない情報は、ユーザーに確認を依頼する（確認できるまでは「要確認」とする）
- `curseforge-dl.js` をユーザーが実行する場合、Playwright が未インストールなら `npx playwright install chromium` を先に実行してもらう
- modlicense.json のエントリはmodidのアルファベット順を維持する（update-modlicense.js が自動ソートする）
- `scripts/mods/` ディレクトリが存在しない場合は作成する
