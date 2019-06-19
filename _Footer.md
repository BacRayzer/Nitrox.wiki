## メモ：

### 【Exception】

・脱出ポッド内の修理×2


### 【保存されているが、同期されていない】

・取得アイテムデータ(SerializedKnownTechTypes)

  →セーブ、ログアウト、再ログインでの同期で消える？いつの間にかピーパ等のデータが消えてる。

・インベントリ(InventoryData.SerializableInsertedInventoryItemsById？)

  →なんかログインするたびにまっさらになる

・空腹度等のステータス


### 【保存されないが、同期されている】

・シグナルデータ


### 【保存されているし、同期されている】

・フラグメントデータ(SerializedPartiallyUnlockedByTechType)

  →スキャナールームの生存を確認

### 要：セーブしたワールドデータを読み込む方法