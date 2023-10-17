Dátum: 17.10.2023 13:00
Prítomní: Oliver, Adam, Šimon, Jozef

***
## Agenda:
* Zhrnutie práce od posledného stretnutia
* Diskusia o technológiách
* Plán práce na návrhu IS
* Rozdelenie úloh na ďalší týždeň

## Zápisnica
* Zhrnutie práce od posledného stretnutia
  * Doplnili sme KP
  * KP bolo odoslané cvičiacemu 16.10.
  * Zadávatelia schválili poznámky s pripomienkami
  * Od zadávateľa sme dostali Excel súbor, ktorý sa aktuálne používa na evidenciu fliaš

* Diskusia o technológiách
  * Rozhodli sme sa IS implementovať ako webovú aplikáciu
  * Za základe znalostí členov tímu sme ako jazyk implementácie zvolili Python a HTML/CSS/JS.
  * Porozprávali sme sa o dostupných webových technológiách v Pythone:
    * *Flask*: minimalistický [webový framework](https://flask.palletsprojects.com/en/3.0.x/quickstart/#a-minimal-application), práca s databázou pomocou externých doplnkov, zabezpečenie systému a prihlasovania je nutné riešiť samostatne
    * *Django*: [plnohodnotný webový framework](https://flask.palletsprojects.com/en/3.0.x/quickstart/#a-minimal-application), práca s databázou je vstavaný komponent frameworku, veľký dôraz na bezpečnosť a efektivitu vývoja
    * Tím preferuje využitie Django frameworku, na ktorom budeme stavať náš IS.
  * Na štýlovanie systému využijeme knižnicu [Bootstrap](https://getbootstrap.com).
  * Treba sa pozrieť na možnosti týkajúce sa rozoznávania manometrov (TODO).
  * Taktiež zistiť skenovanie čiarových kódov pomocou prehliadača na mobile (TODO).
  * Treba zistiť od zadávateľa dostupnosť servera, na ktorom bude IS bežať (prípadne možno cvičiaci?).

* Plán práce na návrhu
  * dátový model, popis formátov súborov
  * návrh rozhrania (UI) + konzultácia so zadávateľom
  * návrh častí systému a komunikácia medzi nimi + UML component diagram
  * nejaký UML state/sequence diagram
  * vysvetlenie architektúry IS
  * popis využitých technológií
  * základný popis deploymentu – kde bude bežať, ako bude bežať
  * popis vonkajších interfejsov

## Plán na najbližší týždeň:

* Individuálna práca na pridelených úlohách.
