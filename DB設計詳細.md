# DB設計詳細

## 目的

このページは、RPGゲーム用DBの設計詳細をまとめる。

DBはMySQLを使用する。

今回のゲームは1人用RPGだが、セーブデータ、キャラクター個体、所持品、装備、戦闘ログをDBで管理し、UnityからはAPI経由で参照・更新する。

## DB基本情報

| 項目 | 値 |
| --- | --- |
| DBMS | MySQL 8.4 |
| DB名 | game_db |
| 文字コード | utf8mb4 |
| 照合順序 | utf8mb4_0900_ai_ci |

## テーブル命名方針

DBの物理テーブル名は単数形にする。

| 接頭辞 | 用途 | 例 |
| --- | --- | --- |
| `user_` | プレイヤーごとに変化するユーザーデータ | `user_player`, `user_unit` |
| `mst_` | ゲーム内で共通利用するマスタデータ | `mst_item`, `mst_enemy` |

DBテーブル名には接頭辞を付けるが、Domainモデル名には接頭辞を付けない。

| DBテーブル | Domainモデル |
| --- | --- |
| `user_player` | `Player` |
| `user_unit` | `Unit` |
| `mst_enemy` | `Enemy` |
| `mst_equipment` | `Equipment` |

## 設計方針

`user_player` はセーブデータの親を表す。

所持金、現在位置、ストーリー進行など、冒険者一行で共有する情報は `user_player` または `user_save_data` に持たせる。

`user_unit` は勇者や仲間キャラクターなどのキャラクター個体を表す。

HP、MP、経験値、職業、基礎ステータスなど、キャラクターごとに異なる情報は `user_unit` に持たせる。

装備は武器、防具、装飾品を別テーブルに分けず、`mst_equipment` に統合する。

所持している装備は `user_equipment`、実際に装備中の状態は `user_unit_equipment` で管理する。

## テーブル一覧

| 区分 | テーブル名 | 説明 |
| --- | --- | --- |
| ユーザーデータ | user_player | セーブデータの親、所持金など |
| ユーザーデータ | user_unit | 勇者、仲間などのキャラクター個体 |
| ユーザーデータ | user_party_slot | 戦闘メンバー、並び順 |
| ユーザーデータ | user_item | プレイヤー所持アイテム |
| ユーザーデータ | user_equipment | プレイヤー所持装備 |
| ユーザーデータ | user_unit_equipment | キャラクターごとの装備状態 |
| ユーザーデータ | user_battle_log | 戦闘履歴 |
| ユーザーデータ | user_purchase_log | 購入履歴 |
| ユーザーデータ | user_quest | プレイヤークエスト進行 |
| ユーザーデータ | user_save_data | セーブデータ |
| ユーザーデータ | user_opened_chest | 宝箱取得状態 |
| ユーザーデータ | user_story_flag | ストーリー進行フラグ |
| マスタデータ | mst_item | アイテムマスタ |
| マスタデータ | mst_equipment | 装備マスタ |
| マスタデータ | mst_enemy | 敵マスタ |
| マスタデータ | mst_level | レベルマスタ |
| マスタデータ | mst_spell | 魔法マスタ |
| マスタデータ | mst_area | エリアマスタ |
| マスタデータ | mst_treasure_chest | 宝箱マスタ |
| マスタデータ | mst_encounter | エンカウントマスタ |
| マスタデータ | mst_quest | クエストマスタ |
| マスタデータ | mst_quest_condition | クエスト条件マスタ |
| マスタデータ | mst_drop_item | 敵ドロップマスタ |

## 定数

Type系のカラムは、基本的に整数値の定数として管理する。

### UserJob

| 定数名 | 値 | 説明 |
| --- | --- | --- |
| WARRIOR | 1 | 戦士 |
| MARTIAL_ARTIST | 2 | 武道家 |
| MAGE | 3 | 魔法使い |
| PRIEST | 4 | 僧侶 |
| MERCHANT | 5 | 商人 |
| THIEF | 6 | 盗賊 |
| SAGE | 7 | 賢者 |
| HERO | 8 | 勇者 |

