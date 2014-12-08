###Testjuhtum 4 : Kliendikaardi väljastamine

####Testjuhtumi ID: 

TC_4

####Seonduv(ad) nõue (nõuded):

E19 - Püsikliendikaardi väljastamine

J20 - Lukus kontot saab avada parooliga

E22 - Püsikliendi ostuajaloo kuvamine.

J5 - Rahvusvaheline kliendikaart.

####Sisendid, mida testitava funktsionaalsuse verifitseerimisel kasutatakse.

Vahetuse vanema või ettekandja kasutajatunnus “RoyalButler63” ja salasõna “AW2^9\T&43$u4Yy”.

Isik, kes pole varem registreeritud püsikliendiks. Olgu tema nimi Testi Keissu, tema e-mail testi.keissu@tarkvaratehnika.lv ning tema krediitkaardi (VISA) number 0000 0000 0000 0001.

Andmebaasis on 10 püsikliendi kirjet, mitte ühegil neist pole ID’ks 11.

####Sammud, mida verifitseerimise protsessis läbitakse.

1. Töötaja lukustab masina lahti kasutades oma kasutajatunnust ning parooli.

 Eeldatav vahetulemus: Kuvatakse avaleht.

2. Töötaja vajutab nuppu “Loo uus püsiklient”.

 Eeldatav vahetulemus: Töötajale kuvatakse kasutajaliides väljadega, kuhu on võimalik sisestada kliendi infot ning milles on ka nupp “Kinnita”.

3. Töötaja sisestab info järgmistesse väljadesse:

 * Eesnimi : Testi
 * Perenimi : Keissu
 * e-mail : testi.keissu@tarkvaratehnika.lv
 * krediitkaardi nr: 0000 0000 0000 0001

 Eeldatav vahetulemus: Kuvatakse endiselt sama kasutajaliides, aga kõik väljad on täidetud.

4. Töötaja vajutab nuppu “Kinnita”.

 Eeldatav vahetulemus: Süsteem kontrollib, kas sellise isikukoodiga inimene leidub andmebaasis. Kuna sellist isikut ei leidu, luuakse andmebaasi unikaalse ID’ga (11) kirje, mis sisaldab Testi Keissu andmeid. Töötajale kuvatakse aken, mis annab talle teada, et süsteem on kaardi omistamiseks valmis.

5. Töötaja salvestab selle unikaalse ID (11) omistamata kliendikaardile.
 
 Eeldatav vahetulemus: Kliendikaardiga on nüüd seotud Testi Keissu andmetega vastav andmebaasi kirje ID (11). Töötajale kuvatakse teade, mis annab talle teada, et info salvestamine õnnestus. Sellel teatel on ka “OK” nupp.

6. Töötaja vajutab “OK” nuppu.

 Eeldatav vahetulemus: Naasetakse avalehele.

####Eeldatav lõpptulemus:

Andmebaasis on kirje:

`ID - 11`

`Eesnimi - Testi`

`Perenimi - Keissu`

`e-mail - testi.keissu@tarkvaratehnika.lv`

`Krediitkaart - 0000 0000 0000 0001`

`Tühjale kliendikaardile on salvestatud antud kirje ID (11).`