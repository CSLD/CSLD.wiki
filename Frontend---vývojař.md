Frontend je postaven kolem frameworku Wicket. Základní snahou Wicketu je oddělit od sebe prezentaci, která by měla být psaná v čistém HTML a CSS a samotnou funkčnost, která je naopak psaná v čisté Javě a to včetně Ajaxu, který se také píše v Javě.

Jedná se o framework, který vzhled rozkládá na stránky a panely. Každá stránka, respektive panel má samostatnou javovskou třídu. Základní zdroje, které s danou stránkou (panelem) souvisí, jsou k nalezení na stejném místě jako javovská třída. Tj. Mám-li panel YouTubePanel, který je v balíčku cz.larpovadatabaze.components.panel pak odpovídající javovskou třídu YouTubePanel.java a markup YouTubePanel.html najdete v adresáři src/main/java/cz/larpovadatabaze/components/panel/ 

Propojení markupu s funkčností probíhá skrz wicket:id v html markupu. V Javě pak veškeré elementy s wicket:id mají odpovídající Javovskou třídu. V případě span a div se typicky jedná buď o panely nebo o Labely a je vcelku jedno jestli jde o span nebo div. V ostatních případech je potřeba si dát pozor, aby změna typu nebyla příliš velká. 

Veškeré prvky s wicket:id jsou ve stromu, kde kořenem stromu je Stránka (Page). Strom je vytvořen  po úrovních s tím, že jednotlivé úrovně zanoření, odpovídá zanoření HTML elementů. Pro představu mám-li následující HTML markup:

`<a wicket:id=“userDetail“>`

    `<img wicket:id=“userDetailImage“ />`

`</a>`

pak v Javě mám odpovídající třídu Link, která představuje samotný odkaz a Image, který představuje samotný obrázek. V rámci Javy nastavuji jak cestu k odkazu, tak cestu k danému obrázku. Je nutné zachovat úroveň zanoření wicket:id, nefungovalo by pokud bych přidal mezi a a img div s wicket:id tzn.

`<a wicket:id=“userDetail“>`

    `<div wicket:id=“userDetailDiv“>`

        `<img wicket:id=“userDetailImage“ />`

   `</div>`

`</a>`

Tento kód by nefungoval, pokud by nebyla provedena změna i na úrovni Javy. Naproti tomu následující kód, by fungoval bez problémů:

`<a wicket:id=“userDetail“>`

    `<div>`

        `<img wicket:id=“userDetailImage“ />`

    `</div>`

`</a>`

 Je-li potřeba přidat nový obrázek, pak stačí pro frontend developera přidat obrázek jako img src=““ bez wicket:id a následně to korektně upraví backend programátor. 

Pokud potřebuje Frontend developer vložit do stránky CSS nebo Javascript, pak buď to provede tak jak je zvyklý a dá vědět backend developerovi, který to následně přenese do Javovského kódu. V případě, že se rozhodne to zanést do Javovského kódu pak se buď jedná o CSS nebo JS, který je specifický pro danou stránku. Pak patří do třídy odpovídající dané stránce:

`@Override`

`public void renderHead(IHeaderResponse response) {`

    `super.renderHead(response);`

    `response.render(JavaScriptHeaderItem.forUrl("/files/js/jquery-ui-1.9.2.custom.js"));`


    `response.render(CssHeaderItem.forUrl("/files/css/nivo-slider.css"));`

`}`

V dané třídě je potřeba buď doplnit kód do předchozí metody nebo doplnit tuto metodu. V této metodě je potřeba v případě JS doplnit response.render(JavaScriptHeaderItem.forUrl("/files/js/jquery-ui-1.9.2.custom.js")); , kde /files/js/jquery-ui-1.9.2.custom.js je potřeba nahradit cestou k danému js.
V případě CSS doplnit  response.render(CssHeaderItem.forUrl("/files/css/nivo-slider.css")); , kde /files/css/nivo-slider.css je potřeba nahradit cestou k danému css.

Pokud budete mít dotazy k věcem výše napsaným obraťte se ideálně na balhar.jakub@gmail.com, kde vám s radostí odpovím a následně odpovědi doplním zde. 