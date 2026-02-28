# Skill: Monaco Editor 統合パターン

## パッケージ

```bash
npm install @monaco-editor/react
# monaco-editor 本体は @monaco-editor/react が内部で管理
```

## 基本エディタ

```tsx
import Editor from '@monaco-editor/react';

type Props = {
  content: string;
  language: string; // 'markdown' | 'json' | 'yaml'
  onChange: (value: string) => void;
};

export const MonacoEditorWrapper = ({ content, language, onChange }: Props) => {
  return (
    <Editor
      height="100%"
      language={language}
      value={content}
      onChange={(value) => onChange(value ?? '')}
      theme="vs"
      options={{
        wordWrap: 'on',
        minimap: { enabled: false },
        fontSize: 14,
        lineNumbers: 'on',
        scrollBeyondLastLine: false,
        automaticLayout: true,  // コンテナリサイズに自動追従
        tabSize: 2,
      }}
    />
  );
};
```

## Diff エディタ

```tsx
import { DiffEditor } from '@monaco-editor/react';

type DiffProps = {
  original: string;   // ローカルファイル（左）
  modified: string;   // アプリ内編集（右）
  language: string;
};

export const DiffViewer = ({ original, modified, language }: DiffProps) => {
  return (
    <DiffEditor
      height="100%"
      language={language}
      original={original}
      modified={modified}
      theme="vs"
      options={{
        readOnly: false,        // 右側は編集可能（手動マージ用）
        renderSideBySide: true,
        originalEditable: false, // 左側は読み取り専用
        automaticLayout: true,
      }}
    />
  );
};
```

## 言語判定ユーティリティ

```typescript
const EXTENSION_TO_LANGUAGE: Record<string, string> = {
  '.md': 'markdown',
  '.json': 'json',
  '.yaml': 'yaml',
  '.yml': 'yaml',
  '.toml': 'ini',      // Monaco は TOML 未対応、INI が近似
};

export const getMonacoLanguage = (fileName: string): string => {
  const ext = path.extname(fileName).toLowerCase();
  return EXTENSION_TO_LANGUAGE[ext] ?? 'plaintext';
};
```

## Electron 環境での注意点

- Monaco Editor の Web Worker は Electron の Renderer Process で動作する
- `@monaco-editor/react` は自動で CDN からロードしようとするが、オフライン対応が必要な場合は:

```typescript
import { loader } from '@monaco-editor/react';
import * as monaco from 'monaco-editor';

// ローカルバンドルを使用（CDN 不要）
loader.config({ monaco });
```

- `automaticLayout: true` を必ず設定（ウィンドウリサイズ時にエディタが追従しない問題を防ぐ）
