# /dev — 開発環境起動

開発サーバーを起動してElectronアプリをホットリロード対応で実行する。

```bash
npm run dev
```

起動しない場合のトラブルシューティング:

1. `npm install` が完了しているか確認
2. `npx electron-rebuild -f -w better-sqlite3` を実行
3. ポート 5173 が使用中でないか確認
