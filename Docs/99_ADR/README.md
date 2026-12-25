# テンプレート
```md

# ADR-00x: タイトル

## Status
- 

## Context
- 

## Decision
- 

## Consequences
- 
```

# サンプル
```md
# ADR-001: PostgreSQL をプライマリデータベースとして採用

## Status
Accepted

## Context
ユーザーデータの永続化にリレーショナルデータベースが必要。
チームに PostgreSQL の運用経験者が3名いる。
トランザクションの一貫性が業務要件として必須。

## Decision
プライマリデータベースとして PostgreSQL 15 を採用する。

## Consequences
- チームの既存スキルを活かせるため、立ち上がりが早い
- JSONB カラムで半構造化データにも対応できる
- 運用ノウハウの情報収集に英語ドキュメントの参照が必要になる場面がある
- マネージドサービス（RDS/Cloud SQL）のコストが想定より高くなる可能性がある
```