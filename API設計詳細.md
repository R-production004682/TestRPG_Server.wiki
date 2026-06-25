## 目的

このページは、Unityクライアントから呼び出すAPIの詳細仕様をまとめる。

サーバー内部のDDD設計やDB設計は別ページで扱う。

## API設計方針

APIサーバーの内部設計にはCQRSを採用する。

外部へ公開するAPIは、Unityクライアントから扱いやすいREST形式を維持する。

API内部では、状態を変更する処理をCommand、状態を参照する処理をQueryとして明確に分離する。

初期実装では、Command側とQuery側で同じASP.NET Core API、同じMySQLデータベースを利用する。

サービスやDBの物理分割は行わず、まずはコード上の責務分離から始める。

### セーブデータコンテキスト

複数セーブスロットは `user_save_data` の `player_id` と `save_slot_id` で管理する。

`playerId` はプレイヤーの所有者、`saveSlotId` はロード復帰に使うセーブスロット番号を表す。所持金は `user_player.gold`、ユニット・所持品・所持装備は `playerId` に紐づく各 `user_` テーブルで管理する。

### Enumを使用する値

種類・状態・結果など、選択肢が固定されているAPI項目はClient・Server双方でEnumとして定義する。

対象例:

- `battleResult`
- `questStatus`
- `equipmentSlot`
- `characterType`
- `unitCondition`

Enumには明示的な数値を割り当て、公開済みの数値は変更・再利用しない。ClientとServerでは、同じ概念のEnum名、メンバー名、数値を一致させる。

API仕様には、利用可能なEnum値と意味を記載する。未知の値を受信した場合、暗黙的に既定値として処理せず、入力エラーまたは未対応データとして扱う。

マスタデータIDやゲームバランス値など、運用中に追加・変更される値はEnumにしない。

## CQRSとは

CQRSは、Command Query Responsibility Segregationの略称。

データの更新処理と参照処理では、必要な責務や最適なモデルが異なるという考え方に基づき、処理をCommandとQueryに分離する設計パターン。

### Command

システムの状態を変更する処理。

例:

- プレイヤーを作成する
- アイテムを使用する
- 装備を変更する
- 戦闘結果を保存する
- 商品を購入する
- セーブする

Commandには、ゲームルールの検証、Domainモデルの操作、DB更新、トランザクション制御が含まれる。

Commandの名前は、実行する操作が分かる命令形にする。

```text
CreatePlayerCommand
UseItemCommand
ChangeEquipmentCommand
FinishBattleCommand
PurchaseProductCommand
SaveGameCommand
```

### Query

システムの状態を変更せず、データを参照する処理。

例:

- プレイヤー情報を取得する
- 所持品一覧を取得する
- 敵マスタ一覧を取得する
- セーブデータを取得する

Queryは画面表示に必要な形式でデータを取得し、読み取り専用DTOとして返す。

Queryの名前は、取得対象が分かる名前にする。

```text
GetPlayerQuery
GetInventoryQuery
GetEnemiesQuery
GetSaveDataQuery
```

## DDDとCQRSの相性

DDDとCQRSは、それぞれ異なる問題を扱う。

| 設計 | 主な目的 |
| --- | --- |
| DDD | ゲームルールや業務知識をDomainモデルとして表現する |
| CQRS | 更新処理と参照処理の責務を分離する |

Command側では、AggregateやEntityを取得し、Domainモデルの振る舞いを通して状態を変更する。

例えばショップ購入では、`Player.PayGold` や `Inventory.AddItem` などのDomainルールを実行した後、トランザクション内でDBを更新する。

Query側では、状態を変更しないため、必ずしもDomainモデルを経由する必要はない。

画面表示に必要なDTOを効率よく取得するため、読み取り専用Repository、EF CoreのNo Tracking Query、Dapperなどを使用できる。

```text
Command
  Controller
    -> CommandHandler
      -> Domain Aggregate
      -> Domain Rule
      -> Repository
      -> UnitOfWork

Query
  Controller
    -> QueryHandler
      -> Read Repository / Query Service
      -> Read DTO
```

