# リリース手順

```bash
git branch    # → master であることを確認

# テストが通ることを確認
npm test

# UMDモジュール作成
npm run build

# パッケージ作成してみる
tar tvf $(npm pack)

npm version patch    # patch or minor or major
git push --tags

# アップロード
npm publish
```

