# Skill: Electron + React + TypeScript プロジェクトセットアップ

## 推奨テンプレート

`electron-vite` を使用する（Vite ベースで高速ビルド）。

```bash
npm create @quick-start/electron@latest boost-vibe-coding -- --template react-ts
cd boost-vibe-coding
```

## 追加パッケージ

```bash
# Main Process
npm install better-sqlite3 chokidar electron-updater uuid

# Renderer Process
npm install @monaco-editor/react react-markdown remark-gfm rehype-highlight zustand

# Dev
npm install -D @types/better-sqlite3 @types/uuid
```

## electron-builder 設定（electron-builder.yml）

```yaml
appId: com.boost-vibe-coding.app
productName: Boost Vibe Coding
directories:
  output: dist
files:
  - "out/**/*"
  - "resources/**/*"
mac:
  target:
    - dmg
  category: public.app-category.developer-tools
win:
  target:
    - nsis
  artifactName: "${productName}-Setup-${version}.${ext}"
nsis:
  oneClick: false
  allowToChangeInstallationDirectory: true
publish:
  provider: github
  owner: YOUR_GITHUB_USERNAME
  repo: boost-vibe-coding
```

## better-sqlite3 のネイティブモジュール対応

```bash
# electron-rebuild でネイティブモジュールをリビルド
npx electron-rebuild -f -w better-sqlite3
```

`electron-builder.yml` に以下を追加:

```yaml
electronDownload:
  mirror: https://npmmirror.com/mirrors/electron/
```

## preload スクリプト

```typescript
// src/preload/index.ts
import { contextBridge, ipcRenderer } from 'electron';

contextBridge.exposeInMainWorld('api', {
  invoke: (channel: string, ...args: unknown[]) => ipcRenderer.invoke(channel, ...args),
  on: (channel: string, callback: (...args: unknown[]) => void) => {
    ipcRenderer.on(channel, (_, ...args) => callback(...args));
    return () => ipcRenderer.removeListener(channel, callback);
  },
});
```

## パスエイリアス（tsconfig.json）

```json
{
  "compilerOptions": {
    "paths": {
      "@shared/*": ["./src/shared/*"],
      "@main/*": ["./src/main/*"],
      "@renderer/*": ["./src/renderer/*"]
    }
  }
}
```
