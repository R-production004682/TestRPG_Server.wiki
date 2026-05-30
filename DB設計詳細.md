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

## テーブル命名方針

DBの物理テーブル名は、データの種類が分かりやすいように接頭辞を付ける。

| 接頭辞 | 用途 | 例 |
| --- | --- | --- |
| `user_` | プレイヤーごとに変化するユーザーデータ | `user_players`, `user_battle_logs` |
| `mst_` | ゲーム内で共通利用するマスタデータ | `mst_items`, `mst_enemies` |

DBテーブル名には接頭辞を付けるが、Domainモデル名には接頭辞を付けない。

例:

| DBテーブル | Domainモデル |
| --- | --- |
| `user_players` | `Player` |
| `mst_items` | `Item` |
| `mst_enemies` | `Enemy` |

## テーブル一覧

| 区分 | テーブル名 | 説明 |
| --- | --- | --- |
| ユーザーデータ | user_players | プレイヤー |
| ユーザーデータ | user_player_items | プレイヤー所持アイテム |
| ユーザーデータ | user_player_weapons | プレイヤー所持武器 |
| ユーザーデータ | user_player_armors | プレイヤー所持防具 |
| ユーザーデータ | user_player_equipment | プレイヤー装備 |
| ユーザーデータ | user_battle_logs | 戦闘履歴 |
| ユーザーデータ | user_purchase_logs | 購入履歴 |
| ユーザーデータ | user_player_quests | プレイヤークエスト進行 |
| マスタデータ | mst_items | アイテムマスタ |
| マスタデータ | mst_weapons | 武器マスタ |
| マスタデータ | mst_armors | 防具マスタ |
| マスタデータ | mst_enemies | 敵マスタ |
| マスタデータ | mst_levels | レベルマスタ |
| マスタデータ | mst_quests | クエストマスタ |
| マスタデータ | mst_quest_conditions | クエスト条件マスタ |
| マスタデータ | mst_drop_items | 敵ドロップマスタ |

## テーブル作成順

初期実装では、MVP 1に必要なテーブルから作成する。

1. `user_players`
2. `mst_enemies`
3. `mst_levels`
4. `user_battle_logs`

所持品、装備、ショップ、クエスト関連のテーブルは、MVP 2以降で順次追加する。

## DDL未作成のテーブル

以下のテーブルは設計対象だが、DDLは後続の実装フェーズで追加する。

| テーブル名 | 追加予定 |
| --- | --- |
| user_purchase_logs | MVP 2: ショップ購入 |
| user_player_quests | MVP 3: クエスト進行 |
| mst_quests | MVP 3: クエスト |
| mst_quest_conditions | MVP 3: クエスト条件 |
| mst_drop_items | MVP 2またはMVP 3: 敵ドロップ |

## DDL

### user_players

