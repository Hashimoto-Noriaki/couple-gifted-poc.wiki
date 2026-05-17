```
今は openapi.yamlだけど将来的に肥大化してきたら分割

  api/
  ├── openapi.yaml        # メインのエントリーポイント
  ├── paths/              # エンドポイントごとに分割
  │   ├── auth.yaml
  │   ├── spots.yaml
  │   └── tags.yaml
  └── components/         # 共通スキーマ
      └── schemas.yaml

  ただ今の段階では分割するほどの量ではないので、openapi.yaml
  1ファイルで十分です。エンドポイントが増えて見づらくなってきたタイミングで分割を検討
```