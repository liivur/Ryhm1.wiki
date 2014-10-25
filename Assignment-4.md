## Kodutöö nr.4 [Task 3. Eclipse debugger]

> Name at least one method, where a breakpoint will stop the application execution right after pressing the "New purchase" button. 

_**1. Nimetada vähemalt üks meetod, millesse "breakpoint"-i lisamine lõpetab programmi töö pärast "New purchase" nupu vajutamist.**_

Kui panime _breakpoint_ ' i meetodile _newPurchaseButtonClicked()_ (Joonis 1), siis oli antud nõue täidetud. Programmi uurimisel _debugger_ ' iga selgus ka, et näiteks pannes eelpoolmainitud meetodis asuvale _startNewSale()_ ' ile (Joonis 2) _breakpoint_ ' i, on taas nõutud tulemus olemas. Mõlemad mainitud asukohad on leitavad paketis `ee.ut.math.tvt.salessystem.ui.tabs`.

Joonis 1
![](http://kodu.ut.ee/~erik2910/multimeedia/1.1.PNG)

Joonis 2
![](http://kodu.ut.ee/~erik2910/multimeedia/1.2.PNG)

--------------------------------------------------------------------------------------------------------------
> Name a method, where a breakpoint will stop the application execution right after pressing the "Confirm" button (during confirming the order). 

**_2. Nimetage üks meetod, kuhu "breakpoint"-i panemine peatab programmi töö kohe pärast "Confirm" nupu vajutamist (ostu kinnitamisel)._**

Vastuseks sobib paketis `ee.ut.math.tvt.salessystem.ui.tabs` olev meetod _submitPurchaseButtonClicked()_ (Joonis 3).

Joonis 3
![](http://kodu.ut.ee/~erik2910/multimeedia/2.1.PNG)

--------------------------------------------------------------------------------------------------------------

> List the subclasses of the java.awt.Container class, which regularly call doLayout() method (if you randomly use the application, Hint: put the breakpoint to the method Container#doLayout())

_**3. Loetleda klassi "java.awt.Container" alamklasse, millel regulaarselt kutsutakse "doLayout()" meetodit, kui rakendust suvaliselt kasutate, vihje : pange "breakpoint" meetodile "Container#doLayout()))"**_

TXTXTXTXTXTXTXTX

> How many times the constructor new String() (without argument) in the class java.lang.String is used after pressing the New purchase button. 

_**4. Mitu korda kasutatakse konstruktorit "new String()" (argumentideta) klassis java.lang.String pärast "New purchase" nupu vajutamist?**_

TXTXTXTXTXTXTXTX

> How many times the constructor new JPanel() (without argument) in the class javax.swing.JPanel is used after pressing the New purchase button.

_**5. Mitu korda kasutatakse konstruktorit "new JPanel()" (argumentideta) klassis "javax.swing.JPanel" pärast "New purchase" nupu vajutamist ?**_

TXTXTXTXTXTXTXTX