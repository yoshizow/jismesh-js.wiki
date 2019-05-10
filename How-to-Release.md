# リリース手順

```bash
# テストが通ることを確認
npm test

# UMDモジュール作成
npm run build

# パッケージ作成してみる
tar tvf $(npm pack)

# アップロード
npm publish
```

