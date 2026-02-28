# エラーハンドリングルール

## IPC エラー

- Main Process のすべての ipcMain.handle は try-catch で囲む
- エラーは `{ success: false, error: string }` 形式で返す
- Renderer 側では戻り値をチェックしてトースト通知を表示

```typescript
// Main
ipcMain.handle('file:save', async (_, fileId, content) => {
  try {
    await saveFile(fileId, content);
    return { success: true };
  } catch (e) {
    return { success: false, error: (e as Error).message };
  }
});

// Renderer
const result = await window.api.invoke('file:save', fileId, content);
if (!result.success) {
  showToast(`保存に失敗しました: ${result.error}`, 'error');
}
```

## ファイル操作エラー

- `ENOENT`: ファイルが見つからない → 「ファイルが削除された可能性があります。再スキャンしますか？」
- `EACCES`: 権限エラー → 「ファイルへのアクセス権限がありません」
- `ENOSPC`: ディスク容量不足 → 「ディスク容量が不足しています」

## DB エラー

- SQLite の UNIQUE 制約違反 → 既存データの更新に切り替える（UPSERT）
- DB ファイル破損 → バックアップから復元を案内

## クラッシュ防止

- Renderer Process のクラッシュは Main Process に影響させない
- `BrowserWindow.webContents.on('render-process-gone')` でハンドリング
- 未処理の Promise rejection は `process.on('unhandledRejection')` で捕捉してログ出力