この分離により、更新側ではゲームルールを安全に守りながら、参照側ではUnity画面に適したデータを効率よく取得できる。

## CQRS実装方針

- CommandとQueryは別クラスにする
- 1つのHandlerは1つのユースケースを担当する
- CommandHandlerからゲームルールをControllerへ漏らさない
- QueryHandlerは状態を変更しない
- Command側はDomainモデルとRepositoryを利用する
- Query側は画面表示用DTOを直接取得してよい
- トランザクションはCommand側でのみ使用する
- CommandとQueryで、初期段階は同じMySQLを利用する
- DBやサービスの物理分割は、必要性が出てから検討する

HTTPメソッドだけでCommandとQueryを判断せず、処理が状態を変更するかどうかで分類する。

例えば `POST /api/battles/start` は、戦闘セッションを作成する場合はCommandとして扱う。

## ディレクトリ構成案

```text
Game.Application/
  Players/
    Commands/
      CreatePlayer/
        CreatePlayerCommand.cs
        CreatePlayerCommandHandler.cs
    Queries/
      GetPlayer/
        GetPlayerQuery.cs
        GetPlayerQueryHandler.cs

  Battles/
    Commands/
      StartBattle/
      FinishBattle/
    Queries/
      GetBattle/

  Common/
    Commands/
    Queries/
```

Command / Queryのディスパッチには、初期実装ではApplication Serviceを直接呼び出す方法でもよい。

処理数が増えた場合は、MediatRなどのMediatorライブラリ導入を検討する。

## 共通仕様

### Health API

DBを使用せず、UnityとAPIサーバー間の疎通確認に使用する。

```http
GET /api/health
```

Response:

```json
{
  "status": "ok"
}
```

### ベースURL

開発環境:

```text
http://localhost:5000/api
```

LAN内の別PCから接続する場合:

```text
http://<APIサーバーPCのIPアドレス>:5000/api
```

`3306` は MySQL のポート番号であり、Unity クライアントから直接接続しない。
Unity からは ASP.NET Core Web API のポートへ HTTP 通信を行い、API サーバーが MySQL に接続する。

### データ形式

JSON。

### 成功レスポンス

```json
{
  "success": true,
  "data": {}
}
```

### HTTPステータス

| ステータス | 用途 |
| --- | --- |
| 200 OK | 取得、更新、処理成功 |
| 201 Created | リソース作成成功 |
| 400 Bad Request | 入力値不正 |
| 404 Not Found | 対象データなし |
| 409 Conflict | 状態不整合、重複など |
| 500 Internal Server Error | サーバー内部エラー |

### エラーレスポンス

```json
{
  "success": false,
  "errorCode": "PLAYER_NOT_FOUND",
  "message": "プレイヤーが見つかりません。"
}
```

## Player API

### プレイヤー作成

```http
POST /api/players
```

Request:

```json
{
  "name": "ゆうしゃ"
}
```

Response:

```json
{
  "success": true,
  "data": {
    "playerId": 1,
    "name": "ゆうしゃ"
  }
}
```

### ニューゲーム作成

指定したセーブスロットに、初期所持金、主人公ユニット、初期位置などを作成する。

```http
POST /api/players/{playerId}/saves
```

Request:

```json
{
  "saveSlotId": 1,
  "heroName": "ゆうしゃ"
}
```

### プレイヤー取得

```http
GET /api/players/{playerId}
```

Response:

```json
{
  "success": true,
  "data": {
    "playerId": 1,
    "name": "ゆうしゃ",
    "saves": [
      {
        "saveSlotId": 1,
        "heroName": "ゆうしゃ",
        "heroLevel": 1,
        "gold": 100,
        "savedAt": "2026-06-13T12:00:00"
      }
    ]
  }
}
```

## Master API

### アイテム一覧取得

```http
GET /api/master/items
```

### 職業一覧取得

```http
GET /api/master/jobs
```

### 装備一覧取得

```http
GET /api/master/equipment
```

必要に応じて `equipmentType` や `slotType` をクエリパラメータに指定する。

