###Testjuhtum 5

####Testjuhtumi ID: Arve tasumine

TC_5

####Seonduv(ad) nõue (nõuded)

E2 - Tellimuse sisetamine süsteemi

E26 - Toote lisamine tellimusele

E1 - Sisse- ja väljalogimine

J20 - Lukus kontot saab avada parooliga

E15 - MasterCardi ja Visa tugi

E12 - Tellimuse sulgemisel tehakse arve

J12 - Riigispetsiifilised maksud

E16 - Kaardimaksete jootraha

J3 - Kinkekaartidega tasumine

####Sisendid, mida testitava funktsionaalsuse verifitseerimisel kasutatakse.

* Vahetuse vanema või ettekandja kasutajatunnus “RoyalButler63” ja salasõna “AW2^9\T&43$u4Yy”.

* Eksisteerib tellimus, mille ID on 45 ning milles on järgnevad tooted:

  * JOOK ALOC-ACOC,  hind 30 € koguse 0,5 liitrit kohta

  * MAIUS SREKCINS, hind 5 € koguse 1 batooni kohta

  * PIZZA ETNAROTSIR, hind 45 € koguse 1 tükk kohta

  * MINERAALVESI AKSRÄV, hind 10 € koguse 0,5 liitrit kohta 

* Tellimuse summa on 100 €.

* Maksemeetod on kaardimakse. Kliendi kaardil on piisavalt raha maksmiseks, kliendi PIN on 6734, ja ta on püsiklient.

####Sammud, mida verifitseerimise protsessis läbitakse.

1. Süsteemist on välja logitud. Teenindaja logib sisse süsteemi kasutajatunnusega “RoyalButler63” ning salasõnaga “AW2^9\T&43$u4Yy”. 

 Eeldatav vahetulemus: avaneb kassasüsteemi kasutajaliides, milles on olemas nupp “Redigeeri tellimust”.

2. Isik vajutab nupule “Redigeeri avatud tellimusi”.

 Eeldatav vahetulemus: Avaneb vaade, kus süsteem kuvab tellimused (tabelina). 

3. Isik vajutab tellimusele, mille id on 45.

 Eeldatav vahetulemus: Ekraanil avaneb aken tellimuse ID-ga 45 ning sisendikast, mille all on toodud nimekiri toodetest ning mille kõrval on nupp “Sulge tellimus”.

4. Teenindaja vajutab nupule “Sulge tellimus”.

 Eeldatav vahetulemus: Ekraanil avaneb tasumata arve vaade, nimekiri toodetest ning arve summa. Lisaks on nupp “Esitatud kliendikaart”, millega saab kliendikaarti soodustust arvestada ning nupp “Maksma”.

5. Teenindaja vajutab nupule “Esitatud kliendikaart”.

 Eeldatav vahetulemus: avaneb aken, kus on nimekiri püsiklientidest, kust saab valida kliendi, kasutada autocomplete’i kliendi leidmiseks nime järgi või automaatselt leida kliendi kliendikaarti lugedes.

6. Teenindaja valib kliendi ning vajutab nuppu “Maksma”.
 
 Eeldatav vahetulemus: Summast arvestatakse maha püsikliendisoodustus (5%) ning avaneb aken, kust saab valida maksemeetodeid. On erinevad nupud erinevate maksemeetodite jaoks.

7. Teenindaja vajutab nuppu “Kaardimakse”.
   
 Eeldatav vahetulemus: avaneb aken, mis näitab, et oodatakse kaardimakse teostamist.

8. Teenindaja võtab kliendi pangakaarti ning asetab selle masinasse. Klient sisestab PIN-koodi 6734. 

 Eeldatav vahetulemus: makse teostamise ootamise aken sulgub ning kuvatakse teade, et makse on teostatud. Arve märgitakse süsteemis “Tasutud”. Süsteem prindib tšeki.

####Eeldatav lõpptulemus

Süsteemi on tekkinud arve, mille summa on 90 € ning see on märgitud tasutuks. 