* collision：(訊號)衝撞

* 乙太網路在傳送訊框之前，傳送端和接收端之間不用先建立連線。

* 有傳送 ACK 的機制代表 reliable 的網路

* transceiver：收發器

* terminator：終端器

* MAC：media access control

* 兩個電腦間最多只能有 4 個 repeater，所以 10Base5 Ethernet 最長為 2500 公尺。

* Manchester encoding：在每一個位元的中間會有電位變化，也用來讓傳送端節點和接受端節點的 clocks 可以同步。

* hub、repeater 第一層

* switch、bridge 第二層

* router 第三層

* switch 的每一個 port 相當於一張網路卡

* 用 Hub 接起來的網路最多同時只能有一台送資料，否則會碰撞，因為他是廣播訊號。

* switch 處理封包的速度是 wirespeed，因為所有工作站可同時傳送資料。

* 網卡共 48 個位元，前 24 個位元是公司的 prefix。

* unicast：單播；multicast：群播；broadcast：廣播。

* Preamble 是一個 101010...10(7bytes)的序列，為了讓傳送端及接收端之間可以達到同步。

* CSMA (Carrier Sense Multiple Access)

  傳輸前先聽

  當偵測到頻道為空閒 (idle) 時，就傳送整包訊框，無論是否偵測到訊框碰撞。

  假如偵測到頻道為忙碌 (busy) 時，就延遲傳輸。

* CSMA/CD (collision detection)

  傳輸前先聽

  假如偵測頻道為空閒時，就開始傳送訊框，一旦發現碰撞發生，立即停止傳送。

  假如偵測頻道為忙碌時，則延遲到頻道變成空閒時再傳送。

  會在偵測到封包發生衝撞後發出 32-bit 的 jamming sequence

* 封包最短長度為 64bytes，因為封包在 2500 公尺(Ethernet的最長距離)的纜線上來回跑的時間為 51.2 microseconds，時間乘以網速 10Mbps 等於512bits 的資料量，也就是 64bytes。

* 長度小於 64 位元組的訊框會被當作被碰撞過的訊框，且被直接捨棄。

* Exponential Backoff

  隨機時間為(0到2的n次方-1)乘以 51.2microsecond 之間選一個，n 為碰撞次數，且 n 的上限為 10，也就是 n 的範圍最多只可能有 0 到 1023。

  舉例：假設 n=2，則等待時間為 0、51.2 微秒、102.4 微秒、153.6 微秒之間選一個。

  若 n>16，表示網路壅塞，則放棄封包。

* 乙太網路在負載較輕的狀況下運作最好