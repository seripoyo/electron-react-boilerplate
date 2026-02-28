# React コンポーネントルール

## コンポーネント設計

- 関数コンポーネント + Hooks のみ使用（class コンポーネント禁止）
- 1ファイル1コンポーネント（export default は使わず named export）
- Props は `{ComponentName}Props` 型で定義

```typescript
type TreeNodeProps = {
  node: TreeNodeData;
  depth: number;
  onSelect: (id: string) => void;
};

export const TreeNode = ({ node, depth, onSelect }: TreeNodeProps) => {
  // ...
};
```

## 状態管理（zustand）

- グローバル状態は zustand store に集約
- ストア分割:
  - `workspaceStore` — ワークスペース、プロジェクト一覧
  - `fileStore` — ファイル一覧、選択状態、チェック状態
  - `editorStore` — エディタ内容、編集状態、diff情報
- ローカル状態（UI開閉、入力中の値）は useState で管理
- IPC 呼び出しは store の action 内で実行

```typescript
// ストアの action 内で IPC を呼ぶ
const useFileStore = create<FileStore>((set) => ({
  files: [],
  loadFiles: async (projectId: string) => {
    const files = await window.api.invoke('file:list', projectId);
    set({ files });
  },
}));
```

## スタイリング

- CSS Modules（`*.module.css`）を使用
- グローバルスタイルは `src/renderer/styles/global.css` のみ
- カラーは CSS 変数で管理（将来のダークモード対応を見据えて）

```css
:root {
  --color-primary: #2563eb;
  --color-bg: #ffffff;
  --color-text: #1f2937;
  --color-border: #e5e7eb;
  --color-favorite: #f59e0b;
}
```

## UIテキスト

- すべてのUIテキストは日本語で直書き（MVP）
- 将来の i18n 移行を見据え、長い文字列は定数化を推奨

## Monaco Editor 統合

- `@monaco-editor/react` パッケージを使用
- エディタの言語設定: `.md` → markdown、`.json` → json、`.yaml` → yaml
- diff モードは `MonacoDiffEditor` コンポーネントで実装
- エディタの高さは flex-grow で親コンテナに合わせる
