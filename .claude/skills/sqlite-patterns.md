# Skill: better-sqlite3 実装パターン

## 接続初期化

```typescript
import Database from 'better-sqlite3';
import { app } from 'electron';
import path from 'path';

let db: Database.Database;

export const initDB = (customPath?: string) => {
  const dbPath = customPath || path.join(app.getPath('userData'), 'db.sqlite');
  db = new Database(dbPath);
  db.pragma('journal_mode = WAL');
  db.pragma('foreign_keys = ON');
  runMigrations(db);
  return db;
};

export const getDB = () => {
  if (!db) throw new Error('Database not initialized');
  return db;
};

export const closeDB = () => {
  if (db) db.close();
};
```

## マイグレーション

```typescript
const MIGRATIONS = [
  {
    version: 1,
    up: (db: Database.Database) => {
      db.exec(`
        CREATE TABLE workspaces (...);
        CREATE TABLE projects (...);
        CREATE TABLE files (...);
        CREATE TABLE file_meta (...);
        CREATE TABLE tags (...);
        CREATE TABLE file_tags (...);
        CREATE TABLE edit_history (...);
        CREATE TABLE license (...);
        -- indexes
      `);
    },
  },
  // version 2, 3, ... 追加していく
];

export const runMigrations = (db: Database.Database) => {
  const currentVersion = db.pragma('user_version', { simple: true }) as number;
  const pendingMigrations = MIGRATIONS.filter((m) => m.version > currentVersion);

  for (const migration of pendingMigrations) {
    db.transaction(() => {
      migration.up(db);
      db.pragma(`user_version = ${migration.version}`);
    })();
  }
};
```

## Prepared Statement パターン

```typescript
// クエリ関数は lazy initialization で Prepared Statement をキャッシュ
export const createFileQueries = (db: Database.Database) => {
  const insert = db.prepare(`
    INSERT INTO files (id, project_id, relative_path, file_name, cli_tool, category, content, original_path, original_hash, file_updated_at)
    VALUES (@id, @project_id, @relative_path, @file_name, @cli_tool, @category, @content, @original_path, @original_hash, @file_updated_at)
  `);

  const getByProject = db.prepare(`
    SELECT f.*, fm.memo, fm.is_favorite, fm.display_name
    FROM files f
    LEFT JOIN file_meta fm ON f.id = fm.file_id
    WHERE f.project_id = ?
    ORDER BY f.relative_path
  `);

  const updateContent = db.prepare(`
    UPDATE files SET content = @content, original_hash = @hash, updated_at = CURRENT_TIMESTAMP
    WHERE id = @id
  `);

  return { insert, getByProject, updateContent };
};
```

## UPSERT パターン

```typescript
const upsertMeta = db.prepare(`
  INSERT INTO file_meta (file_id, memo, is_favorite, display_name)
  VALUES (@file_id, @memo, @is_favorite, @display_name)
  ON CONFLICT(file_id) DO UPDATE SET
    memo = excluded.memo,
    is_favorite = excluded.is_favorite,
    display_name = excluded.display_name,
    updated_at = CURRENT_TIMESTAMP
`);
```

## トランザクション（バッチインポート）

```typescript
const importFiles = db.transaction((files: FileInsert[]) => {
  for (const file of files) {
    insertFile.run(file);
    insertMeta.run({ file_id: file.id, memo: '', is_favorite: 0, display_name: null });
  }
});

// 使用
importFiles(filesToImport); // 全件成功 or 全件ロールバック
```
