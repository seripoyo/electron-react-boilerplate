# /build — プロダクションビルド＋パッケージング

Electron アプリをビルドして配布用パッケージを作成する。

```bash
# TypeScript コンパイル + Vite ビルド
npm run build

# 配布用パッケージ作成（Mac: .dmg、Win: .exe）
npm run dist

# 特定プラットフォームのみ
npm run dist -- --mac
npm run dist -- --win
```

ビルド成果物は `dist/` ディレクトリに出力される。
