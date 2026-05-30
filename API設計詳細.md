## 目的

このページは、Unityクライアントから呼び出すAPIの詳細仕様をまとめる。

サーバー内部のDDD設計やDB設計は別ページで扱う。
https://github.com/R-production004682/TestRPG_Server/wiki/DB%E8%A8%AD%E8%A8%88%E8%A9%B3%E7%B4%B0

## 共通仕様

### ベースURL

開発環境:

```text
http://localhost:3306/api
```

LAN内の別PCから接続する場合:

```text
http://<APIサーバーPCのIPアドレス>:3306/api
```

### データ形式

JSON。

### 成功レスポンス

```json
{
  "success": true,
  "data": {}
}
```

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
    "level": 1,
    "exp": 0,
    "gold": 100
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
    "level": 1,
    "exp": 0,
    "gold": 100,
    "hp": 30,
    "maxHp": 30,
    "mp": 10,
    "maxMp": 10,
    "baseAttack": 5,
    "baseDefense": 3,
    "totalAttack": 7,
    "totalDefense": 4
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
GET /api/players/{playerId}/equipment
```

### 装備変更

```http
POST /api/players/{playerId}/equipment
```

Request:

```json
{
  "weaponId": 2,
  "armorId": 1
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

## Quest API

### クエスト一覧取得

```http
GET /api/players/{playerId}/quests
```

### クエスト報酬受取

```http
POST /api/players/{playerId}/quests/{questId}/reward
```

## Ranking API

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