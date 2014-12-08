###Testjuhtum 1. Uue tellimuse loomine ja redigeerimine

####Testjuhtumi ID:

TC_1

####Seonduvad nõuded:  

E1 - Sisse- ja väljalogimine

E2 - Tellimuse sisestamine süsteemi

E9 - Tellimuste poolitamine

E26 - Toote lisamine tellimusele

E4 - Toodete lisamisel otsimine

E6 - Süsteem kuvab tellimused (tabelina)

E7 -  Tellimuses olevad tooted kuvada tabelina

E8 - Tellimust saab lahti jätta

V3 - Tellimuse redigeerimine

E11 - Tellimuse limiidi eemaldamise võimalus

E4 -  Toodete lisamisel otsimine

J20 - Lukus kontot saab avada parooliga

E5 - Otsingu _autocomplete_

####Sisendid, mida testitava funktsionaalsuse verifitseerimisel kasutatakse.

* Vahetuse vanema/ettekandja kasutajatunnus “RoyalButler63” ja salasõna “AW2^9\T&43$u4Yy”.

* Tellimusse sisestatavad tooted:

  - JOOK ALOC-ACOC,  hind 30 € koguse 1tk = 0,5 liitrit kohta

  - MAIUS SREKCINS, hind 5 € koguse 1 batooni kohta

  - PIZZA ETNAROTSIR, hind 65 € koguse 1 tükk kohta

  - MINERAALVESI AKSRÄV, hind 10 € koguse 1tk = 0,5 liitrit kohta

####Sammud, mida verifitseerimise protsessis läbitakse.

Eeldame, et tellimuse limiit on 90 €.

1. Süsteemist on välja logitud. Isik logib sisse süsteemi kasutajatunnusega “RoyalButler63” ning salasõnaga “AW2^9\T&43$u4Yy”. 

 Eeldatav vahetulemus: avaneb kassasüsteemi kasutajaliides, milles on olemas nupp “Uus tellimus”.

2. Isik vajutab nuppu “Uus tellimus”.

 Eeldatav vahetulemus: Ekraanil avaneb aken tellimuse ID-ga ning sisendikast, mille all on toodud nimekiri toodetest ning mille kõrval on nupp “Lisa tellimusele”.

3. Isik  lisab sisendikasti  [MAIUS SREKCINS] ja koguseks [2]. Lisamisel võib kasutada sisendikasti trükkimist või toote otsimist müügil olevatest toodete nimekirjast valimist või otsingu _autocomplete_ abi.

 Eeldatav vahetulemus: otsingukastis on nimi MAIUS SREKCINS ning kogus [2].

4. Isik vajutab nuppu “Lisa tellimusele” .

 Eeldatav vahetulemus: otsingukast on taas tühi. Antud tellimuse tabelisse lisandus MAIUS SREKCINS, 2, 10 €.

5. Isik  lisab sisendikasti  [MINERAALVESI AKSRÄV] ja koguseks [1]. Lisamisel võib kasutada sisendikasti trükkimist või toote otsimist müügil olevatest toodete nimekirjast valimist või otsingu _autocomplete_ abi.

 Eeldatav vahetulemus: otsingukast on taas tühi. Antud tellimuse tabelisse lisandus MINERAALVESI AKSRÄV, 1, 10 €.

6. Isik vajutab nupule “Jäta tellimus avatuks”.

 Eeldatav vahetulemus: Sulgub otsingukasti vaade. Avaneb esialgne kassasüsteemi kasutajaliides, milles on olemas nupp “Uus tellimus”, kuid on olemas ka nupp “Redigeeri avatud tellimusi”.

7. Isik vajutab nupule “Redigeeri avatud tellimusi”.

 Eeldatav vahetulemus: Avaneb vaade, kus süsteem kuvab tellimused (tabelina). 

8. Isik vajutab tellimusele, mis loodi punktis 2.

 Eeldatav vahetulemus: Ekraanil avaneb aken tellimuse ID-ga ning sisendikast, mille all on toodud nimekiri toodetest ning mille kõrval on nupp “Lisa tellimusele”.

9. Isik  lisab sisendikasti  [PIZZA ETNAROTSIR] ja koguseks [1]. Lisamisel võib kasutada sisendikasti trükkimist või toote otsimist müügil olevatest toodete nimekirjast valimist või otsingu _autocomplete_ abi.

 Eeldatav vahetulemus: otsingukast on taas tühi. Antud tellimuse tabelisse lisandus PIZZA ETNAROTSIR, 1, 65 €.

10. Isik  lisab sisendikasti  [JOOK ALOC-ACOC] ja koguseks [1]. Lisamisel võib kasutada sisendikasti trükkimist või toote otsimist müügil olevatest toodete nimekirjast valimist või otsingu _autocomplete_ abi.

 Eeldatav vahetulemus: avaneb pop-up aken, mis teavitab isikut tellimuse limiit 90 € on ületamisel. Valida on kahe nupu vahel “Jaga tellimus pooleks” või “Tellija on püsiklient/krediitkaardi omanik” .

11. Kuna testimine tellimuse poolitamist allpool, siis isik valib “Tellija on püsiklient/krediitkaardi omanik”.

 Eeldatav vahetulemus: otsingukast on taas tühi. Antud tellimuse tabelisse lisandus JOOK ALOC-ACOC, 1, 30 €.

12. Isik vajutab nupule “Jäta tellimus avatuks”.

 Eeldatav vahetulemus: Sulgub otsingukasti vaade. Avaneb esialgne kassasüsteemi kasutajaliides, milles on olemas nupp “Uus tellimus”, kuid on olemas ka nupp “Redigeeri avatud tellimusi”.

####Eeldatav lõpptulemus

Tellimus on salvestunud POS-süsteemi.

Tellimus on nähtav tellimuste tabelis.

Tellimuses olevad tooted on nähtavad tabelina.

Tellimus on jäänud avatuks, see tähendab tellimusest pole saanud arve.
