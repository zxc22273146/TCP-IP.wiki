### 區域網路可靠傳輸技術(Reliable Transmission)

* 封包後面的檢查碼為CRC(Cyclic Redundancy Check)

* 可靠傳輸：傳送ACK和等待Timeout

  Automatic Repeat reQuest(ARQ)

  Stop and Wait Protocol

  利用1 bit sequence number可以解封包重複傳送的問題(Frame 0、ACK 0、Frame 1、ACK 1、Frame 0...)

* Stop and Wait Protocol的缺點：效率不佳，因為每次傳送後必須等回應，且每次只能有一個frame傳送。