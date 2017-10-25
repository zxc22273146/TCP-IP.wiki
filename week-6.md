### 區域網路可靠傳輸技術(Reliable Transmission)

* 封包後面的檢查碼為CRC(Cyclic Redundancy Check)

* 可靠傳輸：傳送ACK和等待Timeout

  Automatic Repeat reQuest(ARQ)

  Stop and Wait Protocol

  利用1 bit sequence number可以解封包重複傳送的問題(Frame 0、ACK 0、Frame 1、ACK 1、Frame 0...)

* Stop and Wait Protocol的缺點：效率不佳，因為每次傳送後必須等回應，且每次只能有一個frame傳送。

* Sliding Window Protocol：一次送多個frame，並接收多個ACK。

  Sending Window Size(SWS)：一個可以送的封包量

  Last Acknowledgement Received(LAR)

  Last Frame Sent(LFS)

  LFS-LAR<=SWS

  Receiving Window Size(RWS)

  Largest Acceptable Frame(LAF)

  Last Frame Received(LFR)

  LAF-LFR<=RWS

* Cumulative Acknowledgement

  sequence number to ACK(編號是多少就表示之前的封包都已收到，但編號所指的還沒。例：收到1、3、4、5，但2還沒收到，所以編號會是2。)