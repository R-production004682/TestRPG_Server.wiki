# DB設計詳細

## 目的

このページは、コンシューマ向けターン制コマンドRPGで使用するMySQLの設計詳細をまとめる。

Googleスプレッドシート上のテーブル定義をレビューし、小規模開発に適したデータ型、正規化、制約、INDEXへ調整した内容を正とする。

## DB基本情報

| 項目 | 値 |
| --- | --- |
| DBMS | MySQL 8.4 |
| DB名 | game_db |
| 文字コード | utf8mb4 |
| 照合順序 | utf8mb4_0900_ai_ci |

## 命名・データ型方針

- テーブル名は単数形にする
- ユーザーデータには `user_`、マスタデータには `mst_` を付ける
- 主キー・外部キーは、小規模開発に十分な `INT UNSIGNED` を使用する
- 種別・フラグは `TINYINT UNSIGNED` を使用する
- 所持数は `SMALLINT UNSIGNED` を使用する
- ゴールド・経験値・能力値は `INT UNSIGNED` を使用する
- 割合は整数のパーセント値として管理する。例: `5` は5%
- 日時は `DATETIME` を使用する
- DBテーブル名とDomainモデル名は完全一致させない

## レビュー結果

### 採用した設計

- `user_player` と `user_unit` を分離する
- 所持金はキャラクター単位ではなく `user_player` で共有する
- 武器、防具、装飾品は `mst_equipment` に統合する
- 所持装備と装備中の状態は `user_equipment` / `user_unit_equipment` に分離する
- 敵の出現場所と編成は、エンカウント編成マスタで管理する
- 複数セーブスロットは `user_save_data` の複合主キーで管理する

### 修正した重要項目

| 対象 | 修正内容 | 理由 |
| --- | --- | --- |
| セーブスロット | `user_save_data` をセーブ単位のルートにし、可変ゲーム状態を `save_data_id` で紐付ける | 複数セーブスロット間で所持金・仲間・所持品が共有されることを防ぐ |
| `user_unit.job_id` | `mst_job.id` への外部キーとINDEXを追加 | 存在しない職業を防止する |
| `user_unit` | `max_hp`, `max_mp`, `base_atk`, `base_def`, `base_agi` を削除 | `mst_level` と `mst_job` から算出可能なため |
| `mst_level.required_exp` | `VARCHAR(50)` から `INT UNSIGNED` に変更 | 経験値は数値比較・計算を行うため |
| `mst_job.cri_rate` | `critical_rate` に変更 | 他テーブルのカラム名と表記を統一する |
| `mst_enemy.area_no` | 削除 | 出現エリアをエンカウント編成側で管理し、二重管理を防ぐ |
| `mst_area.encounter_id` | 削除 | エリアから編成を1件指定せず、編成パターン側からエリアを参照する |
| `mst_enemy_encounter_pattern` | `area_id` 外部キーを追加 | エリアと出現編成を1対多で表現する |
| `mst_enemy_encounter_pattern_member` | `(pattern_id, enemy_id)` にユニーク制約を追加 | 同一編成内で同じ敵が重複登録されることを防ぐ |
| `user_party_slot` | `(player_id, unit_id)` の複合外部キーを追加 | 別プレイヤーのユニット混入をDBで防ぐ |
| `user_save_data.player_id` | `user_player.id` への外部キーを追加 | 存在しないプレイヤーのセーブデータを防ぐ |
| `user_unit_equipment` | 所持確認・スロット一致確認はApplication層で行う | 外部キーだけでは所有関係と装備部位を保証できない |
| `mst_enemy_encounter_pattern_mem` | 物理名を `mst_enemy_encounter_pattern_member` に統一 | 省略名と実テーブル名の不一致をなくす |
| 装備サンプル | 盾の `equipment_type` を `ARMOR` に修正 | 盾は武器種別ではなく防具種別 |
| 敵サンプル | ボスの `enemy_type` / `escape_type` 定数表記を修正 | 数値と定数名の不一致をなくす |

## テーブル一覧

### 作成済み・レビュー済み

