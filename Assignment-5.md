## Kodutöö nr.5 [Task 3. SQL queries]

> Create and deliver the SQL queries that will return: 

_**Luua ja esitada SQL-päringud, mis tagastavad:**_

--------------------------------------------------------------------------------------------------------------
> 1. Query that returns the most popular product name, total quantity, unit price and unit price multiplied by the total quantity sold (most popular one is the one that gave highest income - last column max number) 

_**1. Päring, mis tagastab kõige populaarsema (ehk kõige rohkem müüdud) kauba nime, koguse, ühiku hinna ning ühiku hinna, mis on korrutatud kogu kogusega, mis müüdud (kõige populaarsem on see, mis andis suurimat sissetulekut - viimane veerg max number**_

select name, SUM(quantity) as quantity, itemprice, SUM(quantity)*itemprice as total from solditem group by stockitem_id, name, itemprice ORDER BY total DESC LIMIT 1

Hazelnuts	2	26.0	52.0

--------------------------------------------------------------------------------------------------------------

> 2. Query that returns the date with the highest income (should return only one row). 

**_2. Päring, mis tagastab kuupäeva, mis on kõige suurima käibega (Peab tagastama ainult ühe rea)_**


select date from historyitem GROUP BY date ORDER BY SUM(totalprice) DESC LIMIT 1

1.11.2014

