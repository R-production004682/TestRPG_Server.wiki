# Server 実装順序

## 目的

このページは、RPGゲーム用APIサーバーを実装する順番をまとめる。

DDD、DB、APIを一度に作り込むと範囲が大きくなるため、まずはMVP 1を動かすことを優先する。

## MVP 1 実装順序

1. MySQLにMVP 1用テーブルを作成する
2. ASP.NET Core Web APIプロジェクトを作成する
3. MySQLへの接続確認を行う
4. Player作成APIを実装する
5. Player取得APIを実装する
6. Enemy一覧APIを実装する
7. 戦闘結果保存APIを実装する
8. 経験値、ゴールド、レベルアップ処理を実装する
9. UnityからAPI通信する

## MVP 1で作成するテーブル

- `user_players`
- `mst_enemies`
- `mst_levels`
- `user_battle_logs`

## MVP 1で作成するAPI

- `POST /api/players`
- `GET /api/players/{playerId}`
- `GET /api/master/enemies`
- `POST /api/battles/result`

## 実装時の方針

- Controllerはリクエスト受付とレスポンス返却に集中させる
- ゲームルールはDomain層に寄せる
- DBアクセスはInfrastructure層に閉じ込める
- トランザクションはApplication層で管理する
- UnityはMySQLへ直接接続せず、必ずAPIサーバー経由で通信する
- DBの物理テーブル名には `user_` / `mst_` 接頭辞を付ける
- Domainモデル名にはDB接頭辞を付けず、`Player` や `Enemy` のように表現する