| 区分 | テーブル名 | 説明 |
| --- | --- | --- |
| ユーザーデータ | user_player | プレイヤープロフィール |
| ユーザーデータ | user_unit | 勇者・仲間キャラクター |
| ユーザーデータ | user_party_slot | パーティ編成 |
| ユーザーデータ | user_item | 所持アイテム |
| ユーザーデータ | user_equipment | 所持装備 |
| ユーザーデータ | user_unit_equipment | ユニットの装備状態 |
| ユーザーデータ | user_save_data | セーブスロット・現在位置 |
| マスタデータ | mst_job | 職業 |
| マスタデータ | mst_item | アイテム |
| マスタデータ | mst_equipment | 装備 |
| マスタデータ | mst_level | レベル別能力値 |
| マスタデータ | mst_area | エリア |
| マスタデータ | mst_enemy | 敵 |
| マスタデータ | mst_enemy_encounter_pattern | エリア別敵編成パターン |
| マスタデータ | mst_enemy_encounter_pattern_member | 敵編成メンバー |

### 今後作成するテーブル

| テーブル名 | 説明 |
| --- | --- |
| mst_spell | 魔法マスタ |
| mst_treasure_chest | 宝箱マスタ |
| user_opened_chest | 宝箱取得状態 |
| user_battle_log | 戦闘履歴 |
| mst_drop_item | 敵ドロップ |
| mst_quest | クエスト |
| mst_quest_condition | クエスト条件 |
| user_quest | クエスト進行 |
| user_story_flag | ストーリー進行 |

## リレーション概要

```text
user_player 1 --- N user_save_data
user_save_data 1 --- N user_unit
user_save_data 1 --- N user_party_slot
user_save_data 1 --- N user_item
user_save_data 1 --- N user_equipment

mst_job 1 --- N user_unit
user_unit 1 --- 0..1 user_party_slot
user_unit 1 --- 0..1 user_unit_equipment

mst_item 1 --- N user_item
mst_equipment 1 --- N user_equipment

mst_area 1 --- N mst_enemy_encounter_pattern
mst_enemy_encounter_pattern 1 --- N mst_enemy_encounter_pattern_member
mst_enemy 1 --- N mst_enemy_encounter_pattern_member
```

## 定数

### CharacterType

| 定数名 | 値 | 説明 |
| --- | --- | --- |
| MAIN_UNIT | 1 | 主人公 |
| REGULAR_UNIT | 2 | 一般の仲間 |
| GUEST_UNIT | 3 | ゲスト |

### EquipmentType

| 定数名 | 値 | 説明 |
| --- | --- | --- |
| WEAPON | 1 | 武器 |
| ARMOR | 2 | 防具 |
| ACCESSORY | 3 | 装飾品 |

### EquipmentSlotType

| 定数名 | 値 | 説明 |
| --- | --- | --- |
| WEAPON | 1 | 武器 |
| SHIELD | 2 | 盾 |
| HEAD | 3 | 頭 |
| BODY | 4 | 体 |
| ACCESSORY | 5 | 装飾品 |

### ItemType

| 定数名 | 値 | 説明 |
| --- | --- | --- |
| CONSUMABLE | 1 | 消費アイテム |
| MATERIAL | 2 | 素材・換金アイテム |
| KEY_ITEM | 3 | 重要アイテム |

### EffectType

| 定数名 | 値 | 説明 |
| --- | --- | --- |
| HP_RECOVERY | 1 | HP回復 |
| MP_RECOVERY | 2 | MP回復 |
| STATUS_RECOVERY | 3 | 状態異常回復 |
| REVIVAL | 4 | 蘇生 |
| KEY_ITEM | 5 | 重要アイテム |
| VALUABLE | 6 | 売却用アイテム |

### AreaType

| 定数名 | 値 | 説明 |
| --- | --- | --- |
| TOWN | 1 | 町 |
| FIELD | 2 | フィールド |
| DUNGEON | 3 | ダンジョン |
| BOSS_AREA | 4 | ボスエリア |
| HIDE_AREA | 5 | 隠しエリア |

### EnemyType

| 定数名 | 値 | 説明 |
| --- | --- | --- |
| NORMAL | 1 | 通常敵 |
| RARE | 2 | レア敵 |
| BOSS | 3 | ボス |
| SUPER_BOSS | 4 | 裏ボス |

### EscapeType

| 定数名 | 値 | 説明 |
| --- | --- | --- |
| NORMAL | 1 | 通常の逃走成功率 |
| EASE | 2 | 逃走しやすい |
| HARD | 3 | 逃走しにくい |
| IMPOSSIBLE | 4 | 逃走不可 |

### ConditionFlags

状態異常はビットフラグで管理する。