```sql
CREATE TABLE user_players (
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

### mst_items

```sql
CREATE TABLE mst_items (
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

### mst_weapons

```sql
CREATE TABLE mst_weapons (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    attack INT NOT NULL DEFAULT 0,
    price INT NOT NULL DEFAULT 0,
    description VARCHAR(255),
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### mst_armors

```sql
CREATE TABLE mst_armors (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    defense INT NOT NULL DEFAULT 0,
    price INT NOT NULL DEFAULT 0,
    description VARCHAR(255),
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### user_player_items

```sql
CREATE TABLE user_player_items (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    player_id BIGINT NOT NULL,
    item_id BIGINT NOT NULL,
    quantity INT NOT NULL DEFAULT 0,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_user_player_items_player FOREIGN KEY (player_id) REFERENCES user_players(id),
    CONSTRAINT fk_user_player_items_item FOREIGN KEY (item_id) REFERENCES mst_items(id),
    CONSTRAINT uq_user_player_item UNIQUE (player_id, item_id)
);
```

### user_player_weapons

```sql
CREATE TABLE user_player_weapons (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    player_id BIGINT NOT NULL,
    weapon_id BIGINT NOT NULL,
    quantity INT NOT NULL DEFAULT 1,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_user_player_weapons_player FOREIGN KEY (player_id) REFERENCES user_players(id),
    CONSTRAINT fk_user_player_weapons_weapon FOREIGN KEY (weapon_id) REFERENCES mst_weapons(id),
    CONSTRAINT uq_user_player_weapon UNIQUE (player_id, weapon_id)
);
```

### user_player_armors

```sql
CREATE TABLE user_player_armors (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    player_id BIGINT NOT NULL,
    armor_id BIGINT NOT NULL,
    quantity INT NOT NULL DEFAULT 1,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_user_player_armors_player FOREIGN KEY (player_id) REFERENCES user_players(id),
    CONSTRAINT fk_user_player_armors_armor FOREIGN KEY (armor_id) REFERENCES mst_armors(id),
    CONSTRAINT uq_user_player_armor UNIQUE (player_id, armor_id)
);
```

### user_player_equipment

```sql
CREATE TABLE user_player_equipment (
    player_id BIGINT PRIMARY KEY,
    weapon_id BIGINT NULL,
    armor_id BIGINT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_user_player_equipment_player FOREIGN KEY (player_id) REFERENCES user_players(id),
    CONSTRAINT fk_user_player_equipment_weapon FOREIGN KEY (weapon_id) REFERENCES mst_weapons(id),
    CONSTRAINT fk_user_player_equipment_armor FOREIGN KEY (armor_id) REFERENCES mst_armors(id)
);
```

`user_player_equipment` は `mst_weapons` / `mst_armors` の存在は外部キーで保証する。
ただし、「そのプレイヤーが対象の装備を所持しているか」はDB制約だけでは保証しない。
装備変更時は Application 層で `user_player_weapons` / `user_player_armors` を確認し、所持している装備だけを設定できるようにする。

### mst_enemies

```sql
CREATE TABLE mst_enemies (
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

### user_battle_logs

```sql
CREATE TABLE user_battle_logs (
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
    CONSTRAINT fk_user_battle_logs_player FOREIGN KEY (player_id) REFERENCES user_players(id),
    CONSTRAINT fk_user_battle_logs_enemy FOREIGN KEY (enemy_id) REFERENCES mst_enemies(id),
    INDEX idx_user_battle_logs_player_id (player_id),
    INDEX idx_user_battle_logs_battle_id (battle_id)
);
```

### mst_levels

```sql
CREATE TABLE mst_levels (
    level INT PRIMARY KEY,
    required_exp INT NOT NULL,
    max_hp INT NOT NULL,
    max_mp INT NOT NULL,
    base_attack INT NOT NULL,
    base_defense INT NOT NULL
);
```

## 初期データ

### mst_items

```sql
INSERT INTO mst_items (id, name, item_type, effect_type, effect_value, price, description) VALUES
(1, 'やくそう', 'healing', 'hp', 20, 20, 'HPを20回復する。'),
(2, '上やくそう', 'healing', 'hp', 50, 60, 'HPを50回復する。'),
(3, 'まほうの水', 'mp_recovery', 'mp', 10, 40, 'MPを10回復する。');
```

### mst_weapons

```sql
INSERT INTO mst_weapons (id, name, attack, price, description) VALUES
(1, 'ひのきの棒', 2, 50, '初心者向けの木の棒。'),
(2, '銅の剣', 5, 150, '扱いやすい銅製の剣。'),
(3, '鉄の剣', 10, 500, 'しっかりした鉄製の剣。');
```

### mst_armors

```sql
INSERT INTO mst_armors (id, name, defense, price, description) VALUES
(1, '布の服', 1, 30, '最低限の防具。'),
(2, '旅人の服', 3, 100, '旅に向いた丈夫な服。'),
(3, '鉄の鎧', 8, 600, '重いが防御力の高い鎧。');
```

### mst_enemies

```sql
INSERT INTO mst_enemies (id, name, max_hp, attack, defense, exp_reward, gold_reward, area_no) VALUES
(1, 'スライム', 12, 4, 1, 8, 5, 1),
(2, 'ゴブリン', 20, 7, 2, 15, 12, 1),
(3, 'おおこうもり', 26, 9, 3, 22, 18, 1);
```
