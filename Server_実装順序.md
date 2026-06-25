## 目的

このページは、RPGゲーム用APIサーバーを小さく実装していく順番をまとめる。

DDD、CQRS、DB、API、Unity連携を最初からすべて作り込まず、各フェーズで動作確認できる小さな縦切りを完成させる。

## 実装方針

- 各フェーズは、DB・API・Unityを通した動作確認まで行う
- 次フェーズで必要になる設計を、先回りして実装しない
- 未使用テーブルは、設計済みでも作成を後回しにする
- DDDとCQRSは維持するが、初期段階ではクラスや抽象化を増やしすぎない
- 最初のゴールは、ゲーム完成ではなく通信経路の完成とする
- 重要ロジックを追加・変更する場合は、同じフェーズ内でユニットテストも追加する
- DB整合性・トランザクション・同時実行に関わる変更は結合テストも追加する

詳細は [[Server テスト方針|Server_テスト方針]] を参照する。

## Phase 0: 環境疎通

### ゴール

ASP.NET Core APIを起動し、Unityからレスポンスを受け取れる。

### 作業

1. ASP.NET Core Web APIプロジェクトを作成する
2. `GET /api/health` を実装する
3. Swaggerまたはcurlでレスポンスを確認する
4. UnityからHealth APIを呼び出す
5. Unity画面またはConsoleへ結果を表示する

### DB

使用しない。

### 完了条件

```text
Unity -> ASP.NET Core API -> Unity
```

の通信が成功する。

## MVP 1: 敵マスタ取得APIを作ってUnityで受け取る

### ゴール

MySQLに登録した敵マスタを、Query API経由で取得し、Unity側で受け取れる。

この段階では、敵をフィールドにスポーンさせたり、戦闘画面に表示したりしない。目的は、今後の戦闘や探索で使うマスタデータを `MySQL -> Query API -> Unity` の流れで取得できることを確認すること。

### 作成するテーブル

- `mst_enemy`

### 作成するAPI

- `GET /api/master/enemies`

### 作業

1. MySQL接続設定を追加する
2. `mst_enemy` を作成する
3. スライムなどの初期データを登録する
4. `GetEnemiesQuery` / `GetEnemiesQueryHandler` を実装する
5. UnityからAPIを呼び、Consoleへ敵名とステータスを表示する

### 完了条件

```text
MySQL -> Query API -> Unity
```

の読み取り経路が完成する。

## MVP 2: ニューゲームを作成する

### ゴール

Command APIから、プレイヤー・セーブデータ・主人公ユニットを一括作成できる。

### 追加するテーブル

- `user_player`
- `mst_job`
- `mst_level`
- `mst_area`
- `user_save_data`
- `user_unit`

### 作成するAPI

- `POST /api/players`
- `POST /api/players/{playerId}/saves`
- `GET /api/players/{playerId}`
- `GET /api/players/{playerId}/saves`

### 完了条件

- ニューゲーム作成処理がトランザクション内で成功する
- 作成したセーブデータと主人公をUnityへ表示できる

`user_save_data` は `player_id` と `save_slot_id` の複合主キーで管理する。ロード時に必要な現在エリア、座標、回転、セーブ日時を保持し、所持金は `user_player.gold` に保持する。

## MVP 3: 1対1の戦闘と成長

### ゴール

主人公と敵1体で戦闘し、勝利時に経験値とゴールドを反映できる。

### 初期仕様

- 敵編成、複数人パーティ、アイテム、魔法は扱わない
- 戦う、勝利、敗北のみ扱う
- ゴールドは `user_save_data`、経験値は `user_unit` へ反映する

### 作成するAPI

- `POST /api/battles/start`
- `POST /api/battles/result`

### 完了条件

- Unityで戦闘できる
- 戦闘後に経験値とゴールドがDBへ反映される
- 必要経験値到達時にレベルアップする

## MVP 4: パーティ・所持品・装備

### 追加するテーブル

- `user_party_slot`
- `mst_item`
- `user_item`
- `mst_equipment`
- `user_equipment`
- `user_unit_equipment`

### 追加する機能

- パーティ編成
- 所持品取得・アイテム使用
- 装備取得・装備変更
- ショップ購入

## MVP 5: 探索と敵編成

### 追加するテーブル

- `mst_enemy_encounter_pattern`
- `mst_enemy_encounter_pattern_member`

### 追加する機能

- エリア別ランダムエンカウント
- 複数の敵との戦闘
- セーブ位置の更新
- 宿屋での回復

## MVP 6: 魔法・宝箱・クエスト・ボス

### 追加候補テーブル

- `mst_spell`
- `mst_treasure_chest`
- `user_opened_chest`
- `mst_drop_item`
- `mst_quest`
- `mst_quest_condition`
- `user_quest`
- `user_story_flag`
- `user_battle_log`

### 追加する機能

- 魔法
- 宝箱
- ドロップアイテム
- クエスト
- ボス撃破とストーリー進行

## DDD・CQRSの導入範囲

Phase 0では、Controllerから固定レスポンスを返してよい。

MVP 1以降は、以下の最小構成を使用する。

```text
Controller
  -> QueryHandler または CommandHandler
    -> Repository / Query Service
      -> MySQL
```

Aggregate、Domain Service、UnitOfWorkは、ゲームルールや複数更新が実際に必要になるフェーズで追加する。

## 実装時の共通方針

- Controllerはリクエスト受付とレスポンス返却に集中させる
- ゲームルールはDomain層に寄せる
- DBアクセスはInfrastructure層に閉じ込める
- トランザクションはCommand側で管理する
- UnityはMySQLへ直接接続せず、必ずAPIサーバー経由で通信する
- DBの物理テーブル名には `user_` / `mst_` 接頭辞を付け、単数形にする
