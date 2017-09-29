* collision：(訊號)衝撞

* 乙太網路在傳送訊框之前，傳送端和接收端之間不用先建立連線。

* 有傳送 ACK 的機制代表 reliable 的連線

* transceiver：收發器

* terminator：終端器

* MAC：media access control

* 兩個電腦間最多只能有4個 repeater，所以 10Base5 Ethernet 最長為 2500 公尺。

* Manchester encoding：在每一個位元的中間會有電位變化，也用來讓傳送端節點和接受端節點的 clocks 可以同步。

* hub、repeater 第一層

* switch、bridge 第二層

* router 第三層

* 每一個 switch 的 port 就等於一張網路卡

* switch 處理封包的速度是 wirespeed

* 封包最短長度為 64bytes，因為封包在纜線上來回跑 2500 公尺(Ethernet的最長距離)的時間為 51.2 microseconds，時間乘以網速 10Mbps 等於
 512bits 的資料量，也就是 64bytes。