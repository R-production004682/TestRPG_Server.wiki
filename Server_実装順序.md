## 目的

このページは、RPGゲーム用APIサーバーを実装する順番をまとめる。

DDD、DB、APIを一度に作り込むと範囲が大きくなるため、まずはMVP 1を動かすことを優先する。

## MVP 1 実装順序

1. MySQLにMVP 1用テーブルを作成する
2. ASP.NET Core Web APIプロジェクトを作成する
3. MySQLへの接続確認を行う
4. Player作成APIを実装する
5. ニューゲーム作成APIを実装する
6. Player・セーブ一覧取得APIを実装する
7. Enemy一覧APIを実装する
8. 戦闘結果保存APIを実装する
9. 経験値、ゴールド、レベルアップ処理を実装する
10. セーブデータ保存APIを実装する
11. UnityからAPI通信する

## MVP 1で作成するテーブル

- `user_player`
- `mst_job`
- `user_unit`
- `user_party_slot`
- `mst_item`
- `user_item`
- `mst_equipment`
- `user_equipment`
- `user_unit_equipment`
- `mst_enemy`
- `mst_level`
- `mst_area`
- `mst_enemy_encounter_pattern`
- `mst_enemy_encounter_pattern_member`
- `user_save_data`

## MVP 1で作成するAPI

- `POST /api/players`
- `POST /api/players/{playerId}/saves`
- `GET /api/players/{playerId}`
- `GET /api/master/enemies`
- `POST /api/battles/result`
- `GET /api/players/{playerId}/save`
- `POST /api/players/{playerId}/save`

## MVP 2で追加する主な対象

- ショップ
- 宿屋でのHP/MP全回復
- 魔法マスタ
- 戦闘履歴

## MVP 3で追加する主な対象

- クエスト進行
- 宝箱取得状態
- ボス戦
- ストーリー進行フラグ

## 実装時の方針

- Controllerはリクエスト受付とレスポンス返却に集中させる
- ゲームルールはDomain層に寄せる
- DBアクセスはInfrastructure層に閉じ込める
- トランザクションはApplication層で管理する
- UnityはMySQLへ直接接続せず、必ずAPIサーバー経由で通信する
- DBの物理テーブル名には `user_` / `mst_` 接頭辞を付ける
- DBの物理テーブル名は単数形にする
- Domainモデル名にはDB接頭辞を付けず、`Player` や `Enemy` のように表現する
