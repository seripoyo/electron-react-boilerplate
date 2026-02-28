# Electron アーキテクチャルール

## Main/Renderer 分離（絶対厳守）

### Main Process でのみ実行する処理
- ファイルシステム操作（fs, path）
- SQLite（better-sqlite3）のすべての操作
- chokidar によるファイル監視
- OS標準ダイアログ（dialog.showOpenDialog 等）
- ライセンスキー検証
- electron-updater

### Renderer Process でのみ実行する処理
- React コンポーネントのレンダリング
- Monaco Editor の操作
- zustand による状態管理
- ユーザーインタラクション

### IPC 通信パターン

```typescript
// Main側: ipcMain.handle で非同期ハンドラを登録
ipcMain.handle('file:read', async (event, fileId: string) => {
  return db.getFileContent(fileId);
});

// Renderer側: window.api 経由で呼び出し（preload で公開）
const content = await window.api.invoke('file:read', fileId);
```

- チャンネル名は `src/shared/ipc-channels.ts` に定数で定義
- 型安全性を保つため、引数と戻り値の型を `src/shared/types.ts` に定義

## セキュリティ設定（BrowserWindow）

```typescript
const win = new BrowserWindow({
  webPreferences: {
    nodeIntegration: false,      // 必須: false
    contextIsolation: true,      // 必須: true
    preload: path.join(__dirname, 'preload.js'),
  },
});
```

- `nodeIntegration: false` と `contextIsolation: true` は変更禁止
- Renderer から Node.js API に直接アクセスしない
- すべての Node.js 操作は preload + IPC 経由

## エラーハンドリング

- Main Process のエラーは try-catch で捕捉し、IPC 経由で Renderer に通知
- ファイル操作の失敗は必ずユーザーに日本語でフィードバック
- DB 操作は transaction で囲む（複数テーブル更新時）
