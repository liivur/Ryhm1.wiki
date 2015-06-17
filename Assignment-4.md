## Kodutöö nr.4 [Task 3. Eclipse debugger]

> Name at least one method, where a breakpoint will stop the application execution right after pressing the "New purchase" button. 

_**1. Nimetada vähemalt üks meetod, millesse "breakpoint"-i lisamine lõpetab programmi töö pärast "New purchase" nupu vajutamist.**_

Kui panime _breakpoint_ ' i meetodile _newPurchaseButtonClicked()_ (Joonis 1), siis oli antud nõue täidetud. Programmi uurimisel _debugger_ ' iga selgus ka, et näiteks pannes eelpoolmainitud meetodis asuvale _startNewSale()_ ' ile (Joonis 2) _breakpoint_ ' i, on taas nõutud tulemus olemas. Mõlemad mainitud asukohad on leitavad paketis `ee.ut.math.tvt.salessystem.ui.tabs`.

Joonis 1
![](https://raw.githubusercontent.com/liivur/Ryhm1/master/wiki%20pildifaile/1.1.PNG)

Joonis 2
![](https://github.com/liivur/Ryhm1/raw/master/wiki%20pildifaile/1.2.PNG)

--------------------------------------------------------------------------------------------------------------
> Name a method, where a breakpoint will stop the application execution right after pressing the "Confirm" button (during confirming the order). 

**_2. Nimetage üks meetod, kuhu "breakpoint"-i panemine peatab programmi töö kohe pärast "Confirm" nupu vajutamist (ostu kinnitamisel)._**

Vastuseks sobib paketis `ee.ut.math.tvt.salessystem.ui.tabs` olev meetod _submitPurchaseButtonClicked()_ (Joonis 3).

Joonis 3
![](https://github.com/liivur/Ryhm1/raw/master/wiki%20pildifaile/2.1.PNG)

--------------------------------------------------------------------------------------------------------------

> List the subclasses of the java.awt.Container class, which regularly call doLayout() method (if you randomly use the application, Hint: put the breakpoint to the method Container#doLayout())

_**3. Loetleda klassi "java.awt.Container" alamklasse, millel regulaarselt kutsutakse "doLayout()" meetodit, kui rakendust suvaliselt kasutate, vihje : pange "breakpoint" meetodile "Container#doLayout())"**_

Seekord käis _doLayout()_ ' ile _breakpoint_ ' i seadmine Container.class kaudu [Abiviide](http://www.vogella.com/tutorials/EclipseDebugging/article.html#advanced_class) (Joonis 4).

Joonis 4
![](https://github.com/liivur/Ryhm1/raw/master/wiki%20pildifaile/3.1.PNG)



Sammude kaupa läbides näitas _debugger_ erinevaid alamklasse ilmumas (Joonised 5-8 nädetena tegevusest).


Joonis 5
![](https://github.com/liivur/Ryhm1/raw/master/wiki%20pildifaile/3.2.PNG)


Joonis 6
![](https://github.com/liivur/Ryhm1/raw/master/wiki%20pildifaile/3.3.PNG)


Joonis 7
![](https://github.com/liivur/Ryhm1/raw/master/wiki%20pildifaile/3.4.PNG)


Joonis 8
![](https://github.com/liivur/Ryhm1/raw/master/wiki%20pildifaile/3.5.PNG)


Seega eelneva tegevuse põhjal saame anda **umbes** loetelu nõutud klassidest:
IntroUI, JRootPane, JPanel, JLabel, JLayeredPane, SalesSystemUI, JTabbedPane, JButton, CellRendererPane, PurchaseItemPanel, JTextField, WindowsScrollBarUI, JScrollPane, JViewport, JTable, JTableHeader.

--------------------------------------------------------------------------------------------------------------
> How many times the constructor new String() (without argument) in the class java.lang.String is used after pressing the New purchase button. 

_**4. Mitu korda kasutatakse konstruktorit "new String()" (argumentideta) klassis java.lang.String pärast "New purchase" nupu vajutamist?**_

Otsisin _Outline_ ' ist jälle õige klassi (Joonis 9), siis sealt argumentideta String konstruktori, seadsin _breakpoint_ ' i (Joonis 10). Pärast "New purchase" nupu vajutamist antud konstruktorit ei kasutatagi ehk **0 korda** kasutatakse seda.

Joonis 9
![](https://github.com/liivur/Ryhm1/raw/master/wiki%20pildifaile/4.1.PNG)


Joonis 10
![](https://github.com/liivur/Ryhm1/raw/master/wiki%20pildifaile/4.2.PNG)

--------------------------------------------------------------------------------------------------------------
> How many times the constructor new JPanel() (without argument) in the class javax.swing.JPanel is used after pressing the New purchase button.

_**5. Mitu korda kasutatakse konstruktorit "new JPanel()" (argumentideta) klassis "javax.swing.JPanel" pärast "New purchase" nupu vajutamist ?**_

Mitte ühtegi korda ehk **0 korda** kasutatakse antud konstruktorit pärast "New purchase" nupu vajutamist. Selleni jõudsin jälle õige _breakpoint_ ' i seadistamisega (Joonised 11 ja 12).


Joonis 11
![](https://github.com/liivur/Ryhm1/raw/master/wiki%20pildifaile/5.1.PNG)


Joonis 12
![](https://github.com/liivur/Ryhm1/raw/master/wiki%20pildifaile/5.2.PNG)