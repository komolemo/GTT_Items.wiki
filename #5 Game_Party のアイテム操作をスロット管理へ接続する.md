# Game_Party のアイテム操作をスロット管理へ接続する

## 概要

このページは、Issue #5「Game_Party のアイテム操作をスロット管理へ接続する」の作業内容をまとめたものです。

RPG Maker MZ 標準の `Game_Party` は、通常アイテム、武器、防具の所持数を ID ごとの合計数として管理します。このタスクでは、`GTT_Items.js` 側の拡張として、標準 API の呼び出し口を保ちながら、内部のアイテム管理を `Game_ItemSlot` / `Game_ItemSlotContainer` によるスロット式管理へ接続します。

## 関連 Issue

- 対象 Issue: https://github.com/komolemo/GTT_Items/issues/5
- 親 Issue: https://github.com/komolemo/GTT_Items/issues/2
- 関連 Issue: https://github.com/komolemo/GTT_Items/issues/3
- 関連 Issue: https://github.com/komolemo/GTT_Items/issues/4

## 目的

標準イベントや標準 API からアイテムを増減した場合でも、所持数が従来の `_items` / `_weapons` / `_armors` ではなく、スロットコンテナへ反映されるようにします。

これにより、同じデータベース ID のアイテムでも、将来的に個別メタ情報を持つ別スロットとして扱える基盤を維持できます。また、持ち歩き用のインベントリと、入りきらないアイテムを保管するアイテムボックスを分離できます。

## 対象ファイル

- `GTT_Items.js`
- `docs/item-slot-system.md`
- `docs/item-management-spec.md`
- `docs/implementation-policy.md`

`rmmz_xxxx.js` は変更対象にしません。

## 実装方針

`Game_Party` の主要なアイテム操作メソッドを、プラグイン側の prototype 拡張でスロット管理へ接続します。

| メソッド | 対応内容 |
| --- | --- |
| `initAllItems()` | 標準初期化後にインベントリ用とアイテムボックス用のスロットコンテナを初期化する |
| `gainItem()` | まずインベントリへ追加し、入りきらない分をアイテムボックスへ送る |
| `loseItem()` | インベントリ、アイテムボックスの順で対象アイテムを減らす |
| `numItems()` | 標準の使用判定に合わせて、インベントリ内の所持数を返す |
| `hasItem()` | インベントリ内の所持数と、必要に応じて装備中アイテムを確認する |
| `consumeItem()` | 消費アイテム使用時に、インベントリ側のスロットから 1 個減らす |
| `gttNumAllItems()` | インベントリとアイテムボックスの合計数を返す |

## 今回の調整内容

Issue #5 の要件に合わせて、消費アイテムの減少処理を確認し、`consumeItem()` がアイテムボックスを直接消費しないようにしました。

通常のアイテム減少処理である `loseItem()` は、イベントや装備処理などから呼ばれるため、インベントリに不足がある場合はアイテムボックス側も減らします。一方で、アイテム使用は持ち歩き中のインベントリから行う仕様のため、`consumeItem()` は `gttItemInventory().loseItem(item, 1)` を直接呼び出す形にしています。

```js
Game_Party.prototype.consumeItem = function(item) {
    if (DataManager.isItem(item) && item.consumable) {
        this.gttItemInventory().loseItem(item, 1);
        $gameMap.requestRefresh();
    }
};
```

## 完了条件との対応

- 標準イベントからのアイテム増減は `gainItem()` / `loseItem()` を通じてスロットへ反映される。
- アイテム取得時はインベントリを優先し、あふれた分をアイテムボックスへ送る。
- アイテム減少時はインベントリ、アイテムボックスの順に減らす。
- 消費アイテム使用時はインベントリ内のスロットだけを減らす。
- インベントリとアイテムボックスの合計数は `gttNumAllItems(item)` で取得できる。
- `rmmz_xxxx.js` は変更しない。

## 検証内容

次の確認を行いました。

- `node --check GTT_Items.js` による構文確認
- `consumeItem()` の差分確認
- 既存の `wiki-work` 変更を上書きしないことの確認

## 注意点

- `numItems(item)` は標準のアイテム使用フローに合わせ、インベントリ内の所持数を返します。
- アイテムボックスを含めた総数が必要な場合は `gttNumAllItems(item)` を使用します。
- アイテムボックス内のアイテムは直接使用せず、使用する場合はインベントリ側へ移す前提です。
- このタスクではコミットは行いません。
