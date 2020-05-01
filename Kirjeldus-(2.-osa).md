# Projekt Raamatukogu (with GUI)

Autorid: René Piik ja Sander Roosalu

## Kirjeldus

Programm võimaldab luua ja hallata isiklikku raamatukogude kataloogi. Programmi mõte on selle lihtsuses: raamatute nägemiseks, lisamiseks ja muutmiseks pole tarvis internetiühendust ega kasutada suuri ja keerulisi kasutajaliideseid. Programm on pigem väike (<500kB; on disk <1MB) ja kiire.

## Klassid ja paketid
### com.sarec
Vaikepakett, kus hoitakse kõiki programmi tööks olevaid faile

#### ConsoleInterface
_Singleton_ klass, mille kaudu kasutaja programmiga suhtleb. Siin paikneb kogu programmi loogika, mis seondub info käitlemisega. Klassi isend salvestab kasutaja sisestatud info ja programmi sulgemisel kirjutab selle failidesse.

#### Console
Jäänud klass projekti 1. osast. 2. osas sellega ei tegeleta, aga on jäänud.
Meetodis toimus kasutaja sisendi lugemine ja tõlgendamine.

#### Main
Siin luuakse klassi ConsoleInterface isend, mille kaudu suhtleb kasutaja programmiga. 

#### Startup
Klass, mille meetodit Initialize() jooksutatakse ühe korra uue _ConsoleInterface_ tüüpi objekti loomisel. Tagastab ./libs kausta salvestatud raamatukogude info.

#### Vars
Klass, kus hoitakse programmi töös kasutatavate erinevate muutujate andmeid. 

### com.sarec.components
#### Book
Raamatu klass, hoiustab raamatu isendiga seotud informatsiooni.

#### ISBN
Väike klass selleks, et uute raamatute info sisestamisel saaks kontrollida ISBN koodi õigsust.

#### Library
Raamatukogu klass, hoiustab _Book_ tüüpi objekte. Meetod Library.save() salvestab vastava raamatukogu info samanimelisse .csv faili ./libs/ kaustas.

#### NewLibraryStage
Klass selleks, et luua aken uue raamatukogu loomiseks. Tõstetud välja MainController.java-st, et tuua sinna selgust juurde.

#### PrimaryButton
Klass, mis extendib Button-it et seda saaks stiliseerida.

#### SecondaryButton
Sama eesmärk, mis PrimaryButton-il.

#### OperationType
Enum, mis hoiab võimalikke ConsoleInterface-i operatisoonitüüpe.

#### Status
Enum, mis hoiab võimalikke Book-objekti staatuseid

### com.sarec.controllers




## Protsess
Pärast projekti algse versiooni kirjutamist jagasime edasise töö laias laastus kaheks:
1. Andmete lugemine/kirjutamine (Sander)
2. Kasutajaga terminalis suhtlemine (René)

Kui mõlemad tööd said valmis, _merge_-sime harud ja tegime väikseid muudatusi edaspidi _master_ harusse. Suhtlesime teineteisega jooksvalt, kui tekkis uusi ideid ja probleeme koodiga, ning jagasime tööülesandeid kordamööda.

## Panus
### René
Kirjutas programmi algse versiooni jaoks klassid ISBN, _Library_ ja _Book_. Implementeeris kasutajaga suhtlemise klassi _ConsoleInterface_ abil.

### Sander
Kirjutas klassi _Startup_, ühtlustas keeleliselt kasutajaga suhtlemise, implementeeris andmete salvestamise ja lugemise .csv formaadis.

## Mured
Programm töötab hetkel Windowsi peal, töökindlus teistel operatisoonisüsteemidel ei ole teada ja oleks vaja Testida.

## Hinnang
Tööga saime hästi hakkama, ühtegi ületamatut muret ei tekkinud. Tulevikus saaks kindlasti kirjutada juurde graafilise liidese. Samuti tuleks mõelda pisut, kuidas teha raamatute (raamatukogude) lisamist ja andmete muutmist kasutajale mugavamaks.

## Testimine
Testimine toimus jooksvalt. Uute meetodite kirjutamisel testisime, kuidas need eri sorti sisendite puhul käituvad ja kas soovitud funktsionaalsus on tagatud. Pärast uue koodi kirjutamist lugesime ja testisime ka teineteise koodi.
