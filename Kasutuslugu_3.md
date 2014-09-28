## Arve tasumine

_**1. Eeltingimused:**_

* Tellimus peab olema suletud (ehk süsteem on teinud tellimusest arve).

**_2. Põhitegutseja roll:_**

* Ettekandja
* Vahetuse vanem


**_3. Kõrvaltegutseja roll:_**

* Klient

**_4. Põhivoog:_**

* Kasutaja küsib kliendilt maksevahendi meetodit.
* Vastavalt kliendi vastusele on võimalik kaks varianti:
 * Kaardiga maksmise puhul kasutaja vajutab nuppu “Maksa kaardiga”.
   * Krediitkaardi puhul tõmmatakse kaart kaardilugemissüsteemist läbi. Väljastatakse tšekk. Klient annab allkirja väljastatud tšekile.
    * Deebetkaardi puhul klient sisestab kaardi makseaparaati. Klient sisestab PIN-koodi. Toimub ülekanne. 
 * Sularahaga maksmise puhul vajutatakse nuppu “Sularahamakse”.
* Süsteemi lisatakse vastavat tüüpi makse, mis on seotud arvega.
* Arve olekuks märgitakse süsteemis “Tasutud”.
* Kasutaja prindib süsteemi abil kliendile tšeki.


_**5. Võimalikud alternatiivsed vood:**_

* Maksmisel selgus, et kliendil ei ole piisavalt raha. Süsteemi sisestatakse arve olekuks “Tasumata”.
* Klient soovis maksta kaardiga, kuid selgus, et PIN kood oli vale. Sellel juhul palutakse kliendil sisestada PIN koodi uuesti.
* Kliendikaardi abil saadud soodustusega hinna  tasumine. Püsiklient maksab ettenähtud soodustuse võrra odavamat hinda.
* Kehtiva kinkekaardi esitamise korral lahutatakse makstavast summast maha kliendikaardi väärtus. Kui kinkekaardi summa ületab arve väärtust, siis raha tagasi ei maksta.
