# This page describes InventorySystemEnums and InventorySystemStructs

[日本語](#日本語)<br>
[English](#English)

[InventorySystemEnums.h](https://github.com/pto8913/UE4-InventorySystem/blob/master/Source/InventorySystem/Public/Templates/InventorySystemEnums.h)<br>
[InventorySystemStructs.h](https://github.com/pto8913/UE4-InventorySystem/blob/master/Source/InventorySystem/Public/Templates/InventorySystemStructs.h)

# 日本語
## InventorySystemEnumsについて
このファイルには、二つの列挙体がある。<br>

### EItemIsFromについて
この列挙体は、スロット間の移動の際、スロットがどこから来たのかを知ることができたり、<br>
スロットの識別を容易にしたりするために使う。<br>

### EEquipmentTypeについて
装備アイテムの種類。<br>
どこに装備をアタッチするかを調べる際などに使う。<br>

## InventorySystemStructsについて
このファイルには、3つの構造体がある。<br>

### FItemsについて
・ ItemName : アイテムの名前 -> これはプレイヤーが見る専用の名前である<br>
・ ItemDescription : アイテムの説明 -> プレイヤーが見る専用のアイテムの説明<br>
・ ItemImage : アイテムの画像 -> スロットに表示されるアイテムの画像<br>
・ MaxStackSize : アイテムの最大スタック量<br>
・ ItemClass : アイテムのクラス -> アイテムをドロップしたり捨てた場合、アイテムをスポーンする<br>
がある。<br>
このリポジトリでは使用していないが、実際には、<br>
FItemsからデータテーブルを作成し、アイテムに、ID(名前など)を設定し、そのIDをデータテーブルの行の名前として使うことで、アイテムが拾われた時やゲーム開始時にそれらを読み込み使う。<br>

### FEquipmentInfosについて
・ EquipmentTypes : 装備のタイプ。<br>
・ SlotIndex : EquipmentSlot専用のインデックス。<br>

### FInventorySlotsについて
スロットの情報。<br>
・ ItemInfo : FItems<br>
・ SlotIndex : スロットのインデックスこれは、基本的にインベントリUIが開かれるときにのみ設定される。<br>
そのため、スロットの交換以外の場所で、**スロットの情報のやり取りをする場合、手動でインデックスを渡してやる必要がある。**
・ Quantity : スロットがもつアイテムの量<br>
・ EquipmentInfo : FEquipmentInfos<br>
・ ItemIsFrom : アイテムがどこから来たのか、スロットの識別に使用する。<br>

# English
## About InventorySystemEnums
There are two enumerations in this file. <br>

### About EItemIsFrom
This enumeration can be used to know where a slot is coming from when moving between slots, or <br>
It is used to facilitate the identification of slots. <br>

### About EEquipmentType
Equipment item type. <br>
You can use it to find out where to attach the equipment. <br>

## About InventorySystemStructs
There are three structures in this file. <br>

### About FItems
・ItemName : The name of the item -> This is the only name that the player can see<br>
・ItemDescription : Description of the item -> Description of the dedicated item that the player sees<br>
・ItemImage : Image of the item -> Image of the item displayed in the slot<br>
・MaxStackSize : Maximum stack size of item<br>
・ItemClass : Class of the item -> Spawn the item when the item is dropped or discarded<br>
There is a <br>
Although not used in this repository, in fact, <br>
Create a data table from FItems, set an ID (such as a name) for an item, and use that ID as the name of a row in the data table, so that it can be read when an item is picked up or when the game starts. <br>

### About FEquipmentInfos
・EquipmentTypes : Type of equipment. <br>
・SlotIndex : Index dedicated to EquipmentSlot. <br>

### About FInventorySlots
・Slot information. <br>
・ItemInfo : FItems<br>
・SlotIndex : This is basically set only when the inventory UI is opened. <br>
Therefore, if you want to exchange **slot information outside of the slot exchange, you need to pass the index manually. **
・Quantity : The amount of items in the slot<br>
・EquipmentInfo : FEquipmentInfos<br>
・ItemIsFrom : This is used to identify the slot where the item came from. <br>
