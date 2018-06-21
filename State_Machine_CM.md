# Endlicher Automat - Kaffeemaschine

Die Funktionsweise wird durch einen [*Endlichen Automaten*](https://de.wikipedia.org/wiki/Endlicher_Automat) (engl. [*State Machine*](https://en.wikipedia.org/wiki/Finite-state_machine)) dargestellt.

Folgende Zustände sind definiert:
* **[ready](State_Ready) (*"r"*)**: Die Kaffeemaschine ist betriebsbereit und wartet auf einen User.
* **[authenticated](State_Authenticated) (*"a"*)**: Ein User hat sich authentifiziert. Nun kann eine Kaffee-Taste gedrückt werden.
* **[brewing](State_Brewing) (*"br"*)**: Die Kaffeemaschine kocht Kaffee.
* **[fail](State_Fail) (*"f"*)**: Die Kaffeemaschine hat Strom, allerdings ist sie noch nicht betriebsbereit.
* **[unknown_user](State_Unknown_User) (*"uu"*)**: Ein unbekannter RFID-Token wurde bemerkt.
* **[coffee_ready](State_Coffee_Ready) (*"cr"*)**: Ein Kaffe wurde (hoffentlich) ausgegeben. Sollte der Nutzer keinen erhalten haben, kann er über den Cancel-Button die Abrechnung abbrechen. 

Mögliche Inputs:
* **Coffee button (*"cob"*)**: Betätigung einer Kaffee-Taste (von vier) durch den User.
* **Authenticated input (*"ai"*)**: Eingabe vom Authentifzierungsmodul, dass sich ein User authentifiziert hat.
* **Cancel button (*"cab"*)**: Betätigung des Cancel-Buttons.

Grafische Umsetzung:
![](https://s19.postimg.org/wqna5teab/Endlicher_Automat_-_Kaffeemaschine.png)