```http
GET /api/master/equipment?equipmentType=1
GET /api/master/equipment?slotType=5
```
### 敵一覧取得

```http
GET /api/master/enemies
```

MVP1では、この通信を記事上の通称として「ViewEnemy通信」と呼ぶ。実装名はREST/CQRSの慣例に合わせ、`GetEnemiesQuery` / `GetEnemiesQueryHandler` とする。

Response:

```json
[
  {
    "id": 1,
    "name": "スライム",
    "level": 1,
    "maxHp": 8,
    "attack": 3,
    "defense": 1,
    "agility": 2,
    "evasionRate": 0,
    "criticalRate": 0,
    "experienceReward": 2,
    "goldReward": 1,
    "areaNo": 1,
    "enemyType": 1,
    "escapeType": 1
  }
]
```

### 魔法一覧取得

```http
GET /api/master/spells
```

### エリア一覧取得

```http
GET /api/master/areas
```

## Inventory API

### 所持アイテム取得

```http
GET /api/players/{playerId}/inventory
```

### アイテム使用

```http
POST /api/players/{playerId}/items/use
```

Request:

```json
{
  "itemId": 1
}
```

## Equipment API

### 装備取得

```http
GET /api/players/{playerId}/units/{unitId}/equipment
```

### 装備変更

```http
POST /api/players/{playerId}/units/{unitId}/equipment
```

Request:

```json
{
  "weaponEquipmentId": 2,
  "shieldEquipmentId": null,
  "headEquipmentId": null,
  "bodyEquipmentId": 5,
  "accessoryEquipmentId": 7
}
```

## Battle API

### 戦闘開始

```http
POST /api/battles/start
```

Request:

```json
{
  "playerId": 1,
  "unitId": 1,
  "enemyId": 1
}
```

Response:

```json
{
  "success": true,
  "data": {
    "battleId": "btl_202605300001",
    "player": {
      "hp": 30,
      "attack": 7,
      "defense": 4
    },
    "enemy": {
      "enemyId": 1,
      "name": "スライム",
      "hp": 12,
      "attack": 4,
      "defense": 1
    }
  }
}
```

### 戦闘結果送信

```http
POST /api/battles/result
```

Request:

```json
{
  "battleId": "btl_202605300001",
  "playerId": 1,
  "unitId": 1,
  "enemyId": 1,
  "result": "win",
  "remainingHp": 18,
  "turnCount": 4
}
```

Response:

```json
{
  "success": true,
  "data": {
    "result": "win",
    "expGained": 8,
    "goldGained": 5,
    "levelUp": false,
    "currentLevel": 1,
    "currentExp": 8,
    "currentGold": 105,
    "droppedItems": []
  }
}
```

### 戦闘結果送信の方針

初期実装では、クライアントから戦闘結果を送信する。
ただし、経験値、ゴールド、ドロップアイテムはクライアントから受け取らず、サーバー側で敵マスタを参照して算出する。

将来的には、戦闘開始時に `battle_sessions` を作成し、サーバー側で戦闘状態や結果を検証できる形に拡張する。

## Shop API

### 商品一覧取得

```http
GET /api/shop/products
```

### 商品購入

```http
POST /api/shop/purchase
```

Request:

```json
{
  "playerId": 1,
  "productType": "weapon",
  "productId": 2,
  "quantity": 1
}
```

## Inn API

### 宿屋で休む

```http
POST /api/players/{playerId}/inn/rest
```

Request:

```json
{
  "areaId": 1
}
```

Response:

```json
{
  "success": true,
  "data": {
    "playerId": 1,
    "gold": 90,
    "units": []
  }
}
```

## Quest API

### クエスト一覧取得

```http
GET /api/players/{playerId}/quests
```

### クエスト報酬受取

```http
POST /api/players/{playerId}/quests/{questId}/reward
```

## Save API

### セーブデータ取得

```http
GET /api/players/{playerId}/saves
```

### セーブデータ保存

```http
POST /api/players/{playerId}/saves/{saveSlotId}
```

