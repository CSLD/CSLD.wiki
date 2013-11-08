#Requirements
Nainstalovaný Git 
Účet na GitHub 
V rámci GitHubu je potřeba mít zadaný SSH key. V případě, že klíč nemáte je potřeba jej vygenerovat. Alternativně je možné přistupovat skrz aplikaci GitHub pro Windows.
Nainstalovaný IntelliJ (Doporučené vývojové prostředí, není nutné. )

Alternativa v rámci GitHubu bez použití aplikace
git clone git@github.com:CSLD/CSLD.git
git checkout -b master
git remote update

V Adresáři doc je k nalezení aktuální UML diagram aplikace. Nebo alespoň relativně aktuální. Čas od času jej vygeneruji a nahradím novou verzí. 

#Vývoj

Vyvíjejte do vlastní větve, kterou lokálně otestujte. Následně ji pushněte do větve develop. Z větve develop úpravu ještě jednou otestuje někdo z adminů a poté provede merge do branch master. 
Následně odladěnou verzi připraví k nasazení a úpravu nasadí na server. Admin je někdo kdo má přístup k nasazení na server. 

#Guidelines

Aplikace je stavěna jako standardní MVC aplikace. Celá aplikace je v balíčku cz.larpovadatabaze a subbalíčcích. 

Dále je členěna na následující subbalíčky. Zpočátku pro vás bude relevantní především práse s balíčkem components. Do balíčku api naopak nesahejte, pokud si nejste naprosto jisti tím co děláte.

* api - Základní stavební prvky aplikace, Genrické DAO, Obecný model pro práci s Entitami a některá nutná rozhraní
* behavior - Chování použitá v rámci aplikace. Používají se typicky v případě, že potřebujeme, aby se form choval ajaxově. Konkrétní případ je implementace zobrazení chyby, pokud ji uživatel ve formuláři udělal ihned poté co opustí dané políčko
* components - Veškeré přímo zobrazitelné soubory. Zde také naleznete HTML pro všechny části aplikace.
** page - Stránka, skládá se z panelů a jde se přímo na ní dostat. Další subbalíčky jsou členěny podle logických skupin, ke kterým se vztahují.
** panel - Panely, znovupoužitelné části, ze kterých se skládá stránka.  Další subbalíčky jsou členěny podle logických skupin, ke kterým se vztahují.
* converters - Používají se primárně u opakovatelných napovídacích políček jako autoři pro převod textu zadaného uživatelem na Objekt a naopak.
* dao - Obsahuje třídy pracující s Databází jako takovou, přímo z ní tahají objekty a zase je do ní ukládají. Jsou členěné podle jednotlivých entit, se kterými pracují.
* entities - JPA entity používané pro vytahování dat z databáze a serializování dat do databáze.
* exceptions - Specifické výjimky pro tuto aplikaci. 
* models - Specifické atypické typy modelů použité v aplikaci. 
* providers - Objekty, které umožňují tvorbu stránkování. V zásadě sahají do databáze, ale s tím, že znají jak mají být setříděné, kolik info mají tahat a jaký má být počáteční prvek.
* security - Třídy související s přihlášením a autorizací uživatele, dále také s tím jaká má uživatel práva.
* services - Oddělení Datové vrstvy od View vrstvy. Všechny komponenty sahají do databáze skrz Services, které následně od jednoho nebo více Dao získávají potřebná data.
* utils - Různé pomocné třídy. Každá by měla být pochopitelná. Pokud se třída nehodí nikam jinam, pak je tohle její místo.
* validator - Pokud budete potřebovat ve formuláři po opuštění políčka testovat nějakou neobvyklou vlastnost pak validator pro to patří sem.

Veškeré texty v aplikaci patří do resources/components/page/CsldBasePage.utf8.properties Nepoužívejte nikde v aplikaci přímo řetězec, který se má tahat uživateli, aby bylo do budoucna možné databázi přeložit i do dalších jazyků. 