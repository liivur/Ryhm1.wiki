# Kolmas rühmaülesanne
Jagasime meile antud programmeerimisülesande alamülesanneteks. Kasutasime _github_'is paremal pool külgribal olevat linki _Issues_, millesse alamülesanded sisestasime. Pärast töö tegemist saime märkida tehtud töö olekuks "Closed". Sellisel viisil omasime ülevaatlikku pilti.

**Sisu**

0. Tehtud töö tuleb alla laadida github.com lehelt zip või tar-failina. Selleks klõpsata pealehel ikooni "1 Releases", mis viitab meie kodutöö _tag_'ile. Ekstraktitud kaust on seejärel vaja importida "General" -> "Existing projects into workspace" kaudu Eclipse'i.

1. Programm vastab nõuetele, mis on sõnastatud ülesande püsituses.

2. Programm kasutab log4j uuemat versiooni 2.0.2, mis töötab erinevalt log4j 1.x.x-ist.

3. log4j vajalikud jar-failid on olemas projekti kaustas nimega "lib".

4. Kaustas lib olevatele log4j jar-failidele on programmi edukaks käivitamiseks vaja viidata Eclipse'i keskonnas tehes projektikaustal "POS" paremklõpsu, valides _Properties_ -> _Java Build Path_ -> _Add External Jars_ -> Valida projektikaustas oleva "lib" kausta jar-failid ning need lisada.

5. _Ant Build_ operatsiooni sooritamine toimib Eclipse'is ja käsureal.

6. **NB! Käsu "ant dist" saab anda ainult käsureal.** Selle tulemusena tekib kausta "build" kaust "jar", milles on käivitatav jar-fail, mida käivitades avaneb meie kodutöö programm.

7. Kodutöö programm avaneb loomulikult ka Eclipse'is Intro klassi käivitades. 

8. Failis "app.log" sisaldub nõutud formaadis logiinfo. Logiinfo on lihtsamal kujul kujutatud ka Eclipse'i konsoolis. Fail "app.log" tekib meie POS-kausta. Eclipse'is võib teha pärast programmi käivitamist "Refresh'i", et faili tekkimine oleks ka seal näha (võib ka lihtsalt projektikausta op.süsteemi exploreris vaadata).

9. Sellepärast, et soovisime logiinfo eraldi faili panna, pidime tegema lisatööd, mis võttis arvatust aega rohkem.

10. Antud ülesanne sai sooritatud vastavalt plaanile, mida rühmaliikmed edukalt täitsid.

11. Programm on kirjutatud inglise keeles, et vältida tähemärkide konflikte. Kommentaarid on aga kirjutatud eesti keeles.