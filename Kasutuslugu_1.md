## Uue tellimuse sisestamine süsteemi

_**1. Eeltingimused:**_

* Klient tuleb restorani.
* Süsteem on ühendatud internetiga.
* Ettekandja konto on aktiivne.
* Ettekandja saab kliendilt tellimuse.
* Ettekandjal peab olema juurdepääs POS-süsteemi ühendatud seadmega.

**_2. Põhitegutseja roll:_**

* Ettekandja
* Vahetuse vanem


**_3. Kõrvaltegutseja roll:_**

* Klient

**_4. Põhivoog:_**

* Ettekandja või vahetuse (edaspidi Kasutaja) vajutab nuppu “Loo uus tellimus”.
* Süsteem määrab tellimusele unikaalse ID.
* Süsteem määrab tellimusele aktiivse kasutaja konto ID.
* Süsteem määrab tellimusele staatuse “Avatud”.
* Kasutaja lisab toote (=> Sisaldab kasutuslugu: Toote lisamine tellimusele)
* Kasutaja vajutab nupule “Saada edasi”.
* Söögitoote info saadab süsteem köögiseadmesse pärast nupuvajutust.
* Joogitoote info saadab süsteem  baariseadmesse pärast nupuvajutust.
* Kasutaja paneb oma konto lukku.
* Kui kasutaja ei pane oma kontot lukku, siis ühe minuti pärast läheb süsteemis tema konto automaatselt lukku.

_**5. Võimalikud alternatiivsed vood:**_

* Kasutaja sisestab vale toote. Kui ta pole veel vajutanud nuppu “Saada”, siis saab vea ära parandada ning õige toote sisestada.
* Kliendikaardi esitamise puhul arvestatakse tellimuse maksumus koos soodustusega.