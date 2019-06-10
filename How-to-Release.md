# リリース手順

```bash
# テストが通ることを確認
npm test

# UMDモジュール作成
npm run build

# パッケージ作成してみる
tar tvf $(npm pack)

npm version patch    # patch or minor or major
git push origin tags/v?.?.?   # バージョンの所は npm version の実行結果による

# アップロード
npm publish
```

