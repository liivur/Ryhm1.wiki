## Püsikliendikaardi väljastamine:

_**1. Eeltingimused:**_

* Ettekandja või vahetuse vanem (edaspidi nimetatud kui kasutaja) on aktiivne.
* Klient avaldab soovi saada püsikliendiks.
* Restoranis on olemas omistamata kliendikaart.
* Interneti olemasolu.


**_2. Põhitegutseja roll:_**

* Ettekandja
* Vahetuse vanem


**_3. Kõrvaltegutseja roll:_**

* Klient

**_4. Põhivoog:_**

* Kasutaja vajutab nuppu “Loo uus püsiklient”.
* Kasutaja sisestab kliendi andmed.
* Kasutaja vajutab nupule “Kinnita”.
* Süsteem loob andmebaasis uue püsikliendi kirje, millel on unikaalne ID ning mis sisaldab antud kliendi infot.
* Süsteem annab kasutajale teada, et püsikliendi konto on loodud ning süsteem on kaardi loomiseks valmis.
* Kasutaja salvestab kasutaja ID omistamata kaardile.
* Süsteem annab kasutajale teada, et info salvestamine õnnestus.


_**5. Võimalikud alternatiivsed vood:**_

* Klient on juba varem püsikliendiks registreerunud. Tema konto on aegnud, kuid tal on kaart alles. Sellisel juhul kasutatakse varem sisestatud andmeid (kui klient neid muuta ei soovi). Süsteem tuvastab tänu isikukoodile, et tegu on varasema püsikliendiga. Süsteem uuendab vana kirje aegumiskuupäeva uue kirje loomise asemel.
* Klient on juba varem püsikliendiks registreerunud, aga tema konto on aegnud. Tema kaart on samuti kadunud. Sellisel juhul kasutatakse varem sisestatud andmeid (kui klient neid muuta ei soovi). Süsteem uuendab vana kirje aegumiskuupäeva uue kirje loomise asemel. Kliendile väljastatakse uus kaart analoogselt põhivoole. Süsteem tuvastab tänu isikukoodile, et tegu on varasema püsikliendiga. Antud püsikliendi konto seotakse uue kaardiga. Kliendi eelmine kaart kaotab töövõime.
* Klient on hetkel aktiivne püsiklient, kuid tema kaart on kadunud. Sellisel juhul kasutatakse varem sisestatud andmeid (kui klient neid muuta ei soovi). Kasutaja väljastab uue kaardi analoogselt põhivoole. Süsteem tuvastab tänu isikukoodile, et tegu on varasema püsikliendiga.
* Juhul, kui kliendikaardi väljastamisel kaardile salvestamine ebaõnnestus, annab süsteem vastava veateate.
