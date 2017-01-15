 ![Vývojový diagram main funkcie](http://robotics.smadas.net/vyvojak.png)
Kazdy bude mat vytvoreny svoj vlastny header a source file. Jedno zariadenie = jeden header file. Namerane data sa budu citat pravdepodobne v preruseniach a v geteroch prepocty. Objektovo to asi robit nebudeme, spravil som to takto len ilustracne (miesto objektu bude header file, kde budu funkcie). Napisal som to len ako navrh, ak mate nejake napady dajte vediet a prisposobime to podmienkam.
## Adam Sojka
Pravdepobne budes mat 3 zdrojaky kedze zvukace su trocha odlisne. Funkcie:
bool sensor.init() – inicializacia periferii a sensora
double sensor.getDistance() – bude robit prepocty nameranej hodnoty na realnu hodnotu napr. cm. Bude vracia vzdialenost od prekazky, ak nebude zachytena ziadna prekazka moze vracia zaporne cislo.
## Martin Ivan
bool motor.init() – inicializacia periferii
void motor.setSpeed(int x) – nastavi rychlost motora zo zvoleneho rozsahu integerov napr. z 0-255
## Adrián Kubán
bool kompas.init() – inicializacia periferii
bool kompas.calibrate() – pravdepodobne pri starte bude treba nejak kalibrovat kompas
bool kompas.computeBias() – neviem, ci kompas ma nejaky offset ak ano tak ho bude treba na starte vypocitat
double kompas.getBearing() – bude robit prepocty nameranych hodnot a bude vraciat uhol. 0 bude sever.
## Michal Dobiš
bool bluetooth.init() – inicializacia periferii
bool bluetooth.start() – bude vraciat true ak bola detekovana startovacia podmienka.
double bluetooth.getGoal() – bude vraciat ziadany uhol, v preruseni sa bude moct tento ziadany uhol zmenit, defaultne bude 0 (sever).
Strukturu komunikacie bude treba este vymysliet a dohodnut, aby sa vedelo kedy sa zadava start/stop a kedy sa zadava ziadany ciel.
Main program je navrhnuty v diagrame.
Main funkcie:
void robot.goForward(int x) – pokyn robotovi, aby isiel rovno urcenou rychlostou
bool robot.turn(double angle) – robot sa bude otacat na mieste, az kym nedosiahne zadane otocenie
bool robot.turnBack(double angle) – robot sa bude otacat spat o zadany uhol
double robot.hasBearingError() – bude vraciat chybu v ziadaneho uhla

Ďalšia stránka: [Finálne riešenie hlavného algoritmu](https://github.com/Smadas/vrs_projekt_bug0/wiki/Hlavny-algoritmus---finalne-riesenie)
