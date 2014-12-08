##Ülesanne 1. Testimise plaan

Lõime verifitseerimiseks testimise plaani "Koduülesanne nr. 1" saadud funktsionaalsete nõuete põhjal. Kasutame _Google spreadsheet_ ‘i projektiplaani arendusena:

**Testimise plaan arvutustabelina [kättesaadav siit](https://docs.google.com/spreadsheets/d/1QoBkbHPVjFgMuomURvYQnaK70XKDJQd3dr4G3TLDYI0/edit?usp=sharing)**.

Vastavalt ülesandele valime vähemalt 50 funktsionaalset nõuet antud ülesande jaoks. Testimise plaani arvutustabelis on vastavalt ülesande korraldusele järgnev sisu:

* Verifitseeritav funktsionaalsus
* Verifitseerija (iga funktsionaalse nõude kohta)
* Verifitseeritava funktsionaalsuse kasutussagedus: madal/keskmine/kõrge (iga funktsionaalse nõude kohta)
* Potentsiaalne kahju ärile rikke korral:madal/keskmine/kõrge (iga funktsionaalse nõude kohta)
* Prioriteet: madal/keskmine/kõrge (iga funktsionaalse nõude kohta)
* Eeldatav testimisele kuluv ajakulu ühikutes "person-hours" (iga funktsionaalse nõude kohta). Mõistlik on teha "Eeldatava testimisele kuluva ajakulu" hinnang pärast "Lab7: Ülesande 2" lõpetamist, sest testjuhtumite disainimine annab kogemuse sellest, kui palju tööd peab tegema ning pärast pärast "Lab7: Ülesande 2" lõppu on lihtsam anda hinnangut ajakulule.

**Verifitseeritav funktsionaalsus** on lihtsalt funktsionaalne nõue. 

**Verifitseerija** on üks rühmaliikmetest. 

**Kasutussagedus** on meie hinnang funktsionaaluse kasutamise sagedusele. Kui näiteks seda kasutatakse harva, nagu raportit nädala lõpus, siis selle kasutussageduseks on "madal". Kui näiteks seda kasutatakse tihit, nagu tellimuse avamist, siis selle kasutussageduseks on "kõrge".

**Potentsiaalne kahju ärile rikke korral** peaks näitama, kui kriitiline see funktsionaalsus on äriprotsessile. Kui vaadeldava rikke korral ei saa vastu võtta makseid, siis loomulikult peaks olema potentsiaalne kahju näitaja "kõrge".

**Prioriteet** tuleneb kasutussagedusest ja potsentsiaalsest kahjust . Kui mõlemad on väärtusega "kõrge", siis ka  prioriteet on samuti "kõrge". Kui mõlemad on väärtusega "madal", siis ka  prioriteet on samuti "madal". Aga, kui need on erineva väärtusega, tuleb ise otsustada, milline väärtus vastab prioriteedile.

**Eeldatav testimisele kuluv ajakulu** võib olla numbriline ühikutes  "person-hours" või defineeritud kui klassidena "madal/keskmine/kõrge". Kui kasutame kIasse "madal/keskmine/kõrge", siis tuleb defineerida numbriline vahemik ühikutes  "person-hours" iga klassi kohta. **Eeldatav testimisele kuluv ajakulu** sisaldab testiks valmistumist (testklasside disaini), testjuhtumi käivitamist ja käivitamise tulemustest raporteerimist. **Eeldatav testimisele kuluv ajakulu** ei sisalda toimingut "debugging" ja probleemi parandamist.


Ülesandes 1 saab kaetud "kes" ja "mida" testib. Ülesandes 2 saab kaetud "kuidas" testib.