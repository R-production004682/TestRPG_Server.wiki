# DB設計詳細

## 目的

このページは、RPGゲーム用DBの設計詳細をまとめる。

DBはMySQLを使用する。

## DB基本情報

| 項目 | 値 |
| --- | --- |
| DBMS | MySQL 8.4 |
| DB名 | game_db |
| 文字コード | utf8mb4 |
| 照合順序 | utf8mb4_0900_ai_ci |

## テーブル一覧

| 区分 | テーブル名 | 説明 |
| --- | --- | --- |
| ユーザーデータ | players | プレイヤー |
| ユーザーデータ | player_items | プレイヤー所持アイテム |
| ユーザーデータ | player_weapons | プレイヤー所持武器 |
| ユーザーデータ | player_armors | プレイヤー所持防具 |
| ユーザーデータ | player_equipment | プレイヤー装備 |
| ユーザーデータ | battle_logs | 戦闘履歴 |
| ユーザーデータ | purchase_logs | 購入履歴 |
| ユーザーデータ | player_quests | プレイヤークエスト進行 |
| マスタデータ | items | アイテムマスタ |
| マスタデータ | weapons | 武器マスタ |
| マスタデータ | armors | 防具マスタ |
| マスタデータ | enemies | 敵マスタ |
| マスタデータ | level_master | レベルマスタ |
| マスタデータ | quests | クエストマスタ |
| マスタデータ | quest_conditions | クエスト条件マスタ |
| マスタデータ | drop_items | 敵ドロップマスタ |

## テーブル作成順

初期実装では、MVP 1に必要なテーブルから作成する。

1. `players`
2. `enemies`
3. `level_master`
4. `battle_logs`

所持品、装備、ショップ、クエスト関連のテーブルは、MVP 2以降で順次追加する。

## DDL未作成のテーブル

以下のテーブルは設計対象だが、DDLは後続の実装フェーズで追加する。

| テーブル名 | 追加予定 |
| --- | --- |
| purchase_logs | MVP 2: ショップ購入 |
| player_quests | MVP 3: クエスト進行 |
| quests | MVP 3: クエスト |
| quest_conditions | MVP 3: クエスト条件 |
| drop_items | MVP 2またはMVP 3: 敵ドロップ |

## DDL

### players

