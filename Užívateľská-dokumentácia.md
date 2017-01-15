**Upozornenie:** Toto zariadenie nie je vhodné pre deti do 15 rokov. Neprikladajte zdroje magnetického poľa silnejšie ako 10gaussov k žiadnej časti robota.

Robot je riadaný jednočipovým mikropočítačom stm32l152RE, v ktorom je naprogramovaný firmware na základe algoritmu bug0. Tento algoritmus sa riadí na základe ultrazvukových dialkomerov, ktoré mu pomáhajú vyhnúť sa prekážkam a magnetorezistívneho kompasu, ktorý mu pomáha udržiavať smer.
## Správanie robota a jeho ovládanie
Robot vykonáva príkazi, ktoré mu užívateľ odošle pomocou sériovej linky sprostredkovanej bluetooth modulom. Po zapnutí robota je robot v standby režime. V tomto režime iba bliká kontrolná zelená LED s frekvenciou 1HZ a po sériovej linke odosila 0xFF aby užívateľ vedeľ, že sa podarilo nadviazať spojenie s robotom.
Aktiváciou robota príkazom x sa robot začne pohybovať žiadaným smerom, ktorý je defaultne nastavený na Sever.
Protokol ovládania robota
x - aktivuj/deaktivuj robot
d - spusti debug
c() - zmen smerovanie robota. 
Ovládanie smeru robota<br>
c0 - sever<br>
c1 - severo-západ<br>
c2 - západ<br>
c3 - juho-západ<br>
c4 - juh<br>
c5 - juho-východ<br>
c6 - východ<br>
c7 - severo-východ<br>