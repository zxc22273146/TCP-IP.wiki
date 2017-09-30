* collision：(訊號)衝撞

* 乙太網路在傳送訊框之前，傳送端和接收端之間不用先建立連線。

* 有傳送 ACK 的機制代表 reliable 的網路

* transceiver：收發器

* terminator：終端器

* MAC：media access control

* 兩個電腦間最多只能有4個 repeater，所以 10Base5 Ethernet 最長為 2500 公尺。

* Manchester encoding：在每一個位元的中間會有電位變化，也用來讓傳送端節點和接受端節點的 clocks 可以同步。

* hub、repeater 第一層

* switch、bridge 第二層

* router 第三層

* switch 的每一個 port 相當於一張網路卡

* 用Hub接起來的網路最多同時只能有一台送資料，否則會碰撞，因為他是廣播訊號。

* switch 處理封包的速度是 wirespeed，因為所有工作站可同時傳送資料。

* 網卡共 48 個位元，前 24 個位元是公司的 prefix。

* unicast：單播、multicast：群播、broadcast：廣播。

* Preamble是一個 101010...10 的序列，為了讓傳送端及接收端之間可以達到同步。

* CSMA (Carrier Sense Multiple Access)

  傳輸前先聽

  當偵測到頻道為空閒時，就傳送整包訊框，無論是否偵測到訊框碰撞。

  假如偵測到頻道為忙碌時，就延遲傳輸。

* 封包最短長度為 64bytes，因為封包在纜線上來回跑 2500 公尺(Ethernet的最長距離)的時間為 51.2 microseconds，時間乘以網速 10Mbps 等於
 512bits 的資料量，也就是 64bytes。