### EquipmentType

| 定数名 | 値 | 説明 |
| --- | --- | --- |
| WEAPON | 1 | 武器 |
| ARMOR | 2 | 防具 |
| ACCESSORY | 3 | 装飾品 |

### EquipmentSlot

| 定数名 | 値 | 説明 |
| --- | --- | --- |
| WEAPON | 1 | 武器 |
| HEAD | 2 | 頭 |
| BODY | 3 | 体 |
| LEGS | 4 | 足 |
| ACCESSORY | 5 | 装飾品 |

### ItemType

| 定数名 | 値 | 説明 |
| --- | --- | --- |
| HEALING | 1 | HP回復 |
| MP_RECOVERY | 2 | MP回復 |
| STATUS_RECOVERY | 3 | 状態異常回復 |
| QUEST | 4 | クエスト用 |

### EffectType

| 定数名 | 値 | 説明 |
| --- | --- | --- |
| NONE | 0 | 効果なし |
| HP | 1 | HP |
| MP | 2 | MP |
| POISON | 3 | 毒 |
| DAMAGE | 4 | ダメージ |
| HEAL_HP | 5 | HP回復 |

### AreaType

| 定数名 | 値 | 説明 |
| --- | --- | --- |
| TOWN | 1 | 町 |
| FIELD | 2 | フィールド |
| DUNGEON | 3 | ダンジョン |
| BOSS_AREA | 4 | ボスエリア |

### BattleResult

| 定数名 | 値 | 説明 |
| --- | --- | --- |
| WIN | 1 | 勝利 |
| LOSE | 2 | 敗北 |
| ESCAPE | 3 | 逃走 |

### UnitConditionFlag

状態異常はビットフラグで管理する。

| 定数名 | 値 | 説明 |
| --- | --- | --- |
| NONE | 0 | 正常 |
| POISON | 1 | 毒 |
| CURSE | 2 | 呪い |

## テーブル作成順

MVP 1では、以下の順番で作成する。

1. `user_player`
2. `user_unit`
3. `user_party_slot`
4. `mst_enemy`
5. `mst_level`
6. `user_battle_log`
7. `mst_area`
8. `user_save_data`

MVP 2以降で、所持品、装備、ショップ、魔法、クエスト、宝箱を追加する。

## DDL

### user_player

