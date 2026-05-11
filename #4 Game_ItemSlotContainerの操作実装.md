# Game_ItemSlotContainer の操作実装

## 概要

このページは、Issue #4「Game_ItemSlotContainer の操作を実装する」の作業内容を
まとめたものです。

`Game_ItemSlotContainer` は、複数の `Game_ItemSlot` を保持し、インベントリや
アイテムボックスをスロット配列として扱うためのクラスです。

## 関連 Issue

- 親 Issue: https://github.com/komolemo/GTT_Items/issues/2
- 対象 Issue: https://github.com/komolemo/GTT_Items/issues/4

## 目的

アイテムスロットシステムでは、アイテムを ID ごとの総数ではなく、
スロットごとのスタックとして管理します。

そのため、複数スロットを扱う `Game_ItemSlotContainer` には、次の操作が必要です。

- スロット一覧の取得
- 空きスロットの取得
- スタック可能スロットの取得
- アイテム追加
- アイテム減少
- スロット間移動
- セーブ用データへの変換
- ロード後の復元

## 実装対象

対象ファイル:

- `GTT_Items.js`

対象クラス:

- `Game_ItemSlotContainer`

## 追加した操作

### スロット参照

| メソッド | 内容 |
| --- | --- |
| `slots()` | 全スロット配列を返す |
| `slot(index)` | 指定 index のスロットを返す |
| `maxSlots()` | コンテナ内のスロット数を返す |
| `isValidIndex(index)` | index が有効範囲内か判定する |

### スロット設定

| メソッド | 内容 |
| --- | --- |
| `setSlot(index, slot)` | 指定 index にスロットを設定する |
| `clearSlot(index)` | 指定 index のスロットを空にする |

`setSlot()` は `Game_ItemSlot.fromData()` を通して保存形式や plain object を
受け取れるようにしています。

### 空きスロット取得

| メソッド | 内容 |
| --- | --- |
| `emptySlots()` | 空スロット一覧を返す |
| `emptySlotIndexes()` | 空スロット index 一覧を返す |
| `firstEmptySlotIndex()` | 最初の空スロット index を返す。存在しない場合は `-1` |

### スタック可能スロット取得

| メソッド | 内容 |
| --- | --- |
| `stackableSlots(item, meta)` | 対象アイテムを追加できるスロット一覧を返す |
| `stackableSlotIndexes(item, meta)` | 対象アイテムを追加できるスロット index 一覧を返す |
| `firstStackableSlotIndex(item, meta)` | 最初のスタック可能スロット index を返す。存在しない場合は `-1` |

スタック可能条件は `Game_ItemSlot.canStack()` に従います。

## アイテム追加

### `gainItem(item, amount, meta)`

指定アイテムをコンテナへ追加します。

処理順:

1. 既存のスタック可能スロットへ追加する。
2. 入りきらない分を空スロットへ追加する。
3. それでも入りきらない数を戻り値として返す。

戻り値:

- `0`: すべて追加できた
- `1` 以上: 追加できなかった残数

### `canGainItem(item, amount, meta)`

指定数をすべて追加できるか判定します。

### `restAmountAfterGain(item, amount, meta)`

指定数を追加した場合に、入りきらない残数を事前計算します。

## アイテム減少

### `loseItem(item, amount)`

指定アイテムをコンテナから減らします。

処理順:

1. 対象アイテムを持つスロットを先頭から探す。
2. 指定数に達するまで各スロットから減らす。
3. 減らしきれなかった残数を戻り値として返す。

戻り値:

- `0`: 指定数をすべて減らせた
- `1` 以上: 減らせなかった残数

### `canLoseItem(item, amount)`

指定数をすべて減らせるか判定します。

## スロット間移動

### `moveItem(fromIndex, toIndex, amount)`

スロット間でアイテムを移動します。

`amount` を省略した場合は、移動元スロットの全量を移動対象にします。

移動可能条件:

- 移動元と移動先の index が有効である。
- 移動元スロットが空ではない。
- 移動元と移動先が同じスロットではない。
- 移動先が空、または同一アイテムかつ個別データが互換である。
- 移動先にスタック可能な空き容量がある。

戻り値:

- 実際に移動できた個数

### `canMoveItem(fromIndex, toIndex, amount)`

指定条件で移動できるかを判定します。

### `normalizeMoveAmount(fromSlot, amount)`

移動数を正規化します。

- `amount` 未指定時は移動元スロットの全量
- 指定ありの場合は、移動元スロットの個数を超えない範囲に丸める

## セーブとロード後復元

### `toData()`

コンテナをセーブ可能な plain object に変換します。

形式:

```js
{
    slots: [
        {
            dataClass: "item",
            itemId: 1,
            amount: 3,
            meta: {}
        }
    ]
}
```

### `fromData(data, size)`

セーブデータやロード後の plain object から `Game_ItemSlotContainer` を復元します。

対応する入力形式:

- `{ slots: [...] }`
- `{ _slots: [...] }`
- 既存の `Game_ItemSlotContainer` インスタンス

`size` が指定されている場合は、そのスロット数にリサイズします。
`size` が未指定の場合は、保存されているスロット数を維持します。

### `normalizeSlots()`

コンテナ内の各スロットを `Game_ItemSlot.fromData()` で再構築します。
ロード後に prototype が失われたスロットを安全に扱うための処理です。

## 検証内容

簡易スタブで次を確認しました。

- `node --check GTT_Items.js` が成功すること
- コンテナへアイテムを追加できること
- コンテナから指定数を減らせること
- スロット間で個数を移動できること
- `toData()` で保存用データを作れること
- `fromData()` で保存用データから復元できること

## 注意点

- `rmmz_xxxx.js` は変更しません。
- `Game_ItemSlotContainer` は `Game_ItemSlot` に依存します。
- `Window_StackItemList` などの UI 層は、このコンテナを表示・操作対象として扱います。
- スタック互換性の詳細は `Game_ItemSlot.canStack()` に集約します。

## 今後の関連作業

- Issue #5: `Game_Party` のアイテム操作をスロット管理へ接続する
- Issue #6: `Window_StackItemList` を基底 UI として整備する
- Issue #8: セーブとロード後復元を検証する
