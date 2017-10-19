### IEEE 802.1Q 虛擬區域網路(Virtual LAN)

* 為什麼需要VLAN？

  因為第二層設備(switch/bridge)收到廣播訊框或群播訊框時會送至所有port，造成頻寬浪費以及資安問題。

* 不同VLAN之間不能直接溝通，需要經過router轉送。

* VLAN支援shared media跟point-to-point media

  每個VLAN都有一個VID

  與bridge、switch、station都相容(compatibility)

  隨插即用(plug-and-play)

* VLAN種類

  port-based VLAN(IEEE 802.1Q使用此種)

  MAC-based VLAN

  IP-subnet based VLAN

  Layer-3 protocol based VLAN