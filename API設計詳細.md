## 目的

このページは、Unityクライアントから呼び出すAPIの詳細仕様をまとめる。

サーバー内部のDDD設計やDB設計は別ページで扱う。

## 共通仕様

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
    "name": "ゆうしゃ",
    "gold": 100,
    "mainUnit": {
      "unitId": 1,
      "name": "ゆうしゃ",
      "job": "HERO",
      "level": 1,
      "exp": 0
    }
  }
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
    "gold": 100,
    "units": [
      {
        "unitId": 1,
        "name": "ゆうしゃ",
        "job": "HERO",
        "level": 1,
        "exp": 0,
        "hp": 30,
        "maxHp": 30,
        "mp": 10,
        "maxMp": 10,
        "baseAttack": 5,
        "baseDefense": 3,
        "baseAgility": 3,
        "totalAttack": 7,
        "totalDefense": 4,
        "totalAgility": 3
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

### 武器一覧取得

```http
GET /api/master/weapons
```

### 防具一覧取得

```http
GET /api/master/armors
```

### 敵一覧取得

```http
GET /api/master/enemies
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
  "headEquipmentId": null,
  "bodyEquipmentId": 5,
  "legsEquipmentId": null,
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
GET /api/players/{playerId}/save
```

### セーブデータ保存

```http
POST /api/players/{playerId}/save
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
