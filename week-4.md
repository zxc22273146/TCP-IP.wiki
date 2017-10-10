* SA：source MAC address

* DA：destination MAC address

* Bridge

  frame forwarding、filtering、address learning、resolving possible loops

* Why Bridged LANs(BLAN)?

  reliability、performance、security、geography

* bridge收到一個封包後會先看table中有無這個位址，沒有的話就廣播至所有port(除了送來的port)，有的話就看目標port和接收的port是否是同一個，是的話就過濾(表示SA與DA在同一個網段中)，不是的話就可以送出。