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
| ユーザーデータ | user_save_data | セーブデータ |
| ユーザーデータ | user_opened_chests | 宝箱取得状態 |
| ユーザーデータ | user_story_flags | ストーリー進行フラグ |
| マスタデータ | mst_items | アイテムマスタ |
| マスタデータ | mst_weapons | 武器マスタ |
| マスタデータ | mst_armors | 防具マスタ |
| マスタデータ | mst_enemies | 敵マスタ |
| マスタデータ | mst_levels | レベルマスタ |
| マスタデータ | mst_spells | 魔法マスタ |
| マスタデータ | mst_areas | エリアマスタ |
| マスタデータ | mst_treasure_chests | 宝箱マスタ |
| マスタデータ | mst_encounters | エンカウントマスタ |
| マスタデータ | mst_quests | クエストマスタ |
| マスタデータ | mst_quest_conditions | クエスト条件マスタ |
| マスタデータ | mst_drop_items | 敵ドロップマスタ |

## テーブル作成順

初期実装では、MVP 1に必要なテーブルから作成する。

1. `user_players`
2. `mst_enemies`
3. `mst_levels`
4. `user_battle_logs`
5. `user_save_data`

所持品、装備、ショップ、クエスト関連のテーブルは、MVP 2以降で順次追加する。

## DDL未作成のテーブル

以下のテーブルは設計対象だが、DDLは後続の実装フェーズで追加する。

| テーブル名 | 追加予定 |
| --- | --- |
| user_purchase_logs | MVP 2: ショップ購入 |
| user_player_quests | MVP 3: クエスト進行 |
| user_opened_chests | MVP 3: 宝箱取得状態 |
| user_story_flags | MVP 3: ストーリー進行フラグ |
| mst_spells | MVP 2: 魔法 |
| mst_areas | MVP 2: エリア |
| mst_treasure_chests | MVP 3: 宝箱 |
| mst_encounters | MVP 3: ランダムエンカウント |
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
    armor_type VARCHAR(30) NOT NULL,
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
    head_armor_id BIGINT NULL,
    body_armor_id BIGINT NULL,
    accessory_id BIGINT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_user_player_equipment_player FOREIGN KEY (player_id) REFERENCES user_players(id),
    CONSTRAINT fk_user_player_equipment_weapon FOREIGN KEY (weapon_id) REFERENCES mst_weapons(id),
    CONSTRAINT fk_user_player_equipment_head_armor FOREIGN KEY (head_armor_id) REFERENCES mst_armors(id),
    CONSTRAINT fk_user_player_equipment_body_armor FOREIGN KEY (body_armor_id) REFERENCES mst_armors(id),
    CONSTRAINT fk_user_player_equipment_accessory FOREIGN KEY (accessory_id) REFERENCES mst_armors(id)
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
    level INT NOT NULL DEFAULT 1,
    exp_reward INT NOT NULL,
    gold_reward INT NOT NULL,
    area_no INT NOT NULL DEFAULT 1,
    is_boss BOOLEAN NOT NULL DEFAULT FALSE,
    can_escape BOOLEAN NOT NULL DEFAULT TRUE,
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

### user_save_data

```sql
CREATE TABLE user_save_data (
    player_id BIGINT PRIMARY KEY,
    current_area_id BIGINT NOT NULL,
    position_key VARCHAR(50) NOT NULL,
    saved_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_user_save_data_player FOREIGN KEY (player_id) REFERENCES user_players(id),
    CONSTRAINT fk_user_save_data_area FOREIGN KEY (current_area_id) REFERENCES mst_areas(id)
);
```

### mst_spells

