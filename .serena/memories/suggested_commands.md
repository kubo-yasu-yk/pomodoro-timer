# 推奨コマンド集

## 開発コマンド
```bash
# 開発サーバー起動
npm run dev

# 本番ビルド
npm run build

# ビルド結果のプレビュー
npm run preview

# リンター実行
npm run lint
```

## システムコマンド (macOS)
```bash
# ファイル操作
ls -la                    # ファイル一覧表示
cd <directory>           # ディレクトリ移動
mkdir <directory>        # ディレクトリ作成
rm -rf <directory>       # ディレクトリ削除

# 検索・フィルタ
grep -r "pattern" .      # ファイル内容検索
find . -name "*.tsx"     # ファイル名検索
```

## Gitコマンド
```bash
git status               # ステータス確認
git add .                # 全ファイルステージング
git commit -m "message"  # コミット
git push                 # プッシュ
git pull                 # プル
```

## パッケージ管理
```bash
npm install              # 依存関係インストール
npm install <package>    # パッケージ追加
npm uninstall <package>  # パッケージ削除
npm update               # パッケージ更新
```

## 開発フロー
1. `npm run dev` で開発サーバー起動
2. コード編集
3. `npm run lint` でリンター確認
4. `npm run build` でビルド確認
5. Gitでコミット・プッシュ