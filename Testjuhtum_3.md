###Testjuhtum 3: Lattu toote lisamine

####Testjuhtumi ID: 

TC_3

####Seonduv(ad) nõue (nõuded)

J17 - Uue toote lisamine lattu

E1 - Sisse- ja väljalogimine

J20 - Lukus kontot saab avada parooliga

####Sisendid, mida testitava funktsionaalsuse verifitseerimisel kasutatakse.

* Laotöötaja konto nimi on “Laotöötaja13” ja parool “TestLaoMee$”.
* Lattu sisestatavad tooted:
  - Tootegrupp: JÄOK, nimi: Coca-Cola$, tootekood: 5384923, vaikehind: 30 €, ühik:0,5l, hind Eestis: 20€
  - Tootegrupp: JÄOK, nimi: Coca-Cola$, tootekood: 5384923, vaikehind: 30 €, ühik:0,5l, hind Eestis: 20€
  - Tootegrupp: PIZZA, nimi: Ristorante, tootekood: 5490343, vaikehind 65 €, ühik: 1 tükk

####Sammud, mida verifitseerimise protsessis läbitakse.

1. Süsteemist on välja logitud. Isik logib sisse süsteemi kasutajatunnusega “Laotöötaja13” ning salasõnaga “TestLaoMee$”. 

 Eeldatav vahetulemus: avaneb süsteemi administreerimisliides, milles on olemas nupp “Lisa toode”.

2. Isik vajutab nuppu “Lisa toode”.

 Eeldatav vahetulemus: Ekraanil avaneb aken väljadega toote nime, tootekoodi, vaikehinna, ühiku ning tootegrupi lisamiseks (tootegrupi saab valida olemasolevate gruppide nimekirjast). Andmete sisestamise lahtrite kõrval on eraldi välja, kuhu kasutaja saab lisada riigisiseseid hindu. Välja kõrval on vastav riigilipp.

3. Isik  lisab sisendikastidesse tootegrupp: [JÄOK], nimi: [Coca-Cola$], tootekood: [5384923], vaikehind: [30 €], ühik: [0,5l] ja riigisiseseks hinnaks eestis: [20 €].

 Eeldatav vahetulemus: Sisendiväljad on täidetud vastavalt eelmainitud andmetele.

4. Isik vajutab nuppu “Kinnita”.

 Eeldatav vahetulemus: Aken sulgub ning kuvatakse teade, et toode on lisatud.

5. Kasutaja vajutab nuppu “OK”.

 Eeldatav vahetulemus: Teade sulgub ning kasutaja viiakse tagasi süsteemi administreerimisliidesesse.

6. Kasutaja vajuab nuppu “Lisa toode”:

 Eeldatav vahetulemus: Ekraanil avaneb aken väljadega toote nime, tootekoodi, vaikehinna, ühiku ning tootegrupi lisamiseks (tootegrupi saab valida olemasolevate gruppide nimekirjast). Andmete sisestamise lahtrite kõrval on eraldi välja, kuhu kasutaja saab lisada riigisiseseid hindu. Välja kõrval on vastav riigilipp.


7. Isik  lisab sisendikastidesse tootegrupp: [JÄOK], nimi: [Coca-Cola$], tootekood: [5384923], vaikehind: [30 €], ühik: [0,5l] ja riigisiseseks hinnaks eestis: [20 €].

 Eeldatav vahetulemus: Sisendiväljad on täidetud vastavalt eelmainitud andmetele.

8. Isik vajutab nuppu “Kinnita”.

 Eeldatav vahetulemus: Kuvatakse teade, et selline toode on juba andmebaasis koos valikuga andmeid muuta või siirduda olemasoleva toote vaatesse.

9. Kasutaja vajutab nuppu “Muuda andmeid”.

 Eeldatav vahetulemus: Kuvatud teade sulgub ning kasutaja saab uuesti sisendkastidesse sisestada.

10. Kasutaja sisestab nime: [Coca-Cola Light] ja tootekood: [8958493] ning vajutab nuppu “Kinnita”.
    
 Eeldatav vahetulemus: Aken sulgub ning kuvatakse teade, et toode on lisatud.

11. Kasutaja vajutab nuppu “OK”.

    Eeldatav vahetulemus: Teade sulgub ning kasutaja viiakse tagasi süsteemi administreerimisliidesesse.

12. Kasutaja vajuab nuppu “Lisa toode”:

 Eeldatav vahetulemus: Ekraanil avaneb aken väljadega toote nime, tootekoodi, vaikehinna, ühiku ning tootegrupi lisamiseks (tootegrupi saab valida olemasolevate gruppide nimekirjast). Andmete sisestamise lahtrite kõrval on eraldi välja, kuhu kasutaja saab lisada riigisiseseid hindu. Välja kõrval on vastav riigilipp.

13. Isik  lisab sisendikastidesse tootegrupp: [PIZZA], nimi: [Ristorante], tootekood: [5490343], vaikehind: [65 €] ja ühik: [1 tükk].

 Eeldatav vahetulemus: Sisendiväljad on täidetud vastavalt eelmainitud andmetele.

14. Isik vajutab nuppu “Kinnita”.

 Eeldatav vahetulemus: Aken sulgub ning kuvatakse teade, et toode on lisatud.

15. Kasutaja vajutab nuppu “OK”.
 
 Eeldatav vahetulemus: Teade sulgub ning kasutaja viiakse tagasi süsteemi administreerimisliidesesse.

####Eeldatav lõpptulemus

3 uut toodet on salvestatud süsteemi ning on nähtavad toodete tabelis.

* Tootegrupp: JÄOK, nimi: Coca-Cola$, tootekood: 5384923, vaikehind: 30 €, ühik:0,5l, hind Eestis: 20€
* Tootegrupp: JÄOK, nimi: Coca-Cola Light, tootekood: 8958493, vaikehind: 30 €, ühik:0,5l, hind Eestis: 20€
* Tootegrupp: PIZZA, nimi: Ristorante, tootekood: 5490343, vaikehind 65 €, ühik: 1 tükk
