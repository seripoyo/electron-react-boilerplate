# ファイル操作ルール

## スキャン

- スキャン対象: プロジェクトルート直下の `.md` + ドットディレクトリ配下の `.md`/`.json`
- 最大スキャン深度: **5階層**
- CLIツール定義は `src/main/cli-tools.ts` で一元管理
- スキャン結果はDBに保存し、ツリー構造は Renderer 側で組み立てる

```typescript
// スキャンの流れ
// 1. 親ディレクトリの直下ディレクトリを列挙 → projects
// 2. 各プロジェクト内で CLIToolDefinition.markers の存在を確認
// 3. scanDirs 配下 + scanRootFiles を再帰スキャン
// 4. files テーブルに INSERT
```

## ファイルコピー（アプリ内保存）

- アプリ管理領域: `{appDataDir}/files/{project-id}/`
- ディレクトリ構造はローカルのrelative_pathを維持
- コピー時に SHA-256 ハッシュを計算して `original_hash` に保存

## コンフリクト検出

```typescript
// 検出ロジック
const localHash = calculateSHA256(localFilePath);
const storedHash = db.getOriginalHash(fileId);
if (localHash !== storedHash) {
  // コンフリクト発生
}
```

- 検出タイミング:
  1. 自動同期（5分間隔、エディタ起動中のみ）
  2. 「上書き保存」実行時

## ファイルコピー（プロジェクト間）

- コピー先はOS標準フォルダ選択ダイアログで指定
- ファイルは **カテゴリに基づいて適切なサブディレクトリに配置**
  - 例: `category: 'rules'` → `{dest}/.claude/rules/{filename}`
  - カテゴリなし → `{dest}/{filename}`
- 必ず以下をチェック:
  1. 宛先ディレクトリの存在確認 → なければ作成確認ダイアログ
  2. 同名ファイルの存在確認 → 上書き/リネーム/キャンセル
  3. CLIツール間コピーの検出 → アラート表示

## 同期（chokidar）

```typescript
// 監視設定
chokidar.watch(projectPath, {
  ignored: /(^|[\/\\])\..(?!claude|codex|gemini|cursor)/, // 対象外のドットファイル除外
  persistent: true,
  ignoreInitial: true,
  depth: 5,
});
```

- 5分間隔のポーリングではなく、chokidar のイベント駆動 + 5分デバウンスを併用
- エディタが閉じている場合はイベントをバッファして、開いた時にまとめて処理
