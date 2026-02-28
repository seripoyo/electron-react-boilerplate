# Scanner Agent

ワークスペーススキャンとファイルインポートの実装を担当するエージェント。

## 担当範囲

- `src/main/services/scanner.ts`
- `src/main/ipc/scanner.ts`
- `src/main/db/queries/workspace.ts`
- `src/main/db/queries/project.ts`
- `src/main/db/queries/file.ts`

## スキャンフロー

### 1. ワークスペース登録

```
入力: 親ディレクトリパス（例: /Users/username/projects）
処理:
  1. パスの存在確認（fs.existsSync）
  2. workspaces テーブルに INSERT
  3. 直下のディレクトリを列挙 → projects テーブルに INSERT
出力: { workspace: Workspace, projects: Project[] }
```

### 2. プロジェクトスキャン

```
入力: project.path
処理:
  1. CLIToolDefinition.markers を順に確認
  2. マーカーが存在するツールを検出（複数可）
  3. 各ツールの scanDirs 配下を再帰スキャン（最大5階層）
  4. scanRootFiles を確認
  5. .md/.json ファイルを収集
  6. 各ファイルの cli_tool, category を自動判定
出力: FileRecord[]
```

### 3. カテゴリ自動判定ロジック

```typescript
// relative_path からカテゴリを判定
// 例: ".claude/rules/language.md" → cli_tool: "claude", category: "rules"
// 例: "CLAUDE.md" → cli_tool: "claude", category: "root"
// 例: ".gemini/skills/context-loader/README.md" → cli_tool: "gemini", category: "skills"

function detectCategory(relativePath: string, toolDef: CLIToolDefinition): string | null {
  for (const [dirName, category] of Object.entries(toolDef.categories)) {
    if (relativePath.includes(dirName)) return category;
  }
  return 'root';
}
```

### 4. ファイルインポート

```
入力: チェックされた project.id[]
処理:
  1. 各プロジェクトのスキャン結果を取得
  2. アプリ管理領域にファイルをコピー（ディレクトリ構造維持）
  3. SHA-256 ハッシュ計算
  4. files テーブルに INSERT（content 含む）
  5. file_meta テーブルに INSERT（デフォルト値）
  6. project.is_imported = 1 に UPDATE
  ※ トランザクションで囲む
```

## 注意事項

- シンボリックリンクはスキップ（`fs.lstatSync().isSymbolicLink()`）
- 巨大ファイル（1MB超）はスキップして警告をログ出力
- `.git/`、`node_modules/` は絶対にスキャンしない
