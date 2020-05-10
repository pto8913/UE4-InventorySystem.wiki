# This page describes InventoryComponentBase

[日本語](#日本語)<br>
[English](#English)<br>

[InventoryComponentBase.cpp](https://github.com/pto8913/UE4-InventorySystem/blob/master/Source/InventorySystem/Private/Components/Bases/InventoryComponentBase.cpp)<br>
[InventoryComponentBase.h](https://github.com/pto8913/UE4-InventorySystem/blob/master/Source/InventorySystem/Public/Components/Bases/InventoryComponentBase.h)

# 日本語
## InventoryComponentBaseのBP上での必須入力項目
* NumberOfSlots : インベントリの大きさ<br>
* InventoryUIClass : インベントリUIのBPクラス<br>

## InventoryComponentBaseのBP上での入力してもしなくてもいい項目
* Inventory : インベントリの中身。なおこの項目を使う場合、配列の要素をNumberOfSlotsと同じだけ用意する必要がある。<br>

## InventoryComponentBaseの動作
1. インベントリUIの開閉 -> [ToggleInventory](#ToggleInventoryの動作)<br>
2. アイテムを追加できる場所を探す -> [IsStackable](#IsStackableの動作)<br>
3. アイテムを追加できるスタックの作成 -> [CreateStack](#CreateStackの動作)<br>
4. アイテムをスタックに追加 -> [AddToStack](#AddToStackの動作)<br>
5. アイテムを[インベントリ](#InventoryComponentBaseのBP上での入力してもしなくてもいい項目)に追加 -> [AddToInventory](#AddToInventoryの動作)<br>
6. アイテムをドロップ -> [DropSlot](#DropSlotの動作)<br>
7. アイテムの生成 -> [SpawnRemainItem](#SpawnRemainItemの動作)<br>

### ToggleInventoryの動作
1. インベントリUIが存在しない(nullptr)なら新しく作成しOpenUI<br>
2. インベントリUIが存在しているなら(!nullptr)ならCloseUIしnullptrにする<br>

### IsStackableの動作
1. [インベントリ](InventoryComponentBaseのBP上での入力してもしなくてもいい項目)のなかで、ItemClassがnullptrのインデックス、またはItemClassが一致してかつ、スロットのアイテムの量がアイテムの最大スタック量以下のインデックスを返す。<br>
-> [インデックスが見つかった場合](#AddToStackの動作)<br>
-> [インデックスが見つからなかった場合](#CreateStackの動作)<br>

### CreateStackの動作
1. [IsStackable](#IsStackableの動作)でfalseが返ってきた場合動作する。<br>
2. [インベントリ](InventoryComponentBaseのBP上での入力してもしなくてもいい項目)のなかで、アイテムの量が0、つまり空のスタックにアイテムを追加していく。<br>
-> 追加されるアイテムが最大スタック量以上 -> 2に戻る。<br>
-> 追加されるアイテムが最大スタック量以下 -> 終了。<br>
-> インベントリに空のスタックがない -> 持ちきれない分のアイテムをスポーンして終了。<br>

### AddToStackの動作
1. [IsStackable](#IsStackableの動作)でtrueが返ってきた場合動作する。<br>
2. 追加されるアイテムが最大スタック量より多い場合 -> スロットに最大スタック量のアイテムを入れ、[AddToInventory](#AddToInventoryの動作)に戻る。<br>
3. 追加されるアイテムが最大スタック量以下の場合 -> スロットに追加。<br>

### AddToInventoryの動作
[IsStackable](#IsStackableの動作)でtrueが返ってきた場合 -> [AddToStack](#AddToStackの動作)<br>
[IsStackable](#IsStackableの動作)でfalseが返ってきた場合 -> [CreateStack](CreateStackの動作)<br>
[AddToStack](#AddToStackの動作), [CreateStack](CreateStackの動作)の結果を返す。<br>
true -> 追加できた。<br>
false -> 追加できなかった。<br>

### DropSlotの動作
指定されたインデックスのスロットを空にし、[SpawnRemainItem](#SpawnRemainItemの動作)を呼ぶ。<br>

### SpawnRemainItemの動作
指定されたスロット情報からアイテムをスポーンする。<br>

# English
## Required input fields on BP in InventoryComponentBase
* NumberOfSlots : size of inventory<br>
* InventoryUIClass : BP class for inventory UI<br>.

## Items in InventoryComponentBase that may or may not be entered on BP
* Inventory : The contents of the inventory. When you use this item, you need to prepare the same number of array elements as NumberOfSlots. <br>

## How InventoryComponentBase works
1. opening and closing the inventory UI -> [ToggleInventory](#HowToggleInventoryWorks)<br>
2. Find a place where you can add items -> [IsStackable](#HowIsStackableWorks)<br>
3. Create a stack to which items can be added -> [CreateStack](#HowCreateStackWorks)<br>
4. add item to stack -> [AddToStack](#HowAddToStackWorks)<br>
5. Add item to [Inventory](#ItemsinInventoryComponentBasethatmayormaynotbeenteredonBP) -> [AddToInventory](#HowAddToInventoryWorks)<br>
6. Drop item -> [DropSlot](#HowDropSlotWorks)<br>
7. Generate Item -> [SpawnRemainItem](#HowSpawnRemainItemWorks)<br>

### How ToggleInventory works
1. If the inventory UI does not exist (nullptr), create a new one and OpenUI.<br>
2. if inventory UI exists (!nullptr), closeUI and make it nullptr.<br>

### How IsStackable works
1. In [Inventory](#ItemsinInventoryComponentBasethatmayormaynotbeenteredonBP) , ItemClass returns the index of nullptr, or the index of ItemClass matches and the amount of items in the slot is less than or equal to the maximum stack of items. <br>
-> [if index is found](#HowAddToStackWorks)<br>
-> [index not found](#HowCreateStackWorks)<br>

### How CreateStack works
1. It works if false is returned by [IsStackable](#HowIsStackableWorks). <br>
2. In the [Inventory](#ItemsinInventoryComponentBasethatmayormaynotbeenteredonBP) , add items to an empty stack with an item amount of 0. <br>
-> items to be added are more than the maximum stack -> back to 2. <br>
-> Less than the maximum stack of items to be added -> Exit. <br>
-> no empty stacks in inventory -> spawn the unclaimed items and be done. <br>

### How AddToStack works.
1. Works if true is returned by [IsStackable](#HowIsStackableWorks).<br>
2. If there are more items to be added than the maximum stack amount -> Put the maximum stack amount of items in the slot and return to [AddToInventory](#HowAddToInventoryWorks). <br>
3. If the item to be added is less than or equal to the maximum stack amount -> Add to slot. <br>

### How AddToInventory works
If [IsStackable](#HowIsStackableWorks) returns true -> [AddToStack](#HowAddToStackWorks)<br>
If [IsStackable](#HowIsStackableWorks) returns false -> [CreateStack](#HowCreateStackWorks)<br>
Returns the result of [AddToStack](#HowAddToStackWorks), [CreateStack](#HowCreateStackWorks). <br>
true -> You could add it. <br>
false -> could not be added. <br>

### How DropSlot works.
Empty the slot for the specified index and call [SpawnRemainItem](#HowSpawnRemainItemWorks). <br>

### How SpawnRemainItem works
Spawn an item from the specified slot information. <br>
