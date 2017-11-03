### 路由器運作原理以及網路互連技術(Internetworking)

* IP Service Model

  Connectionless model for data delivery

  Best-effort delivery(unreliable service)

  IP provides global addressing scheme to identify all hosts in the Internet

* 當封包經由IP服務在互聯網上被傳遞時，可能會有下列狀況。

  封包可能被路由器丟棄

  封包傳遞順序可能紊亂

  封包可能被延遲很長一段時間

* Layer 3 router uses store and forward scheme

  A router only passes frames destinated to the router to IP layer

* IP address 總共有32位元(IPv4)，40億個address

  寫法：network+host

  class A type(大型網路)：0+7 bits network+31 bits host

  class B type(中型網路)：10+14 bits network+16 bits host

  class C type(小型網路)：110+21 bits network+8 bits host

* Intra LAN：封包的MAC位址直接寫目的地位址

  Inter-LAN：封包的MAC位址先寫經過的router的位址，再由router去轉送。

* 直接相連就送，間接相連就送給router。

* Each host has a default router

* 當路由器收到封包，且此封包的大小超過將被轉送網路的MTU，路由器會將此封包切割。

  重組不會在下一站的路由器完成，而是在目的主機。

  屬於原相同封包之片段攜帶相同的辨識碼

  每個片段都是一個完整的封包

* router的特性

  過濾廣播及群播封包

  Easy to support mixed media

  Packet fragmentation and reassembly

  過濾特定的IP(類似防火牆的功用)

  Accounting

* 網路遮罩

  假設有一子網路128.96.34.0其遮罩為255.255.255.128，則128.96.34.0~128.96.34.127都屬於它。

  假設有一子網路128.96.34.128其遮罩為255.255.255.128，則128.96.34.128~128.96.34.255都屬於它。

  假設有一子網路128.96.33.0其遮罩為255.255.255.0，則128.96.33.0~128.96.33.255都屬於它。