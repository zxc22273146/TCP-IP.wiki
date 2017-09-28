* hub、repeater第一層

* switch、bridge第二層

* router第三層

* 每一個switch的port就等於一張網路卡

* switch處理封包的速度是wirespeed

* 封包最短長度為64bytes，因為封包在纜線上來回跑2500公尺(Ethernet的最長距離)的時間為51.2microseconds，時間乘以網速10Mbps等於512bits的資料量，也就是64bytes。