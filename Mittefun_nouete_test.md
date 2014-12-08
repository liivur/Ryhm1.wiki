## Ülesanne 3. Mittefunktsionaalsete nõuete testimine

Kirjeldame, kuidas plaanime mõõta mittefunktsionaalseid nõudeid kasutatavuse ning jõudluse osas. Valime välja 2 mittefunktsionaalset nõuet, mis on seotud kasutatavusega ning 2 mittefunktsionaalset nõuet, mis on seotud jõudlusega - kokku 4 mittefunktsionaalset nõuet. Pakume välja konkreetseid samme, metoodikat ning tehnikaid, et testida igat valitud mittefunktsionaalsed nõuet. Selgitame kas ja kuidas tagame, et kirjeldatud nõuded on reaalsuses mõõdetavad.

###Kasutatavuse nõuded:

####1. Süsteem teavitab kasutajat juhul, kui tellimusse üritatakse lisada toodet, mis on kas otsa saamas või otsas.

Selle testimiseks üritame tellimusse lisada toodet, mis on otsas. Vaatame, kas süsteem esitab teavituse. Lisaks üritame tellimusse lisada toodet, mida on järel vaid üks. Vaatame, kas süsteem esitab teavituse.


####2. Kööki ei saadeta tooteid, mis on juba sama tellimuse puhul kööki saadetud.

Loome uue tellimuse. Lisame ühe toidu tellimusele. Kinnitame, et selle kohta on info kööki saadetud. Lisame samale tellimusele teise toidu. Kinnitame, et kööki jõudis info teise toidu kohta, kuid esimese toidu infot pole teist korda saadetud. Kordame tegevust 20 korda erinevate toitude ning kogustega, üritades leida võimalikke äärejuhte.

###Jõudluse nõuded:

####1. Kassasüsteem peab käivituma 40 sekundi jooksul.
 
Lisame kassasüsteemi 1 000 testkasutajat, 10 000 testtoodet ja 5 000 testarvet ning käivitame seejärel kassasüsteemi 50 korda ning võtame iga käivituse puhul aega. Kui keskmine käivitusaeg jääb alla 30 sekundi ning suurim aeg ei lähe üle 40 sekundi, siis on korras.

####2. Müügil olevate toodete otsing peab toimuma kuni 5 sekundi jooksul.

Lisame süsteemi 10 000 testtoodet ning tekitame automaattesti, mis otsib autocomplete’i abil suvaliste tähtedega algavaid tootenimesid ning mõõdab, kui kaua aega mingi päringuga läheb.
