* DCF：Distributed Coordination Function

* PCF：Point Coordination Function

* 最原始的無線網路使用 2.4GHz、傳輸速度 2Mbps

  frequency hopping

  direct sequence

* 802.11n 使用 MIMO 技術

* hidden node problem：雙方聽不到對方的訊號，而又同時傳送給相同的對象，便造成碰撞。

* exposed node problem：雙方聽得到對方的訊號，但同時可傳送給不同的對象。

* CSMA/CA(Collision Avoidance)

* RTS：Request to Send(廣播告訴周圍的節點說自己要送封包)

* CTS：Clear to Send(廣播告訴周圍的節點說自己要收封包)

* 送 RTS 的節點一定要收到 CTS 後才可以送封包，否則就等待一個隨機時間後再重送一次 RTS。

* RTS 和 CTS 的持續時間欄位(duration field)用來指明預約時間長短

* Distribution System(DS)：A distribution system that connects many APs

* Active Scanning(主動掃描)

  由節點主動送 Probe frames 然後接收基地台的 Probe response，看誰的訊號比較好，便發送連結要求訊框(association request frame)並等待回應。

* Passive Scanning(被動掃描)

  由 AP 週期性地(periodically)發送 Beacon frame(內容帶有 transmission rate)，節點可以透過傳送連結要求(association request frame)，來切換 AP。