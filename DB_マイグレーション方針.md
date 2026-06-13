## 目的

このページは、MySQLのテーブル変更や初期データ投入の方針をまとめる。

## 初期段階の方針

学習初期は、A5:SQL Mk-2 や MySQL Workbench からDDLを実行してテーブルを作成する。

ただし、APIサーバーの実装が進んできたら、Entity Framework Core の Migration でDB変更を管理する。

## 運用方針

- テーブル定義はWikiに記録する
- 実行したDDLはGit管理できる形で残す
- マスタデータの初期投入SQLも残す
- 既存テーブルを変更する場合は、変更理由をメモする
- 本番相当のデータが入ったら、安易にテーブル削除しない

## フェーズ別作成対象

設計済みのテーブルを最初からすべて作成せず、使用を開始するフェーズでMigrationを追加する。

### Phase 0

DBを使用しない。

### MVP 1

- `mst_enemy`

### MVP 2

- `user_player`
- `mst_job`
- `mst_level`
- `mst_area`
- `user_save_data`
- `user_unit`

### MVP 4

- `user_party_slot`
- `mst_item`
- `user_item`
- `mst_equipment`
- `user_equipment`
- `user_unit_equipment`

### MVP 5

- `mst_enemy_encounter_pattern`
- `mst_enemy_encounter_pattern_member`

その他のテーブルは、使用する機能を実装するフェーズで追加する。

最新DDLと外部キーを考慮した全体作成順は `DB設計詳細` を正とする。

## テーブル命名方針

DBの物理テーブル名には、データ種別が分かるように接頭辞を付ける。

- ユーザーデータ: `user_`
- マスタデータ: `mst_`

例:

- `user_player`
- `user_battle_log`
- `mst_item`
- `mst_enemy`
- `mst_area`
- `mst_spell`

テーブル名は単数形にする。

C#のDomainモデル名にはDB接頭辞を付けず、`Player` や `Enemy` のように表現する。

## 将来的な候補

APIサーバー実装後は、以下のような構成を検討する。

```text
Game.Infrastructure
  Persistence
  Migrations
  Seed
```

マスタデータは、SQLで投入する方法と、アプリ起動時にSeed処理で投入する方法のどちらも検討する。
