# File Copier Agent

複数ファイルの選択→コピー先指定→確認→コピー実行フローを担当するエージェント。

## 担当範囲

- `src/main/services/fileCopier.ts`
- `src/main/ipc/files.ts`（コピー関連）
- `src/renderer/components/Dialogs/CopyDialog.tsx`
- `src/renderer/components/Dialogs/ConfirmDialog.tsx`

## コピーフロー全体

```
1. ユーザーがツリーでチェックボックスにより複数ファイルを選択
2. ツールバーの「コピー」ボタン押下
3. IPC: dialog:select-folder → OS標準フォルダ選択ダイアログ
4. コピー先パスを取得

5. 各ファイルについて以下をチェック:

   a. コピー先サブディレクトリの決定
      - category が存在 → カテゴリに対応するディレクトリに配置
        例: category='rules', cli_tool='claude'
            → {dest}/.claude/rules/{filename}
      - category なし → {dest}/{filename}

   b. ディレクトリ存在確認
      - 存在しない → ConfirmDialog:
        「{dirName} ディレクトリが存在しません。新規作成しますか？」
        [作成する] [スキップ]

   c. 同名ファイル存在確認
      - 存在する → ConfirmDialog:
        「{filename} は既に存在します」
        [上書き] [ファイル名変更] [スキップ]
        ※ファイル名変更 → テキスト入力欄表示

   d. CLIツール間コピー検出
      - コピー元.cli_tool ≠ コピー先で検出されるCLIツール
      - ConfirmDialog:
        「{toolA} → {toolB} 間のデータですがそのままコピーしますか？」
        [コピーする] [キャンセル]

6. すべてのチェックを通過したファイルをコピー実行
7. 結果サマリーを表示:
   「3件コピー完了、1件スキップ」
```

## コピー先CLIツール判定

```typescript
// コピー先のディレクトリ構造からCLIツールを推定
function detectDestToolFromPath(destPath: string): string | null {
  if (destPath.includes('.claude/')) return 'claude';
  if (destPath.includes('.codex/')) return 'codex';
  if (destPath.includes('.gemini/')) return 'gemini';
  if (destPath.includes('.cursor/')) return 'cursor';
  return null;
}
```

## コピー先ディレクトリ構築

```typescript
// 元ファイルのカテゴリから、コピー先のサブパスを構築
function buildDestPath(
  destRoot: string,
  file: FileRecord,
  destTool: CLIToolDefinition | null
): string {
  if (!file.category || file.category === 'root') {
    return path.join(destRoot, file.file_name);
  }
  if (destTool) {
    // ツール定義のスキャンディレクトリ内にカテゴリディレクトリを配置
    const scanDir = destTool.scanDirs[0]; // 例: '.claude/'
    return path.join(destRoot, scanDir, file.category, file.file_name);
  }
  // ツール不明の場合はフラットにコピー
  return path.join(destRoot, file.file_name);
}
```
