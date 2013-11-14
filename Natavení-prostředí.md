# Vývojové prostředí

## Spouštění serveru z Maven
WEB server je možné spouště přímo aplikací maven. Tímto způsobem je ji možné spustit jak v kontejneru Jetty, tak v kontejneru Tomcat. Proto pro spuštění můžete použít jeden z následujících příkazů: `mvn jetty:run`, nebo `mvn tomcat7:run`.

Oba servery umožní připojení jak přez HTTP tak přes HTTPS, přičemž URL aplikace je: [http://localhost:8080/](http://localhost:8080/) resp. [https://localhost:8443/](https://localhost:8443/)

Certifikát použítý pro HTTPS je uložen v keystoru: src/test/config/keystore. Hesla do keystoru jsou `csldcsld`.

Oba servery také zpřístupňují externí zdroje pomoc JNDI. V současnosti jde o připojení k databázi a mail. Konfiguraci je možné nalézt v `src/test/config/jetty.xml` resp. `src/test/config/tomcat.xml`

## Databáze
Nastavení předpokládá, že uživatel bude mít na localhostu spuštění databázový server PostgreSQL verze 9 a vyšší. Na tomto serveru bude pak vytvořena databáze `csld` do kterého bude mít přístupová práva uživatel `csld` s heslem `csld`.

Tuto databázi je možné vytvořit skriptem `sql/prepareDb.sh` resp. `sql/prepareDb.bat`. Tento skript zahodí starou databázi CSLD (existuje-li) a vytvoří ji znovu s testovacími daty které jsou v souboru `sql/testValues.sql`. Skripty obsahují komentář v záhlaví a předpokládají, že budou spouštěny přímo z adresáře sql.

JDBC URL databáze je pak:jdbc:postgresql://localhost/csld

V případě, že Vám toto nastavení z nějakého důvodu nevyhovuje je možné předat parametry pro připojení k databázi přímo z příkazového řádku `mvn jetty:run -Ddb.url=URL -Ddb.username=Username -Ddb.password=Password`. V současnosti není možné z příkazové řádky předat parametry pro tomcat, což by dle specifikace mělo také být možné.

## Mailserver
V rámci testovacícho prostředí dochází pouze k ukládání e-mailu do souborů. Soubory jsou ve formátu EML (běžný poštovní klient si s ním poradí) a jsou ukládány do adresáře csld, který je v tmp adresáři Vašeho systému. Kromě toho je obsah i vypsána na standardní výstup.

Pro automatické testy je pak bude použit GreenMail.