| 定数名 | 値 | 説明 |
| --- | --- | --- |
| NONE | 0 | 正常 |
| DEAD | 1 | 戦闘不能 |
| POISON | 2 | 毒 |
| PARALYSIS | 4 | 麻痺 |
| SLEEP | 8 | 睡眠 |
| SILENCE | 16 | 沈黙 |
| DARK | 32 | 暗闇 |
| CONFUSE | 64 | 混乱 |
| STONE | 128 | 石化 |

## DDL

### user_player

```sql
CREATE TABLE user_player (
    id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(30) NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

`user_player` はプロフィールを表し、セーブごとに変化するゲーム状態は持たない。

### mst_job

```sql
CREATE TABLE mst_job (
    id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    hp_rate SMALLINT UNSIGNED NOT NULL DEFAULT 100,
    mp_rate SMALLINT UNSIGNED NOT NULL DEFAULT 100,
    atk_rate SMALLINT UNSIGNED NOT NULL DEFAULT 100,
    def_rate SMALLINT UNSIGNED NOT NULL DEFAULT 100,
    agi_rate SMALLINT UNSIGNED NOT NULL DEFAULT 100,
    critical_rate TINYINT UNSIGNED NOT NULL DEFAULT 0,
    description VARCHAR(255) NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT uq_mst_job_name UNIQUE (name)
);
```

`critical_rate` は倍率ではなく、職業による基本会心率として扱う。

### user_unit

```sql
CREATE TABLE user_unit (
    id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
    save_data_id INT UNSIGNED NOT NULL,
    job_id INT UNSIGNED NOT NULL,
    character_type TINYINT UNSIGNED NOT NULL,
    name VARCHAR(30) NOT NULL,
    lv TINYINT UNSIGNED NOT NULL DEFAULT 1,
    exp INT UNSIGNED NOT NULL DEFAULT 0,
    hp INT UNSIGNED NOT NULL DEFAULT 30,
    mp INT UNSIGNED NOT NULL DEFAULT 10,
    evasion_rate TINYINT UNSIGNED NOT NULL DEFAULT 0,
    critical_rate TINYINT UNSIGNED NOT NULL DEFAULT 0,
    condition_flags INT UNSIGNED NOT NULL DEFAULT 0,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_user_unit_save_data FOREIGN KEY (save_data_id) REFERENCES user_save_data(id),
    CONSTRAINT fk_user_unit_job FOREIGN KEY (job_id) REFERENCES mst_job(id),
    CONSTRAINT uq_user_unit_save_unit UNIQUE (save_data_id, id),
    INDEX idx_user_unit_save_data_id (save_data_id),
    INDEX idx_user_unit_job_id (job_id)
);
```

最大HP、最大MP、基礎攻撃力、基礎防御力、基礎素早さは `mst_level` と `mst_job` から動的計算する。

将来、種やイベントによる永続能力上昇を追加する場合は、`user_unit` に重複保存せず `user_unit_stat_bonus` の追加を検討する。

### user_party_slot

```sql
CREATE TABLE user_party_slot (
    save_data_id INT UNSIGNED NOT NULL,
    slot_no TINYINT UNSIGNED NOT NULL,
    unit_id INT UNSIGNED NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (save_data_id, slot_no),
    CONSTRAINT uq_user_party_slot_unit UNIQUE (unit_id),
    CONSTRAINT fk_user_party_slot_save_data FOREIGN KEY (save_data_id) REFERENCES user_save_data(id),
    CONSTRAINT fk_user_party_slot_unit_owner
        FOREIGN KEY (save_data_id, unit_id) REFERENCES user_unit(save_data_id, id)
);
```

複合外部キーにより、別セーブデータが所有するユニットをパーティへ配置できないようにする。

### mst_item

```sql
CREATE TABLE mst_item (
    id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    item_type TINYINT UNSIGNED NOT NULL,
    effect_type TINYINT UNSIGNED NOT NULL,
    effect_value INT UNSIGNED NOT NULL DEFAULT 0,
    price INT UNSIGNED NOT NULL DEFAULT 0,
    description VARCHAR(255) NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT uq_mst_item_name UNIQUE (name)
);
```

### user_item

```sql
CREATE TABLE user_item (
    id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
    save_data_id INT UNSIGNED NOT NULL,
    item_id INT UNSIGNED NOT NULL,
    num SMALLINT UNSIGNED NOT NULL DEFAULT 0,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT uq_user_item UNIQUE (save_data_id, item_id),
    CONSTRAINT fk_user_item_save_data FOREIGN KEY (save_data_id) REFERENCES user_save_data(id),
    CONSTRAINT fk_user_item_item FOREIGN KEY (item_id) REFERENCES mst_item(id),
    INDEX idx_user_item_item_id (item_id)
);
```

### mst_equipment

```sql
CREATE TABLE mst_equipment (
    id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    equipment_type TINYINT UNSIGNED NOT NULL,
    slot_type TINYINT UNSIGNED NOT NULL,
    atk INT UNSIGNED NOT NULL DEFAULT 0,
    def INT UNSIGNED NOT NULL DEFAULT 0,
    agi INT UNSIGNED NOT NULL DEFAULT 0,
    price INT UNSIGNED NOT NULL DEFAULT 0,
    description VARCHAR(255) NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT uq_mst_equipment_name UNIQUE (name),
    INDEX idx_mst_equipment_type_slot (equipment_type, slot_type)
);
```

盾は `EquipmentType.ARMOR`、`EquipmentSlotType.SHIELD` として登録する。

### user_equipment

```sql
CREATE TABLE user_equipment (
    id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
    save_data_id INT UNSIGNED NOT NULL,
    equipment_id INT UNSIGNED NOT NULL,
    num SMALLINT UNSIGNED NOT NULL DEFAULT 0,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT uq_user_equipment UNIQUE (save_data_id, equipment_id),
    CONSTRAINT fk_user_equipment_save_data FOREIGN KEY (save_data_id) REFERENCES user_save_data(id),
    CONSTRAINT fk_user_equipment_equipment FOREIGN KEY (equipment_id) REFERENCES mst_equipment(id),
    INDEX idx_user_equipment_equipment_id (equipment_id)
);
```

### user_unit_equipment

```sql
CREATE TABLE user_unit_equipment (
    unit_id INT UNSIGNED PRIMARY KEY,
    weapon_equipment_id INT UNSIGNED NULL,
    shield_equipment_id INT UNSIGNED NULL,
    head_equipment_id INT UNSIGNED NULL,
    body_equipment_id INT UNSIGNED NULL,
    accessory_equipment_id INT UNSIGNED NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_user_unit_equipment_unit FOREIGN KEY (unit_id) REFERENCES user_unit(id),
    CONSTRAINT fk_user_unit_equipment_weapon FOREIGN KEY (weapon_equipment_id) REFERENCES mst_equipment(id),
    CONSTRAINT fk_user_unit_equipment_shield FOREIGN KEY (shield_equipment_id) REFERENCES mst_equipment(id),
    CONSTRAINT fk_user_unit_equipment_head FOREIGN KEY (head_equipment_id) REFERENCES mst_equipment(id),
    CONSTRAINT fk_user_unit_equipment_body FOREIGN KEY (body_equipment_id) REFERENCES mst_equipment(id),
    CONSTRAINT fk_user_unit_equipment_accessory FOREIGN KEY (accessory_equipment_id) REFERENCES mst_equipment(id)
);
```

装備変更Commandでは、以下をApplication層で検証する。

- プレイヤーが対象装備を所持している
- 装備数を超えて複数ユニットへ装備していない
- 装備品の `slot_type` が変更対象スロットと一致する

### mst_level

```sql
CREATE TABLE mst_level (
    lv TINYINT UNSIGNED PRIMARY KEY,
    required_exp INT UNSIGNED NOT NULL,
    max_hp INT UNSIGNED NOT NULL,
    max_mp INT UNSIGNED NOT NULL,
    base_atk INT UNSIGNED NOT NULL DEFAULT 0,
    base_def INT UNSIGNED NOT NULL DEFAULT 0,
    base_agi INT UNSIGNED NOT NULL DEFAULT 0,
    CONSTRAINT uq_mst_level_required_exp UNIQUE (required_exp)
);
```

### mst_area

```sql
CREATE TABLE mst_area (
    id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    area_type TINYINT UNSIGNED NOT NULL,
    description VARCHAR(255) NOT NULL,
    map_asset_name VARCHAR(100) NOT NULL,
    bgm_asset_name VARCHAR(100) NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT uq_mst_area_name UNIQUE (name),
    CONSTRAINT uq_mst_area_map_asset_name UNIQUE (map_asset_name),
    INDEX idx_mst_area_type (area_type)
);
```

敵が出ないエリアを `encounter_id = 0` で表現せず、対応する `mst_enemy_encounter_pattern` が存在しない状態として表現する。

### mst_enemy

```sql
CREATE TABLE mst_enemy (
    id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    lv TINYINT UNSIGNED NOT NULL,
    max_hp INT UNSIGNED NOT NULL,
    atk INT UNSIGNED NOT NULL,
    def INT UNSIGNED NOT NULL,
    agi INT UNSIGNED NOT NULL,
    evasion_rate TINYINT UNSIGNED NOT NULL DEFAULT 0,
    critical_rate TINYINT UNSIGNED NOT NULL DEFAULT 0,
    exp_reward INT UNSIGNED NOT NULL DEFAULT 0,
    gold_reward INT UNSIGNED NOT NULL DEFAULT 0,
    enemy_type TINYINT UNSIGNED NOT NULL DEFAULT 1,
    escape_type TINYINT UNSIGNED NOT NULL DEFAULT 1,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT uq_mst_enemy_name UNIQUE (name),
    INDEX idx_mst_enemy_type (enemy_type)
);
```

敵は複数エリアに出現できるため、`mst_enemy` 自身にはエリアIDを持たせない。

### mst_enemy_encounter_pattern

```sql
CREATE TABLE mst_enemy_encounter_pattern (
    id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
    area_id INT UNSIGNED NOT NULL,
    pattern_name VARCHAR(50) NOT NULL,
    weight SMALLINT UNSIGNED NOT NULL DEFAULT 10,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT uq_mst_enemy_encounter_pattern UNIQUE (area_id, pattern_name),
    CONSTRAINT fk_mst_enemy_encounter_pattern_area FOREIGN KEY (area_id) REFERENCES mst_area(id),
    INDEX idx_mst_enemy_encounter_pattern_area_id (area_id)
);
```

`weight` は割合そのものではなく抽選時の相対的な重みとして扱う。合計100である必要はない。

### mst_enemy_encounter_pattern_member

```sql
CREATE TABLE mst_enemy_encounter_pattern_member (
    id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
    pattern_id INT UNSIGNED NOT NULL,
    enemy_id INT UNSIGNED NOT NULL,
    enemy_count TINYINT UNSIGNED NOT NULL DEFAULT 1,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT uq_mst_enemy_encounter_pattern_member UNIQUE (pattern_id, enemy_id),
    CONSTRAINT fk_mst_enemy_encounter_pattern_member_pattern
        FOREIGN KEY (pattern_id) REFERENCES mst_enemy_encounter_pattern(id),
    CONSTRAINT fk_mst_enemy_encounter_pattern_member_enemy
        FOREIGN KEY (enemy_id) REFERENCES mst_enemy(id),
    INDEX idx_mst_enemy_encounter_pattern_member_enemy_id (enemy_id)
);
```

### user_save_data

```sql
CREATE TABLE user_save_data (
    id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
    player_id INT UNSIGNED NOT NULL,
    save_slot_id TINYINT UNSIGNED NOT NULL,
    gold INT UNSIGNED NOT NULL DEFAULT 100,
    current_area_id INT UNSIGNED NOT NULL,
    pos_x FLOAT NOT NULL DEFAULT 0,
    pos_y FLOAT NOT NULL DEFAULT 0,
    pos_z FLOAT NOT NULL DEFAULT 0,
    rot_y FLOAT NOT NULL DEFAULT 0,
    position_key VARCHAR(100) NULL,
    saved_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT uq_user_save_data_slot UNIQUE (player_id, save_slot_id),
    CONSTRAINT fk_user_save_data_player FOREIGN KEY (player_id) REFERENCES user_player(id),
    CONSTRAINT fk_user_save_data_area FOREIGN KEY (current_area_id) REFERENCES mst_area(id),
    INDEX idx_user_save_data_area_id (current_area_id)
);
```

`save_slot_id` は手動セーブを `1`〜`3`、オートセーブを `99` とする。値域はApplication層で検証する。

所持金、ユニット、パーティ、所持品、装備などの可変ゲーム状態は `user_save_data.id` に紐付ける。

## 作成順

1. `user_player`
2. `mst_job`
3. `mst_item`
4. `mst_equipment`
5. `mst_level`
6. `mst_area`
7. `mst_enemy`
8. `mst_enemy_encounter_pattern`
9. `mst_enemy_encounter_pattern_member`
10. `user_save_data`
11. `user_unit`
12. `user_party_slot`
13. `user_item`
14. `user_equipment`
15. `user_unit_equipment`
