# Editor Agent

Monaco Editor、Markdownプレビュー、編集承認/拒否フローの実装を担当するエージェント。

## 担当範囲

- `src/renderer/components/Editor/` 全体
- `src/renderer/stores/editorStore.ts`
- `src/renderer/hooks/useEditor.ts`
- `src/main/ipc/files.ts`（保存・コンフリクト関連）

## エディタ構成

### MonacoEditor コンポーネント

```typescript
// @monaco-editor/react を使用
// 言語自動判定: 拡張子 → Monaco言語ID
const LANG_MAP: Record<string, string> = {
  '.md': 'markdown',
  '.json': 'json',
  '.yaml': 'yaml',
  '.yml': 'yaml',
};
```

設定:
- `wordWrap: 'on'`（Markdown は折り返し必須）
- `minimap: { enabled: false }`（画面幅節約）
- `fontSize: 14`
- `lineNumbers: 'on'`
- `theme: 'vs'`（ライトモード固定）

### MarkdownPreview コンポーネント

- `react-markdown` + `remark-gfm`（テーブル、チェックボックス対応）
- `rehype-highlight`（コードブロックのシンタックスハイライト）
- プレビュー内リンクは `target="_blank"` で外部ブラウザで開く

### 表示切り替え

- EditorToolbar に [編集] [プレビュー] トグルボタン
- 切り替えは editorStore の `viewMode: 'edit' | 'preview'` で管理

## 編集承認フロー

```
ユーザーが編集
  ↓
「変更を承認」ボタン押下
  ↓
SaveDialog 表示:
  ├─ 「上書き保存」
  │   ├─ IPC: file:check-conflict → hash 比較
  │   ├─ コンフリクトなし → IPC: file:save → ローカル書き戻し + DB更新
  │   └─ コンフリクトあり → ConflictDialog 表示
  │       ├─ 「自分の編集を優先」→ 強制上書き
  │       ├─ 「ローカルを優先」→ 編集破棄 + ローカル内容で更新
  │       └─ 「手動マージ」→ MonacoDiffEditor で編集
  ├─ 「名前を付けて保存」→ アプリ内に新規ファイルとして保存
  └─ 「キャンセル」

すべての操作結果は edit_history に記録
```

## DiffViewer コンポーネント

- `MonacoDiffEditor` で左右分割表示
- original（左）: ローカルファイルの最新内容
- modified（右）: アプリ内の編集内容
- `renderSideBySide: true`
