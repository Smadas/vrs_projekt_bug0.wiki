Špecifikácia VRS projekt - bug 0 algoritmus


Ciele
Našim cieľom je smerovať vozidlo smerom určeným príkazom z PC odoslaným cez sériovú linku, ktorý obsahuje informáciu o uhle odchýlenia od magnetického severu Zeme. Počas toho ako vozidlo pôjde sa musí obchádzať prípadné prekážky. 




Osnova fungovania vozidla
Vozidlo pôjde určeným smerom v magnetickom poli Zeme,  o ktorom dostane informáciu z PC cez sériovú linku (tú prípadne doplníme bluetooth modulom).Vozidlo sa bude riadiť bug 0 alebo (bug 1, 2) algoritmom.
Riadiaci algoritmus bude vyhodnocovať informácie:
Senzorov vzdialenosti - ultrazvukový snímač vzdialenosti
Smer vozidla - trojosí magnetometer
Motory budú riadené pomocou PWM signálu z časovačov procesora.
Akčná veličina, ktorú bude sprostredkúvať PWM signál bude vytváraná regulátorom polohy alebo rýchlosti.


Potrebné programové súčasti
Sériová linka, s prerušeniami pri prijatí
Riadiaci bug algoritmus, vyvolávaný prerušeniami, teda udalosťami 
Určovanie vzdialenosti prekážok z ultrazvukového snímača prekážok
Určovanie smerovania vozidla z magnetometra cez I2C zbernicu
PWM signál pre pohony vozidla


Fungovanie vozidla:
Vozidlu pošleme odchýlku od smerovania k magnetickému severu Zeme, kam má smerovať cez sériovú linku. Vozidlo pôjde týmto smerom a ak narazí na prekážku, tak ju obíde. Pohyb vozidla budeme riešiť pomocou 2 motorov, ktoré budú ovládané H mostíkmi. Zvukové snímače budú detekovať prekážky, ktorú bude vozidlo kopírovať po ľavej alebo pravej strane. Po prejdení prekážky sa vozidlo opäť natočí do definovaného smeru.


Hardvér
Diferenciálny podvozok + motory
Tužkové baterky
3x zvukový snímač 2x srf08 1x srf05
Trojosí MEMS magnetometer HCM5883
Káble
10x FEMALE-FEMALE káble
10x FEMALE-MALE káble
10x MALE-MALE káble
Bluetooth modul HC-06
6x Rezistor 1k8 pre zvukáče

![umiestnenie senzorov](http://robotics.smadas.net/bug0robotSenzory.jpg)
Obrázok možností umiestnenia senzorov.

Ďalšia stránka: [Návrh riešenia a rozdelenie úloh](https://github.com/Smadas/vrs_projekt_bug0/wiki/N%C3%A1vrh---V%C3%BDvojov%C3%BD-diagram-a-%C3%BAlohy-prispievate%C4%BEov)