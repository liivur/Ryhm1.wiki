###Testjuhtum 2. Tellimuse poolitamine

####Testjuhtumi ID:
 
TC_2

####Seonduv(ad) nõue (nõuded):

E2 - Tellimuse sisestamine süsteemi

E9 - Tellimuse poolitamine

E1 - Sisse- ja väljalogimine

E6 - Tellimuses olevad tooted kuvada tabelina

E8 - Tellimust saab lahti jätta

J20 - Lukus kontot saab avada parooliga

V3 - Tellimuse redigeerimine

####Sisendid, mida testitava funktsionaalsuse verifitseerimisel kasutatakse. Pöörame tähelepanu piirjuhtudele ning erinditele.

* Vahetuse vanema või ettekandja kasutajatunnus “RoyalButler63” ja salasõna “AW2^9\T&43$u4Yy”.
Kasutajatunnuse “RoyalButler63” ID, mis on 1.

* Lahti olev tellimus, kuhu on lisatud vähemalt üks toode. Juhul, kui on lisatud täpselt üks toode, peab selle toote kogus olema rohkem kui 1.

* Antud testis on tegu järgmise tellimusega:

  - ID - 1, ettekandja ID - 1
  - Toode #1 : JOOK ALOC-ACOC - kogus 2tk
  - Toode #2 : MAIUS SREKCINS kogus 1tk

####Sammud, mida verifitseerimise protsessis läbitakse.

1. Eeldame, et töötaja on automaatselt välja logitud. Töötaja sisestab oma kasutajatunnuse ning salasõna.

 Eeldatav vahetulemus: Töötajale ilmub tabelina ette tellimus ID’ga 1.

2. Töötaja vajutab nuppu “Jaga tellimus”
 
 Eeldatav vahetulemus: Töötajale ilmub ette kasutajaliides, mis võimaldab tal tooteid viia teisse tellimusse. Kasutajaliidese vasakul pool on tabeli ridades kõik tellimuses olevad tooted, kasutajaliidese paremal pool on tabeli read tühjad.

3. Töötaja vajutab Toote #2 : MAIUS SREKCINS peale. Toode liigub paremasse tabelisse.

4. Töötaja vajutab Toote #1 : JOOK ALOC-ACOC peale. Töötajale ilmub ette aken, mis küsib kui mitu ühikut sellest tootest viia uute tellimusse. Töötaja valib koguseks 1.

 Eeldatav vahetulemus: Töötajal on ees kasutajaliides, milles on kaks tabelit: vasakul olevas tabelis on järel Toode #1 : JOOK ALOC-ACOC kogusega 1 ning paremas tabelis on Toode #1 : JOOK ALOC-ACOC kogusega 1 ning Toode #2 : MAIUS SREKCINS kogusega 1.

5. Töötaja vajutab nuppu “Kinnita”.

 Süsteem loob uue tellimuse ID’ga 2, kuhu on lisatud ettekandja vastav ID 1. Sinna tellimusse on lisatud kõik tooted, mis olid eelnevalt kasutajaliidese paremas tabelis.

####Eeldatav lõpptulemus

Süsteemis on kaks tellimust, ID’dega 1 ja 2, mille ettekandja ID’d on mõlemad 1. Tellimustes on töötaja poolt jagatud tooted.