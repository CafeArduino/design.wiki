# Endlicher Automat - Kaffeemaschine

Die Funktionsweise wird durch einen [*Endlichen Automaten*](https://de.wikipedia.org/wiki/Endlicher_Automat) (engl. [*State Machine*](https://en.wikipedia.org/wiki/Finite-state_machine)) dargestellt.

Folgende Zustände sind definiert:
* **[standby](State_Standby) (*"s"*)**: Die Kaffeemaschine hat Strom, allerdings ist sie noch nicht betriebsbereit.
* **[booting](State_Booting) (*"bo"*)**: Die Kaffeemaschine bereitet sich auf den Betrieb vor, d.h. sie heizt sich vor (heating up).
* **[ready](State_Ready) (*"r"*)**: Die Kaffeemaschine ist betriebsbereit und wartet auf einen User.
* **[authenticated](State_Authenticated) (*"a"*)**: Ein User hat sich authentifiziert. Nun kann eine Kaffee-Taste gedrückt werden.
* **[brewing](State_Brewing) (*"br"*)**: Die Kaffeemaschine kocht Kaffee.
* **[needs_maintenance](State_Needs_Maintenance) (*"nm"*)**: Die Kaffeemaschine ist nicht betriebsbereit, da der User bspw. Wasser nachfüllen muss.

Mögliche Inputs:
* **Power button (*"pb"*)**: Betätigung des Ein-/Aus-Buttons durch den User.
* **Coffee button (*"cob"*)**: Betätigung einer Kaffee-Taste durch den User.
* **Maintenance sensor (*"ms"*)**: Input, ob der User bspw. Wasser nachfüllen muss. Wird z.B. durch einen Taster/Schalter am Gerät simuliert. Es gibt zwei Zustände:
	* ms_true (ms_t)
	* ms_false (ms_f)
* **Standby sensor (*"ss"*)**: Input, ob sich die Kaffeemaschine im Standby-Modus befindet.
	* ss_true (ss_t)
	* ss_false (ss_f)
* **Authenticated input (*"ai"*)**: Eingabe vom Authentifzierungsgerät, dass sich ein User authentifiziert hat.
* **Cancel button (*"cab"*)**: Betätigung des Cancel-Buttons (-> Verlassen des *authenticated*-Zustands).

Grafische Umsetzung:
![](https://s33.postimg.org/h4t9xxkr3/Endlicher_Automat_-_Kaffeemaschine.png)