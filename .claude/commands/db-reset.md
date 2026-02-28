# /db-reset — データベース初期化

開発中にDBをリセットする。アプリデータディレクトリのSQLiteファイルとコピーファイルを削除。

```bash
# macOS
rm -rf ~/Library/Application\ Support/boost-vibe-coding/db.sqlite
rm -rf ~/Library/Application\ Support/boost-vibe-coding/files/

# Windows (PowerShell)
Remove-Item -Recurse -Force "$env:APPDATA/boost-vibe-coding/db.sqlite"
Remove-Item -Recurse -Force "$env:APPDATA/boost-vibe-coding/files/"
```

その後、アプリを再起動すればマイグレーションが自動実行される。
