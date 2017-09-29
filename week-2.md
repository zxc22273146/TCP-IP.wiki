* collision：(訊號)衝撞

* 有傳送 ACK 的機制代表這個連線是 reliable 的

* hub、repeater 第一層

* switch、bridge 第二層

* router 第三層

* 每一個 switch 的 port 就等於一張網路卡

* switch 處理封包的速度是 wirespeed

* 封包最短長度為 64bytes，因為封包在纜線上來回跑 2500 公尺(Ethernet的最長距離)的時間為 51.2 microseconds，時間乘以網速 10Mbps 等於
 512bits 的資料量，也就是 64bytes。