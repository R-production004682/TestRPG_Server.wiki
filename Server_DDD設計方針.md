## 目的

このページは、APIサーバー側の設計方針をまとめる。

サーバーはDDDを目標とし、ControllerやDB都合ではなく、ゲームルールを中心に設計する。

## サーバーの責務

サーバーは以下を担当する。

- プレイヤーデータの管理
- マスタデータの提供
- 戦闘結果の検証
- 経験値、ゴールド、レベルアップの処理
- 所持品、装備、ショップ購入の処理
- クエスト進行管理
- セーブデータ管理
- 宝箱取得状態、ストーリー進行フラグの管理
- DB更新
- トランザクション制御

## DDDで大事にする方針

- Controllerにゲームルールを書かない
- DBテーブルとDomainモデルを完全一致させない
- DBの物理テーブル名には `user_` / `mst_` 接頭辞を付け、単数形にする
- Domainモデル名にはDB接頭辞を付けない
- Application層はユースケースを表現する
- Domain層にゲームルールを置く
- Infrastructure層にDBアクセスを閉じ込める
- RepositoryはDomain目線のインターフェースにする
- トランザクション境界はApplication Serviceで管理する

## レイヤー構成

```text
Presentation
  Controllers

Application
  UseCases
  Application Services
  DTOs

Domain
  Entities
  Value Objects
  Aggregates
  Domain Services
  Repository Interfaces

Infrastructure
  Persistence
  Repository Implementations
  DbContext
  External Services
```

## 依存方向

```text
Presentation -> Application -> Domain
Infrastructure -> Domain
Infrastructure -> Application
```

Domain層は、Presentation層、Application層、Infrastructure層に依存しない。

## 境界づけられたコンテキスト案

初期段階では、以下を大きな境界として扱う。

| コンテキスト | 内容 |
| --- | --- |
| Player | プレイヤープロフィール、所有するセーブデータ |
| Save | セーブスロット、現在位置、ロード復帰情報 |
| Unit | 勇者・仲間、職業、レベル、経験値、HP/MP |
| Inventory | 所持アイテム |
| Equipment | 武器、防具、装備変更 |
| Battle | 戦闘開始、戦闘結果、報酬 |
| Shop | 商品購入 |
| Quest | クエスト進行、報酬受取 |
| World | エリア、宝箱、ストーリー進行 |
| MasterData | アイテム、武器、防具、敵、レベルなどのマスタ |

## 集約設計案

### Player Aggregate

プレイヤープロフィールと、所有するセーブデータを管理する。

- Player
- PlayerId
- PlayerName

主な振る舞い:

- CreateSaveData
- DeleteSaveData

### Unit Aggregate

勇者や仲間など、キャラクター個体の状態と成長を管理する。

- Unit
- UnitId
- JobId
- CharacterType
- Level
- Experience
- HitPoint
- MagicPoint
- UnitCondition

主な振る舞い:

- GainExperience
- LevelUp
- RecoverHp
- RecoverMp
- ChangeJob
- ApplyCondition

### Inventory Aggregate

プレイヤーの所持アイテムを管理する。

- Inventory
- InventoryItem
- ItemId
- Quantity

主な振る舞い:

- AddItem
- UseItem
- HasItem

### Equipment Aggregate

プレイヤーの装備状態を管理する。

- Equipment
- WeaponId
- ShieldId
- HeadArmorId
- BodyArmorId
- AccessoryId

主な振る舞い:

- EquipWeapon
- EquipShield
- EquipHeadArmor
- EquipBodyArmor
- EquipAccessory
- CalculateTotalStatus

### Battle Aggregate

戦闘単位の情報を管理する。

- BattleSession
- BattleId
- BattleResult
- BattleReward

主な振る舞い:

- Start
- Finish
- CalculateReward

初期実装では、クライアントから送信された戦闘結果を受け取り、報酬計算とプレイヤー更新をサーバー側で行う。
ただし、将来的には `BattleSession` を永続化し、戦闘開始から終了までの状態をサーバー側で検証できるようにする。

### Quest Aggregate

プレイヤーのクエスト進行を管理する。

- PlayerQuest
- QuestId
- QuestProgress
- QuestStatus

主な振る舞い:

- Progress
- Complete
- ReceiveReward

### Save Aggregate

セーブスロット単位のロード復帰情報を管理する。

- SaveData
- PlayerId
- SaveSlotId
- CurrentAreaId
- Position
- LastSavedAt

主な振る舞い:

- Save
- Load
- MoveArea

所持金は `user_player.gold`、ユニットや所持品は `player_id` を通して各 `user_` テーブルで管理する。`Save` Aggregateは、どのスロットからどの位置へ復帰するかに責務を絞る。

### World Progress Aggregate

宝箱取得状態やストーリー進行フラグを管理する。

- OpenedChest
- StoryFlag
- AreaId

主な振る舞い:

- OpenChest
- SetStoryFlag
- UnlockArea

## Value Object案

