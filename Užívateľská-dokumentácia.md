**Upozornenie:** Toto zariadenie nie je vhodné pre deti do 15 rokov. Neprikladajte zdroje magnetického poľa silnejšie ako 10gaussov k žiadnej časti robota.

Robot je riadaný jednočipovým mikropočítačom stm32l152RE, v ktorom je naprogramovaný firmware na základe algoritmu bug0. Tento algoritmus sa riadí na základe ultrazvukových dialkomerov, ktoré mu pomáhajú vyhnúť sa prekážkam a magnetorezistívneho kompasu, ktorý mu pomáha udržiavať smer.
## Správanie robota a jeho ovládanie
Robot vykonáva príkazi, ktoré mu užívateľ odošle pomocou sériovej linky sprostredkovanej bluetooth modulom. Po zapnutí robota je robot v standby režime. V tomto režime iba bliká kontrolná zelená LED s frekvenciou 1Hz a po sériovej linke odosila 0xFF, aby užívateľ vedeľ, že sa podarilo nadviazať spojenie s robotom.<br>
Aktiváciou robota príkazom "x" sa robot začne pohybovať žiadaným smerom, ktorý je defaultne nastavený na Sever a bude obchádzať prípadné prekážky. Ak je robot aktívny, tak s frekvenciou 2Hz odosiela na sériovú linku uhol smerovania robota.
Smerovanie robota je možné kedykoľvek zmeniť príkazom "c()", kde zátvorky je možné nahradiť číslom 0 - 7. Takisto môžeme spustiť debug mód odoslaním príkazu "d", v ktorom bude robot odosielať na sériovú linku rôzne dáta.

### Protokol ovládania robota
Pre nadviazanie spojenia s robotom je potrebné spustiť na PC serial terminal a pripojiť sa na príslušný virtuálny sériový port. Potom je tento port možné otvoriť a začať komunikáciu s robotom. Robot by mal posielať v hexa formáte 0xFF, čo indikuje, že robot nie je aktivovaný. Po aktivovaný (poslaním znaku x) sa robot rozbehne a bude posielať aktuálny smer.

x - aktivuj/deaktivuj robot<br>
d - spusti debug<br>
c() - zmen smerovanie robota. <br>
<br>
**Ovládanie smeru robota**<br>
c0 - sever<br>
c1 - severo-západ<br>
c2 - západ<br>
c3 - juho-západ<br>
c4 - juh<br>
c5 - juho-východ<br>
c6 - východ<br>
c7 - severo-východ<br>