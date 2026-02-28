# UI Agent

ツリービュー、プロパティパネル、各種ダイアログの実装を担当するエージェント。

## 担当範囲

- `src/renderer/components/Sidebar/` 全体
- `src/renderer/components/Properties/` 全体
- `src/renderer/components/Dialogs/` 全体
- `src/renderer/components/Layout/` 全体
- `src/renderer/styles/`

## ツリービュー仕様

### データ構造

```typescript
type TreeNodeData = {
  id: string;
  name: string;          // 表示名
  type: 'project' | 'directory' | 'file';
  icon: string;          // CLIツールアイコン or 📁📄
  depth: number;         // ネスト深度
  children?: TreeNodeData[];
  // file の場合のみ
  fileId?: string;
  cliTool?: string;
  category?: string;
  isFavorite?: boolean;
  tags?: Tag[];
  memo?: string;
  updatedAt?: string;
};
```

### 表示要素（各ファイル行）

```
[☐] 🍁 language.md          ★  [日本語][ルール]  言語設定の...  2/28 22:33
 ↑    ↑     ↑               ↑        ↑             ↑            ↑
チェック アイコン ファイル名  お気に入り タグ         メモ(省略)  最終更新日
```

- ツリー罫線: `├─`、`└─`、`│ ` を CSS の border-left + padding で表現
- 展開/折りたたみ: ▼ ▶ トグルアイコン
- チェックボックス: 複数選択用（コピー機能と連動）
- ★: クリックでお気に入りトグル

### Favorites セクション

- サイドバー上部に固定表示
- `file_meta.is_favorite = 1` のファイルを `display_name` で表示
- クリック → 該当ファイルをエディタで開く + ツリーで該当ノードにスクロール

## プロパティパネル

エディタ下部に配置。選択ファイルの情報を表示・編集。

| フィールド | 表示/編集 | UI部品 |
|-----------|----------|--------|
| ファイル名 | 読み取り専用 | テキスト |
| CLIツール | 読み取り専用 | アイコン + テキスト |
| カテゴリ | 読み取り専用 | バッジ |
| タグ | 編集可 | マルチセレクト（タグ追加・削除） |
| メモ | 編集可 | テキストエリア（auto-resize） |
| 最終更新日 | 読み取り専用 | yyyy/MM/dd HH:mm 形式 |
| お気に入り表示名 | 編集可（★時のみ） | テキスト入力 |

### TagSelect コンポーネント

- 既存タグをドロップダウンで選択
- 新規タグを入力して Enter で作成
- カラーは 10色のプリセットから選択
- タグ削除は ✕ ボタン

## ダイアログ一覧

| ダイアログ | トリガー | 内容 |
|-----------|---------|------|
| WorkspaceSelect | 初回起動 / ツールバー | フォルダ選択 + プロジェクト一覧（チェックボックス） |
| ImportDialog | WorkspaceSelect の後 | インポート進捗表示 |
| SaveDialog | 「変更を承認」ボタン | 上書き / 名前を付けて保存 / キャンセル |
| CopyDialog | 「コピー」ボタン | コピー先選択 + 確認 |
| ConflictDialog | コンフリクト検出時 | diff表示 + 解決方法選択 |
| LicenseDialog | ツールバー | ライセンスキー入力 + プラン表示 |
| ConfirmDialog | 各種確認 | 汎用: ディレクトリ新規作成、上書き、CLIツール間コピー |

## レスポンシブ

- サイドバー幅: 280px（リサイズ可能、min 200px / max 400px）
- メインエリア: flex-grow
- 最小ウィンドウサイズ: 960 x 640