| Value Object | 内容 |
| --- | --- |
| PlayerId | プレイヤーID |
| PlayerName | プレイヤー名 |
| Experience | 経験値 |
| Gold | 所持金 |
| HitPoint | HP |
| MagicPoint | MP |
| AttackPower | 攻撃力 |
| DefensePower | 防御力 |
| BattleId | 戦闘ID |
| Reward | 報酬 |
| AreaId | エリアID |
| SavePosition | セーブ位置 |

## 定数とEnumの方針

選択肢が固定されている種類・状態・結果は、文字列や数値を直接比較せずEnumで定義する。

```csharp
public enum BattleResult
{
    None = 0,
    Victory = 1,
    Defeat = 2,
    Escaped = 3
}
```

Enumの対象例:

- `BattleResult`
- `QuestStatus`
- `EquipmentSlot`
- `CharacterType`
- `UnitCondition`

方針:

- Enumには明示的な数値を割り当てる
- 公開済みの数値は変更・再利用しない
- DBへ保存する場合は、DB設計詳細に値と意味を記載する
- DBから取得した値が定義済みEnumか検証する
- Domainロジックへマジックナンバー・マジック文字列を書かない
- 複数値の組み合わせが必要な場合のみ、必要に応じて `[Flags]` Enumを使用する
- Clientと共有する概念は、Enum名、メンバー名、数値をClient側と一致させる

次の値は、運用中に追加・変更されるためEnumにしない。

- `EnemyId`、`ItemId`、`AreaId`などのマスタデータID
- レベル上限、報酬量、価格などのゲームバランス値
- API URLなどの環境設定値

これらはマスタテーブル、設定ファイル、Value Objectなど、用途に適した方法で管理する。

## Application Service案

| Application Service | ユースケース |
| --- | --- |
| CreatePlayerUseCase | プレイヤー作成 |
| GetPlayerUseCase | プレイヤー取得 |
| GetMasterDataUseCase | マスタデータ取得 |
| StartBattleUseCase | 戦闘開始 |
| FinishBattleUseCase | 戦闘結果保存 |
| GetInventoryUseCase | 所持品取得 |
| UseItemUseCase | アイテム使用 |
| ChangeEquipmentUseCase | 装備変更 |
| PurchaseProductUseCase | 商品購入 |
| RestAtInnUseCase | 宿屋で回復 |
| GetQuestsUseCase | クエスト一覧取得 |
| ReceiveQuestRewardUseCase | クエスト報酬受取 |
| SaveGameUseCase | セーブ |
| LoadGameUseCase | ロード |
| OpenTreasureChestUseCase | 宝箱取得 |

## Repository Interface案

Domain層またはApplication層にインターフェースを置く。

```csharp
public interface IPlayerRepo
{
    Task<Player?> FindByIdAsync(PlayerId playerId);
    Task SaveAsync(Player player);
}
```

```csharp
public interface IUnitRepo
{
    Task<Unit?> FindByIdAsync(UnitId unitId);
    Task SaveAsync(Unit unit);
}
```

```csharp
public interface IBattleLogRepo
{
    Task SaveAsync(BattleLog battleLog);
}
```

```csharp
public interface IMasterDataRepo
{
    Task<Enemy?> FindEnemyAsync(EnemyId enemyId);
    Task<IReadOnlyList<Enemy>> GetEnemiesAsync();
}
```

## 戦闘結果保存ユースケース

### 処理概要

```text
Controller
  -> FinishBattleUseCase
    -> PlayerRepo
    -> SaveDataRepo
    -> UnitRepo
    -> MasterDataRepo
    -> Battle Domain Service
    -> Unit.GainExperience
    -> Unit.LevelUp
    -> SaveData.GainGold
    -> BattleLogRepo
    -> UnitOfWork.Commit
```

### 方針

- クライアントから送られた経験値、ゴールドは信用しない
- 敵マスタから報酬を取得する
- 勝敗や残HPなど、クライアント送信値の検証方針は段階的に強化する
- レベルアップ判定はDomain層に寄せる
- DB更新はRepos（Repository）経由で行う
- トランザクションはApplication層で管理する

## トランザクション境界

以下のユースケースはトランザクションを使用する。

- プレイヤー作成
- 戦闘結果保存
- アイテム使用
- 装備変更
- ショップ購入
- クエスト報酬受取
- 宿屋で回復
- セーブ
- 宝箱取得

## ディレクトリ構成案

```text
src/
  Game.Api/
    Controllers/
    Program.cs

  Game.Application/
    Players/
    Battles/
    Inventories/
    Equipments/
    Shops/
    Quests/
    Common/

  Game.Domain/
    Players/
    Battles/
    Inventories/
    Equipments/
    Shops/
    Quests/
    MasterData/
    Common/

  Game.Infrastructure/
    Persistence/
    Repositories/
    Migrations/
```

## 実装時の注意

- Controllerは薄くする
- Entityにsetterを無闇に公開しない
- DB更新用の都合をDomainモデルに持ち込みすぎない
- DTOとDomainモデルを分ける
- 固定された種類・状態・結果はEnumで表現する
- ビジネスロジックの追加・変更時はユニットテストを必須とする
- DB整合性・トランザクション・同時実行制御は結合テストでも検証する
- まずはシンプルに作り、複雑化したらContext分割を進める

詳細は [[Server テスト方針|Server_テスト方針]] を参照する。