```sql
CREATE TABLE players (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(20) NOT NULL,
    level INT NOT NULL DEFAULT 1,
    exp INT NOT NULL DEFAULT 0,
    gold INT NOT NULL DEFAULT 100,
    max_hp INT NOT NULL DEFAULT 30,
    current_hp INT NOT NULL DEFAULT 30,
    max_mp INT NOT NULL DEFAULT 10,
    current_mp INT NOT NULL DEFAULT 10,
    base_attack INT NOT NULL DEFAULT 5,
    base_defense INT NOT NULL DEFAULT 3,
    total_wins INT NOT NULL DEFAULT 0,
    total_losses INT NOT NULL DEFAULT 0,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### items

```sql
CREATE TABLE items (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    item_type VARCHAR(30) NOT NULL,
    effect_type VARCHAR(30) NOT NULL,
    effect_value INT NOT NULL DEFAULT 0,
    price INT NOT NULL DEFAULT 0,
    description VARCHAR(255),
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### weapons

```sql
CREATE TABLE weapons (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    attack INT NOT NULL DEFAULT 0,
    price INT NOT NULL DEFAULT 0,
    description VARCHAR(255),
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### armors

```sql
CREATE TABLE armors (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    defense INT NOT NULL DEFAULT 0,
    price INT NOT NULL DEFAULT 0,
    description VARCHAR(255),
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### player_items

```sql
CREATE TABLE player_items (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    player_id BIGINT NOT NULL,
    item_id BIGINT NOT NULL,
    quantity INT NOT NULL DEFAULT 0,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_player_items_player FOREIGN KEY (player_id) REFERENCES players(id),
    CONSTRAINT fk_player_items_item FOREIGN KEY (item_id) REFERENCES items(id),
    CONSTRAINT uq_player_item UNIQUE (player_id, item_id)
);
```

### player_weapons

```sql
CREATE TABLE player_weapons (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    player_id BIGINT NOT NULL,
    weapon_id BIGINT NOT NULL,
    quantity INT NOT NULL DEFAULT 1,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_player_weapons_player FOREIGN KEY (player_id) REFERENCES players(id),
    CONSTRAINT fk_player_weapons_weapon FOREIGN KEY (weapon_id) REFERENCES weapons(id),
    CONSTRAINT uq_player_weapon UNIQUE (player_id, weapon_id)
);
```

### player_armors

```sql
CREATE TABLE player_armors (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    player_id BIGINT NOT NULL,
    armor_id BIGINT NOT NULL,
    quantity INT NOT NULL DEFAULT 1,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_player_armors_player FOREIGN KEY (player_id) REFERENCES players(id),
    CONSTRAINT fk_player_armors_armor FOREIGN KEY (armor_id) REFERENCES armors(id),
    CONSTRAINT uq_player_armor UNIQUE (player_id, armor_id)
);
```

### player_equipment

```sql
CREATE TABLE player_equipment (
    player_id BIGINT PRIMARY KEY,
    weapon_id BIGINT NULL,
    armor_id BIGINT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_player_equipment_player FOREIGN KEY (player_id) REFERENCES players(id),
    CONSTRAINT fk_player_equipment_weapon FOREIGN KEY (weapon_id) REFERENCES weapons(id),
    CONSTRAINT fk_player_equipment_armor FOREIGN KEY (armor_id) REFERENCES armors(id)
);
```

`player_equipment` は `weapons` / `armors` の存在は外部キーで保証する。
ただし、「そのプレイヤーが対象の装備を所持しているか」はDB制約だけでは保証しない。
装備変更時は Application 層で `player_weapons` / `player_armors` を確認し、所持している装備だけを設定できるようにする。

### enemies

```sql
CREATE TABLE enemies (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    max_hp INT NOT NULL,
    attack INT NOT NULL,
    defense INT NOT NULL,
    exp_reward INT NOT NULL,
    gold_reward INT NOT NULL,
    area_no INT NOT NULL DEFAULT 1,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### battle_logs

```sql
CREATE TABLE battle_logs (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    battle_id VARCHAR(50) NOT NULL,
    player_id BIGINT NOT NULL,
    enemy_id BIGINT NOT NULL,
    result VARCHAR(20) NOT NULL,
    turn_count INT NOT NULL DEFAULT 0,
    remaining_hp INT NOT NULL DEFAULT 0,
    exp_gained INT NOT NULL DEFAULT 0,
    gold_gained INT NOT NULL DEFAULT 0,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_battle_logs_player FOREIGN KEY (player_id) REFERENCES players(id),
    CONSTRAINT fk_battle_logs_enemy FOREIGN KEY (enemy_id) REFERENCES enemies(id),
    INDEX idx_battle_logs_player_id (player_id),
    INDEX idx_battle_logs_battle_id (battle_id)
);
```

### level_master

```sql
CREATE TABLE level_master (
    level INT PRIMARY KEY,
    required_exp INT NOT NULL,
    max_hp INT NOT NULL,
    max_mp INT NOT NULL,
    base_attack INT NOT NULL,
    base_defense INT NOT NULL
);
```

## 初期データ

### items

```sql
INSERT INTO items (id, name, item_type, effect_type, effect_value, price, description) VALUES
(1, 'やくそう', 'healing', 'hp', 20, 20, 'HPを20回復する。'),
(2, '上やくそう', 'healing', 'hp', 50, 60, 'HPを50回復する。'),
(3, 'まほうの水', 'mp_recovery', 'mp', 10, 40, 'MPを10回復する。');
```

### weapons

```sql
INSERT INTO weapons (id, name, attack, price, description) VALUES
(1, 'ひのきの棒', 2, 50, '初心者向けの木の棒。'),
(2, '銅の剣', 5, 150, '扱いやすい銅製の剣。'),
(3, '鉄の剣', 10, 500, 'しっかりした鉄製の剣。');
```

### armors

```sql
INSERT INTO armors (id, name, defense, price, description) VALUES
(1, '布の服', 1, 30, '最低限の防具。'),
(2, '旅人の服', 3, 100, '旅に向いた丈夫な服。'),
(3, '鉄の鎧', 8, 600, '重いが防御力の高い鎧。');
```

### enemies

```sql
INSERT INTO enemies (id, name, max_hp, attack, defense, exp_reward, gold_reward, area_no) VALUES
(1, 'スライム', 12, 4, 1, 8, 5, 1),
(2, 'ゴブリン', 20, 7, 2, 15, 12, 1),
(3, 'おおこうもり', 26, 9, 3, 22, 18, 1);
```
