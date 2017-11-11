### TCP與網路阻塞偵測與控制技術(Transport Protocols)

* 傳輸層協議的特色

  可靠的(guaranteed)訊息傳遞

  訊息傳遞順序與發送順序相同(in the same order)

  一個訊息最多只會傳遞一份(one copy)

  允許接收端對傳送端執行流量控制(flow control)

* TCP是連線導向協議

* TCP是位元組導向服務協議(byte-oriented service protocol)，且每個位元組使用一個序號。

* 流量控制為避免傳送端傳送的資料量超過接收端的容量

  壅塞控制為避免傳送端傳送的資料量超過網路的容量