Request:

```json
{
  "currentAreaId": 1,
  "positionKey": "village_square"
}
```

## World API

### 宝箱を開ける

```http
POST /api/players/{playerId}/treasure-chests/{chestId}/open
```

### ストーリーフラグ取得

```http
GET /api/players/{playerId}/story-flags
```

## Ranking API

ランキングは初期MVPでは対象外とする。

将来的に1人用RPGとしての基本サイクルができた後に追加する。

### レベルランキング

```http
GET /api/rankings/level
```

### 勝利数ランキング

```http
GET /api/rankings/wins
```

## エラーコード

| エラーコード | 内容 |
| --- | --- |
| PLAYER_NOT_FOUND | プレイヤーが存在しない |
| ENEMY_NOT_FOUND | 敵が存在しない |
| ITEM_NOT_FOUND | アイテムが存在しない |
| WEAPON_NOT_FOUND | 武器が存在しない |
| ARMOR_NOT_FOUND | 防具が存在しない |
| NOT_ENOUGH_GOLD | ゴールドが足りない |
| ITEM_NOT_OWNED | アイテムを所持していない |
| EQUIPMENT_NOT_OWNED | 装備品を所持していない |
| INVALID_BATTLE_RESULT | 戦闘結果が不正 |
| QUEST_NOT_FOUND | クエストが存在しない |
| QUEST_NOT_COMPLETED | クエストが未達成 |
| ALREADY_RECEIVED_REWARD | 報酬受取済み |
| INTERNAL_ERROR | サーバー内部エラー |

## APIとCQRSの分類

| API | 種別 | Handler例 |
| --- | --- | --- |
| `GET /api/health` | Query | 初期段階ではControllerから固定レスポンス |
| `POST /api/players` | Command | `CreatePlayerCommandHandler` |
| `POST /api/players/{playerId}/saves` | Command | `CreateNewGameCommandHandler` |
| `GET /api/players/{playerId}` | Query | `GetPlayerQueryHandler` |
| `GET /api/master/items` | Query | `GetItemsQueryHandler` |
| `GET /api/master/jobs` | Query | `GetJobsQueryHandler` |
| `GET /api/master/equipment` | Query | `GetEquipmentQueryHandler` |
| `GET /api/master/enemies` | Query | `GetEnemiesQueryHandler` |
| `GET /api/master/spells` | Query | `GetSpellsQueryHandler` |
| `GET /api/master/areas` | Query | `GetAreasQueryHandler` |
| `GET /api/players/{playerId}/inventory` | Query | `GetInventoryQueryHandler` |
| `POST /api/players/{playerId}/items/use` | Command | `UseItemCommandHandler` |
| `GET /api/players/{playerId}/units/{unitId}/equipment` | Query | `GetUnitEquipmentQueryHandler` |
| `POST /api/players/{playerId}/units/{unitId}/equipment` | Command | `ChangeUnitEquipmentCommandHandler` |
| `POST /api/battles/start` | Command | `StartBattleCommandHandler` |
| `POST /api/battles/result` | Command | `FinishBattleCommandHandler` |
| `GET /api/shop/products` | Query | `GetShopProductsQueryHandler` |
| `POST /api/shop/purchase` | Command | `PurchaseProductCommandHandler` |
| `POST /api/players/{playerId}/inn/rest` | Command | `RestAtInnCommandHandler` |
| `GET /api/players/{playerId}/quests` | Query | `GetQuestsQueryHandler` |
| `POST /api/players/{playerId}/quests/{questId}/reward` | Command | `ReceiveQuestRewardCommandHandler` |
| `GET /api/players/{playerId}/saves` | Query | `GetSaveDataQueryHandler` |
| `POST /api/players/{playerId}/saves/{saveSlotId}` | Command | `SaveGameCommandHandler` |
| `POST /api/players/{playerId}/treasure-chests/{chestId}/open` | Command | `OpenTreasureChestCommandHandler` |
| `GET /api/players/{playerId}/story-flags` | Query | `GetStoryFlagsQueryHandler` |
