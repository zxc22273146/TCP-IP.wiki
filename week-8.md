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

* TCP segments

  TCP不會透過互聯網傳輸個別的位元組

  TCP來源端會將應用程式傳送的位元組先儲存起來，等到形成一個合理大小的資料段(segment)，再將此資料段送出。

  TCP目的地端會先將收到的資料段內容放入接收緩衝器，接收資料的應用程式再由此緩衝器讀取資料。

* TCP Header中的sequence number是指封包所攜帶的data第一個byte的sequence number

* TCP滑動視窗演算法會使用TCP標頭的Acknowledgment、AdvertisedWindow、SequenceNum欄位。

* URG旗標設為1表示此資料段包含緊急資料，而緊急資料會放在資料段的最前面部分。

  RESET旗標設為1表示接收端想要中止此連線

* pseudoheader包含了IP標頭的來源端IP位址、目的地端IP位址以及IP標頭的長度欄位。