```sql
CREATE TABLE user_player (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(30) NOT NULL,
    gold INT NOT NULL DEFAULT 100,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### user_unit

```sql
CREATE TABLE user_unit (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    player_id BIGINT NOT NULL,
    name VARCHAR(30) NOT NULL,
    lv INT NOT NULL DEFAULT 1,
    job INT NOT NULL,
    exp BIGINT NOT NULL DEFAULT 0,
    hp INT NOT NULL DEFAULT 30,
    max_hp INT NOT NULL DEFAULT 30,
    mp INT NOT NULL DEFAULT 10,
    max_mp INT NOT NULL DEFAULT 10,
    base_atk INT NOT NULL DEFAULT 5,
    base_def INT NOT NULL DEFAULT 3,
    base_agi INT NOT NULL DEFAULT 3,
    evasion_rate INT NOT NULL DEFAULT 0,
    critical_rate INT NOT NULL DEFAULT 0,
    condition_flags INT NOT NULL DEFAULT 0,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_user_unit_player FOREIGN KEY (player_id) REFERENCES user_player(id),
    INDEX idx_user_unit_player_id (player_id)
);
```

`atk` / `def` / `agi` の最終値はDBに保存しない。

装備込みの最終ステータスは、API側で `base_atk` / `base_def` / `base_agi` と装備補正から計算する。

### user_party_slot

```sql
CREATE TABLE user_party_slot (
    player_id BIGINT NOT NULL,
    unit_id BIGINT NOT NULL,
    slot_no TINYINT NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (player_id, slot_no),
    CONSTRAINT fk_user_party_slot_player FOREIGN KEY (player_id) REFERENCES user_player(id),
    CONSTRAINT fk_user_party_slot_unit FOREIGN KEY (unit_id) REFERENCES user_unit(id),
    CONSTRAINT uq_user_party_slot_unit UNIQUE (unit_id)
);
```

`slot_no` は 1〜4 を戦闘メンバーとして扱う。

このテーブルに存在しない `user_unit` は待機中として扱う。

### mst_item

```sql
CREATE TABLE mst_item (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    item_type INT NOT NULL,
    effect_type INT NOT NULL,
    effect_value INT NOT NULL DEFAULT 0,
    price INT NOT NULL DEFAULT 0,
    description VARCHAR(255),
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### user_item

```sql
CREATE TABLE user_item (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    player_id BIGINT NOT NULL,
    item_id BIGINT NOT NULL,
    quantity INT NOT NULL DEFAULT 0,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_user_item_player FOREIGN KEY (player_id) REFERENCES user_player(id),
    CONSTRAINT fk_user_item_item FOREIGN KEY (item_id) REFERENCES mst_item(id),
    CONSTRAINT uq_user_item UNIQUE (player_id, item_id)
);
```

### mst_equipment

```sql
CREATE TABLE mst_equipment (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    equipment_type INT NOT NULL,
    slot_type INT NOT NULL,
    atk INT NOT NULL DEFAULT 0,
    def INT NOT NULL DEFAULT 0,
    agi INT NOT NULL DEFAULT 0,
    price INT NOT NULL DEFAULT 0,
    description VARCHAR(255),
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### user_equipment

```sql
CREATE TABLE user_equipment (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    player_id BIGINT NOT NULL,
    equipment_id BIGINT NOT NULL,
    quantity INT NOT NULL DEFAULT 1,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_user_equipment_player FOREIGN KEY (player_id) REFERENCES user_player(id),
    CONSTRAINT fk_user_equipment_equipment FOREIGN KEY (equipment_id) REFERENCES mst_equipment(id),
    CONSTRAINT uq_user_equipment UNIQUE (player_id, equipment_id)
);
```

### user_unit_equipment

```sql
CREATE TABLE user_unit_equipment (
    unit_id BIGINT PRIMARY KEY,
    weapon_equipment_id BIGINT NULL,
    head_equipment_id BIGINT NULL,
    body_equipment_id BIGINT NULL,
    legs_equipment_id BIGINT NULL,
    accessory_equipment_id BIGINT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_user_unit_equipment_unit FOREIGN KEY (unit_id) REFERENCES user_unit(id),
    CONSTRAINT fk_user_unit_equipment_weapon FOREIGN KEY (weapon_equipment_id) REFERENCES mst_equipment(id),
    CONSTRAINT fk_user_unit_equipment_head FOREIGN KEY (head_equipment_id) REFERENCES mst_equipment(id),
    CONSTRAINT fk_user_unit_equipment_body FOREIGN KEY (body_equipment_id) REFERENCES mst_equipment(id),
    CONSTRAINT fk_user_unit_equipment_legs FOREIGN KEY (legs_equipment_id) REFERENCES mst_equipment(id),
    CONSTRAINT fk_user_unit_equipment_accessory FOREIGN KEY (accessory_equipment_id) REFERENCES mst_equipment(id)
);
```

`user_unit_equipment` は装備マスタの存在は外部キーで保証する。

ただし、「そのプレイヤーが対象の装備を所持しているか」はDB制約だけでは保証しない。

装備変更時は Application 層で `user_equipment` を確認し、所持している装備だけを設定できるようにする。

### mst_enemy

```sql
CREATE TABLE mst_enemy (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    lv INT NOT NULL DEFAULT 1,
    max_hp INT NOT NULL,
    atk INT NOT NULL,
    def INT NOT NULL,
    agi INT NOT NULL DEFAULT 0,
    evasion_rate INT NOT NULL DEFAULT 0,
    critical_rate INT NOT NULL DEFAULT 0,
    exp_reward INT NOT NULL DEFAULT 0,
    gold_reward INT NOT NULL DEFAULT 0,
    area_no INT NOT NULL DEFAULT 1,
    is_boss BOOLEAN NOT NULL DEFAULT FALSE,
    can_escape BOOLEAN NOT NULL DEFAULT TRUE,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### mst_level

```sql
CREATE TABLE mst_level (
    lv INT PRIMARY KEY,
    required_exp BIGINT NOT NULL,
    max_hp INT NOT NULL,
    max_mp INT NOT NULL,
    base_atk INT NOT NULL,
    base_def INT NOT NULL,
    base_agi INT NOT NULL
);
```

### user_battle_log

```sql
CREATE TABLE user_battle_log (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    battle_id VARCHAR(50) NOT NULL,
    player_id BIGINT NOT NULL,
    unit_id BIGINT NULL,
    enemy_id BIGINT NOT NULL,
    result INT NOT NULL,
    turn_count INT NOT NULL DEFAULT 0,
    remaining_hp INT NOT NULL DEFAULT 0,
    exp_gained INT NOT NULL DEFAULT 0,
    gold_gained INT NOT NULL DEFAULT 0,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_user_battle_log_player FOREIGN KEY (player_id) REFERENCES user_player(id),
    CONSTRAINT fk_user_battle_log_unit FOREIGN KEY (unit_id) REFERENCES user_unit(id),
    CONSTRAINT fk_user_battle_log_enemy FOREIGN KEY (enemy_id) REFERENCES mst_enemy(id),
    INDEX idx_user_battle_log_player_id (player_id),
    INDEX idx_user_battle_log_battle_id (battle_id)
);
```

### mst_area

```sql
CREATE TABLE mst_area (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    area_type INT NOT NULL,
    description VARCHAR(255),
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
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
    CONSTRAINT fk_user_save_data_player FOREIGN KEY (player_id) REFERENCES user_player(id),
    CONSTRAINT fk_user_save_data_area FOREIGN KEY (current_area_id) REFERENCES mst_area(id)
);
```

### mst_spell

```sql
CREATE TABLE mst_spell (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    mp_cost INT NOT NULL DEFAULT 0,
    target_type INT NOT NULL,
    effect_type INT NOT NULL,
    effect_value INT NOT NULL DEFAULT 0,
    description VARCHAR(255),
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### mst_encounter

```sql
CREATE TABLE mst_encounter (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    area_id BIGINT NOT NULL,
    enemy_id BIGINT NOT NULL,
    encounter_weight INT NOT NULL DEFAULT 1,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_mst_encounter_area FOREIGN KEY (area_id) REFERENCES mst_area(id),
    CONSTRAINT fk_mst_encounter_enemy FOREIGN KEY (enemy_id) REFERENCES mst_enemy(id)
);
```

### mst_treasure_chest

```sql
CREATE TABLE mst_treasure_chest (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    area_id BIGINT NOT NULL,
    chest_key VARCHAR(50) NOT NULL,
    reward_type INT NOT NULL,
    reward_id BIGINT NULL,
    reward_quantity INT NOT NULL DEFAULT 1,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_mst_treasure_chest_area FOREIGN KEY (area_id) REFERENCES mst_area(id),
    CONSTRAINT uq_mst_treasure_chest_key UNIQUE (area_id, chest_key)
);
```

### user_opened_chest

```sql
CREATE TABLE user_opened_chest (
    player_id BIGINT NOT NULL,
    chest_id BIGINT NOT NULL,
    opened_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (player_id, chest_id),
    CONSTRAINT fk_user_opened_chest_player FOREIGN KEY (player_id) REFERENCES user_player(id),
    CONSTRAINT fk_user_opened_chest_chest FOREIGN KEY (chest_id) REFERENCES mst_treasure_chest(id)
);
```

### user_story_flag

```sql
CREATE TABLE user_story_flag (
    player_id BIGINT NOT NULL,
    flag_key VARCHAR(50) NOT NULL,
    flag_value BOOLEAN NOT NULL DEFAULT TRUE,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (player_id, flag_key),
    CONSTRAINT fk_user_story_flag_player FOREIGN KEY (player_id) REFERENCES user_player(id)
);
```

## 初期データ

### mst_item

```sql
INSERT INTO mst_item (id, name, item_type, effect_type, effect_value, price, description) VALUES
(1, 'やくそう', 1, 1, 20, 20, 'HPを20回復する。'),
(2, '上やくそう', 1, 1, 50, 60, 'HPを50回復する。'),
(3, 'まほうの水', 2, 2, 10, 40, 'MPを10回復する。'),
(4, 'どくけし草', 3, 3, 0, 15, '毒を回復する。');
```

### mst_equipment

```sql
INSERT INTO mst_equipment (id, name, equipment_type, slot_type, atk, def, agi, price, description) VALUES
(1, 'ひのきの棒', 1, 1, 2, 0, 0, 50, '初心者向けの木の棒。'),
(2, '銅の剣', 1, 1, 5, 0, 0, 150, '扱いやすい銅製の剣。'),
(3, '鉄の剣', 1, 1, 10, 0, 0, 500, 'しっかりした鉄製の剣。'),
(4, '布の服', 2, 3, 0, 1, 0, 30, '最低限の防具。'),
(5, '旅人の服', 2, 3, 0, 3, 0, 100, '旅に向いた丈夫な服。'),
(6, '鉄の鎧', 2, 3, 0, 8, 0, 600, '重いが防御力の高い鎧。'),
(7, '怪力の指輪', 3, 5, 3, 0, 0, 200, '攻撃力を高める指輪。'),
(8, '鉄壁の指輪', 3, 5, 0, 2, 0, 200, '防御力を高める指輪。'),
(9, '癒しの指輪', 3, 5, 0, 1, 0, 300, '冒険を助ける不思議な指輪。'),
(10, '不死鳥の涙', 3, 5, 0, 3, 0, 1000, '強い力を秘めた装飾品。');
```

### mst_enemy

```sql
INSERT INTO mst_enemy (id, name, lv, max_hp, atk, def, agi, evasion_rate, critical_rate, exp_reward, gold_reward, area_no, is_boss, can_escape) VALUES
(1, 'スライム', 1, 12, 4, 1, 3, 0, 0, 8, 5, 2, FALSE, TRUE),
(2, 'ゴブリン', 2, 20, 7, 2, 4, 0, 0, 15, 12, 2, FALSE, TRUE),
(3, 'おおこうもり', 3, 26, 9, 3, 8, 5, 0, 22, 18, 3, FALSE, TRUE),
(4, '森のオオカミ', 5, 34, 12, 4, 10, 3, 3, 35, 25, 3, FALSE, TRUE),
(5, 'レアスライム', 5, 10, 5, 12, 20, 20, 0, 500, 1, 3, FALSE, TRUE),
(6, 'ミミック', 6, 50, 15, 5, 5, 0, 5, 50, 80, 3, FALSE, TRUE),
(7, '森の番人', 10, 180, 22, 8, 8, 0, 5, 300, 200, 4, TRUE, FALSE);
```

### mst_area

```sql
INSERT INTO mst_area (id, name, area_type, description) VALUES
(1, 'はじまりの村', 1, '冒険の拠点。回復、買い物、会話、クエスト受注を行う。'),
(2, '村の周辺フィールド', 2, '弱い敵が出現する探索エリア。'),
(3, '古い森', 3, '最初のダンジョン。'),
(4, '森の奥', 4, '森の番人がいる場所。');
```

### mst_spell

```sql
INSERT INTO mst_spell (id, name, mp_cost, target_type, effect_type, effect_value, description) VALUES
(1, 'ホイミ', 3, 1, 5, 30, 'HPを30回復する。'),
(2, 'メラ', 4, 2, 4, 20, '敵1体に小ダメージを与える。'),
(3, 'ギラ', 5, 3, 4, 12, '敵全体に微小ダメージを与える。');
```
