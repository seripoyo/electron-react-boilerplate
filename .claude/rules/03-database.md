# データベースルール（SQLite / better-sqlite3）

## 基本方針

- better-sqlite3 は **同期API** を使用（Electron Main Process で実行するため問題なし）
- DB ファイルパス: `{appDataDir}/db.sqlite`
- WAL モードを有効化: `PRAGMA journal_mode=WAL`
- 外部キー制約を有効化: `PRAGMA foreign_keys=ON`

## 接続管理

```typescript
// src/main/db/connection.ts に単一インスタンスとして管理
// アプリ起動時に1回だけ open し、app.quit で close
```

## トランザクション

- 複数テーブルを更新する操作は必ず `db.transaction()` で囲む
- ファイルインポート（files + file_meta 同時INSERT）など

```typescript
const importFiles = db.transaction((files: FileInsert[]) => {
  for (const file of files) {
    insertFile.run(file);
    insertMeta.run({ file_id: file.id });
  }
});
```

## ID 生成

- すべてのテーブルの PRIMARY KEY は UUID v4（`crypto.randomUUID()`）
- auto-increment は使わない

## マイグレーション

- `src/main/db/migrations.ts` にバージョン管理されたスキーマを定義
- `PRAGMA user_version` でバージョン管理
- アプリ起動時に自動実行

## クエリ関数の配置

```
src/main/db/queries/
├── workspace.ts    # workspaces テーブル
├── project.ts      # projects テーブル
├── file.ts         # files テーブル
├── meta.ts         # file_meta, tags, file_tags テーブル
└── history.ts      # edit_history テーブル
```

- Prepared Statement を使用してSQLインジェクション防止
- クエリ関数は純粋関数として記述（DB接続は引数で受け取る）
