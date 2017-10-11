* SA：source MAC address

* DA：destination MAC address

* Bridge

  frame forwarding、filtering、address learning、resolving possible loops

* Why Bridged LANs(BLAN)?

  reliability、performance、security、geography

* bridge收到一個封包後會先看database中有無這個位址，沒有的話就廣播至所有port(除了送來的port)，有的話就看目標port和接收的port是否是同一個，是的話就過濾(表示SA與DA在同一個網段中)，不是的話就繼續往前送。

* bridge收到封包後會做兩件事，一是轉送，二是學習。

* 為了提供網路穩定連結，橋接網路(BLAN)拓樸可以存在一些迴圈。

  在傳輸訊框以前，橋接網路的擴張樹必須先建立好。

  根據擴張樹的結構，任兩個橋接器之間只會有一個傳輸路徑。

* ID擁有最小識別碼的橋接器將會成為擴張樹中的根橋接器(root bridge)