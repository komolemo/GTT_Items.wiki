# Window_StackItemList を基底 UI として整備する

## 概要

このページは、Issue #6「Window_StackItemList を基底 UI として整備する」の作業内容をまとめたものです。

`Window_StackItemList` をスロット式 UI の基底クラスとして維持し、マップ上のホットバーでスロット選択、アイテム使用、マウス操作を扱えるようにしました。

## 関連 Issue

- 対象 Issue: https://github.com/komolemo/GTT_Items/issues/6
- 親 Issue: https://github.com/komolemo/GTT_Items/issues/2
- 関連 Issue: https://github.com/komolemo/GTT_Items/issues/5

## 目的

ホットバーや今後追加するインベントリ UI が、共通のスロット表示・選択処理を利用できるようにします。

また、マップ上では通常の決定キーとは別の入力でホットバーを操作し、マップ移動操作とホットバー操作が衝突しないようにします。

## 対象ファイル

- `GTT_Items.js`
- `GTT_Items_former.js`
- `docs/item-slot-system.md`
- `docs/implementation-policy.md`

`rmmz_xxxx.js` は変更対象にしません。

## 実装内容

### Window_StackItemList の基底 API

派生ウィンドウから現在の表示対象や選択状態を扱いやすくするため、次の API を追加しました。

| メソッド | 内容 |
| --- | --- |
| `slotContainer()` | 表示対象の `Game_ItemSlotContainer` を返す |
| `currentSlot()` | 現在選択中のスロットを返す |
| `currentItem()` | 現在選択中スロットのアイテムを返す |

既存の `item()` は互換性を保つため残し、内部では `currentItem()` を返すようにしました。

### ホットバーのカーソル移動

ホットバーでは、矢印キーによるカーソル移動を使わず、次の入力だけでスロットを選択するようにしました。

| 入力 | 動作 |
| --- | --- |
| `1` から `9` | 対応するスロットへ直接移動 |
| `0` | 10 番目のスロットへ直接移動 |
| マウスホイール下 | 右のスロットへ移動 |
| マウスホイール上 | 左のスロットへ移動 |

数字キーは `Input.keyMapper` に専用シンボルを追加して扱います。

### ホットバーからのアイテム使用

`Scene_Map.prototype.onItemOk()` を追加し、`Scene_Item.prototype.onItemOk()` に近い流れで、マップ上からホットバーのアイテムを使用できるようにしました。

ただし、標準の `ok` 入力には反応しないようにしています。

| 入力 | 動作 |
| --- | --- |
| `H` キー | 選択中スロットのアイテムを使用 |
| ホットバー上の左クリック | クリックしたスロットを選択してアイテムを使用 |
| `Enter` / `Z` / `Space` | ホットバー使用には使わない |

### マップ移動との衝突防止

ホットバー上を左クリックした場合は、マップの移動先を設定しないようにしました。

`Scene_Map.prototype.isMapTouchOk()` を拡張し、ポインタがホットバー上にある場合はマップタッチ処理を止めます。

```js
Scene_Map.prototype.isMapTouchOk = function() {
    return (
        _Scene_Map_isMapTouchOk.apply(this, arguments) &&
        !this.isPointerOverHotBar()
    );
};
```

これにより、ホットバー上のクリックはホットバー操作として扱われ、同じクリックでプレイヤーが移動しません。

### 最後の 1 個を使ったときの修正

アイテムを最後の 1 個まで使い切ると、スロットが空になり、効果適用中に `this.item()` が `null` を返す問題がありました。

対策として、使用開始時点の `item` と `user` を保持し、`applyItem()` や `itemTargetActors()` に渡すようにしました。

### ホットバーの再描画

アイテムの拾得、破棄、消費でホットバー表示が古いままにならないよう、ホットバー更新用の補助関数を追加しました。

```js
function gttRefreshHotBarWindow() {
    const scene = SceneManager._scene;
    if (scene && scene._hotBarWindow) {
        scene._hotBarWindow.refresh();
    }
}
```

この処理は `Game_Party.prototype.gainItem()` と `Game_Party.prototype.consumeItem()` の後に呼び出します。

## 完了条件との対応

- `Window_StackItemList` は現行 `GTT_Items.js` に存在する。
- `Game_ItemSlotContainer` を表示対象にできる。
- スロット枠、アイコン、個数を描画できる。
- 現在選択中スロットとアイテムを取得できる。
- ホットバー上のクリック位置からスロットを判定できる。
- 派生ウィンドウである `Window_HotBar` が基底 UI として `Window_StackItemList` を利用している。

## 検証内容

次の確認を行いました。

- `node --check GTT_Items.js` による構文確認
- `H` キーで選択中スロットのアイテムを使用できること
- `Enter` などの標準 `ok` 入力ではホットバー使用が発火しないこと
- ホットバー上の左クリックでスロット選択とアイテム使用が行われること
- ホットバー上の左クリックでマップ移動が発生しないこと
- 最後の 1 個を使用しても `scope` 参照エラーが出ないこと
- アイテムの拾得、破棄、消費後にホットバーが更新されること

## 注意点

- ホットバーの使用キーは現在 `H` キーです。
- 数字キーはホットバーのスロット選択に割り当てています。
- 矢印キーはホットバーのカーソル移動には使用しません。
- 今後、キー設定をプラグインパラメータ化する余地があります。