```sql
CREATE TABLE mst_spells (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    mp_cost INT NOT NULL DEFAULT 0,
    target_type VARCHAR(30) NOT NULL,
    effect_type VARCHAR(30) NOT NULL,
    effect_value INT NOT NULL DEFAULT 0,
    description VARCHAR(255),
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### mst_areas

```sql
CREATE TABLE mst_areas (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    area_type VARCHAR(30) NOT NULL,
    description VARCHAR(255),
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### mst_treasure_chests

```sql
CREATE TABLE mst_treasure_chests (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    area_id BIGINT NOT NULL,
    chest_key VARCHAR(50) NOT NULL,
    reward_type VARCHAR(30) NOT NULL,
    reward_id BIGINT NULL,
    reward_quantity INT NOT NULL DEFAULT 1,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_mst_treasure_chests_area FOREIGN KEY (area_id) REFERENCES mst_areas(id),
    CONSTRAINT uq_mst_treasure_chest_key UNIQUE (area_id, chest_key)
);
```

### user_opened_chests

```sql
CREATE TABLE user_opened_chests (
    player_id BIGINT NOT NULL,
    chest_id BIGINT NOT NULL,
    opened_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (player_id, chest_id),
    CONSTRAINT fk_user_opened_chests_player FOREIGN KEY (player_id) REFERENCES user_players(id),
    CONSTRAINT fk_user_opened_chests_chest FOREIGN KEY (chest_id) REFERENCES mst_treasure_chests(id)
);
```

### mst_encounters

```sql
CREATE TABLE mst_encounters (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    area_id BIGINT NOT NULL,
    enemy_id BIGINT NOT NULL,
    encounter_weight INT NOT NULL DEFAULT 1,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_mst_encounters_area FOREIGN KEY (area_id) REFERENCES mst_areas(id),
    CONSTRAINT fk_mst_encounters_enemy FOREIGN KEY (enemy_id) REFERENCES mst_enemies(id)
);
```

### user_story_flags

```sql
CREATE TABLE user_story_flags (
    player_id BIGINT NOT NULL,
    flag_key VARCHAR(50) NOT NULL,
    flag_value BOOLEAN NOT NULL DEFAULT TRUE,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (player_id, flag_key),
    CONSTRAINT fk_user_story_flags_player FOREIGN KEY (player_id) REFERENCES user_players(id)
);
```

## 初期データ

### mst_items

```sql
INSERT INTO mst_items (id, name, item_type, effect_type, effect_value, price, description) VALUES
(1, 'やくそう', 'healing', 'hp', 20, 20, 'HPを20回復する。'),
(2, '上やくそう', 'healing', 'hp', 50, 60, 'HPを50回復する。'),
(3, 'まほうの水', 'mp_recovery', 'mp', 10, 40, 'MPを10回復する。'),
(4, 'どくけし草', 'status_recovery', 'poison', 0, 15, '毒を回復する。');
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
INSERT INTO mst_armors (id, name, armor_type, defense, price, description) VALUES
(1, '布の服', 'body', 1, 30, '最低限の防具。'),
(2, '旅人の服', 'body', 3, 100, '旅に向いた丈夫な服。'),
(3, '鉄の鎧', 'body', 8, 600, '重いが防御力の高い鎧。'),
(4, '怪力の指輪', 'accessory', 0, 200, '攻撃力を高める指輪。'),
(5, '鉄壁の指輪', 'accessory', 2, 200, '防御力を高める指輪。'),
(6, '癒しの指輪', 'accessory', 1, 300, '冒険を助ける不思議な指輪。'),
(7, '不死鳥の涙', 'accessory', 3, 1000, '強い力を秘めた装飾品。');
```

### mst_enemies

```sql
INSERT INTO mst_enemies (id, name, max_hp, attack, defense, level, exp_reward, gold_reward, area_no, is_boss, can_escape) VALUES
(1, 'スライム', 12, 4, 1, 1, 8, 5, 1, FALSE, TRUE),
(2, 'ゴブリン', 20, 7, 2, 2, 15, 12, 1, FALSE, TRUE),
(3, 'おおこうもり', 26, 9, 3, 3, 22, 18, 2, FALSE, TRUE),
(4, '森のオオカミ', 34, 12, 4, 5, 35, 25, 2, FALSE, TRUE),
(5, 'レアスライム', 10, 5, 12, 5, 500, 1, 2, FALSE, TRUE),
(6, 'ミミック', 50, 15, 5, 6, 50, 80, 2, FALSE, TRUE),
(7, '森の番人', 180, 22, 8, 10, 300, 200, 3, TRUE, FALSE);
```

### mst_spells

```sql
INSERT INTO mst_spells (id, name, mp_cost, target_type, effect_type, effect_value, description) VALUES
(1, 'ホイミ', 3, 'self', 'heal_hp', 30, 'HPを30回復する。'),
(2, 'メラ', 4, 'single_enemy', 'damage', 20, '敵1体に小ダメージを与える。'),
(3, 'ギラ', 5, 'all_enemies', 'damage', 12, '敵全体に微小ダメージを与える。');
```

### mst_areas

```sql
INSERT INTO mst_areas (id, name, area_type, description) VALUES
(1, 'はじまりの村', 'town', '冒険の拠点。回復、買い物、会話、クエスト受注を行う。'),
(2, '村の周辺フィールド', 'field', '弱い敵が出現する探索エリア。'),
(3, '古い森', 'dungeon', '最初のダンジョン。'),
(4, '森の奥', 'boss_area', '森の番人がいる場所。');
```

### mst_encounters

```sql
INSERT INTO mst_encounters (area_id, enemy_id, encounter_weight) VALUES
(2, 1, 70),
(2, 2, 30),
(3, 3, 45),
(3, 4, 35),
(3, 5, 5),
(3, 6, 10);
```
