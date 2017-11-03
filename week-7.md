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