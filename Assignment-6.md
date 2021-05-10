Hetkel on meie rakenduses võimalik salvestada endale ainult märkmeid. Selleks kasutasime ASyncStoraget, mis oli päris kerge. Selle dokumentatsioonist oli kerge aru saada, ning seal oli kohe kirjas ka näidiskood, mida sai kopeerida.

Probleeme tekkis state-i salvestamise loogikaga. Lahenduseks oli salvestada muudatused otse localStoragesse ning useEffectiga lugeda seda samaaegselt localstoragest välja. Esialgselt meie muudatused pushititi koheselt ka state-i, kuid siis ei olnud localstorage ja state kooskõlas.

![](https://i.imgur.com/V9NmsuO.png)

