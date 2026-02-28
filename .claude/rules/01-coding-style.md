# コーディングスタイル

## TypeScript

- `strict: true` を使用、`any` は禁止
- 型定義は `src/shared/types.ts` に集約
- Enum は使わず `as const` + `type` を使用
- 関数は arrow function 統一（React コンポーネント含む）

## ファイル命名

- コンポーネント: `PascalCase.tsx`（例: `TreeView.tsx`）
- フック: `camelCase.ts`（例: `useWorkspace.ts`）
- ストア: `camelCase.ts`（例: `workspaceStore.ts`）
- ユーティリティ: `camelCase.ts`（例: `hashUtil.ts`）
- 定数/型: `camelCase.ts`（例: `types.ts`）

## Import順序

```typescript
// 1. Node.js built-in
import path from 'path';
import fs from 'fs';
// 2. 外部パッケージ
import { app, ipcMain } from 'electron';
import React from 'react';
// 3. 内部モジュール（shared → 同レイヤー → 相対パス）
import { FileRecord } from '@shared/types';
import { useFiles } from '../hooks/useFiles';
import { TreeNode } from './TreeNode';
```

## コメント

- コメントは英語で記述
- UIに表示する文字列は日本語
- JSDoc は public 関数にのみ付与
