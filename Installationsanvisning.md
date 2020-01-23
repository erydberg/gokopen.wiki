Teknisk dokumentation ”GökAppen”

## Installation - bäst med docker
Nu finns "gokopen-appen" packad för docker så du slipper en massa krångel med installationer. Detta är absolut det enklaste sättet att installera "gokappen". Kolla [gokopen-docker](https://github.com/erydberg/gokopen-docker) för mer info.

## Teknisk miljö - lite äldre dokumentation
Nedan är lite äldre dokumentation ifall du vill installera mer traditionellt. Du behöver dock justera lite parametrar i projektet eftersom det nu förutsätts att det är docker som körs.
Testad runtime: Tomcat 7 och 9 (java 7 och java 8), mySql 5.5 och 5.7
Koppling mellan tomcat och mySql: direktkoppling från Gök-applikationen i filen webcontent/web-inf/jdbc.properties. Kan redigeras genom att gå in med zip-manager eller winzip i installationsfilen och redigera detta textdokument. Följnade är satt nu:
jdbc.driverClassName= com.mysql.jdbc.Driver
jdbc.dialect=org.hibernate.dialect.MySQLDialect
jdbc.databaseurl=jdbc:mysql://localhost:3306/gokopen
jdbc.username=gokopen
jdbc.password=gokopen

Applikationen har, vad jag vet, också körts på en raspberry pi samt i amazons molntjänst. Hör gärna av dig om du kört i en annan miljö.

## SQL för att initiera databasen:
CREATE DATABASE gokopen CHARACTER SET utf8 COLLATE utf8_swedish_ci;

Lägg till användare som har behörighet till databasen med:
GRANT ALL PRIVILEGES ON gokopen.* To ‘gokopen’@’localhost’ IDENTIFIED BY ‘gokopen’;
FLUSH PRIVILEGES;

Tabellerna skapar applikationen själv första gången den startar på servern så det behöver inte göras manuellt.

## Min egen uppsättning
Jag använde min egen routers sätt att öppna upp till min server. Därmed kunde jag också maska bort portnumret. Det kan förstås göras på flera sätt. Till exempel via en http-server. Det beror på den egna uppsättning.

## Sökvägar
Inför installationen är det bra om du funderar på adress till applikationen. Om du ändrar namn på war-filen, från gokopen.war till minscouttavling.war så kommer applikationen svara på http://serversökväg/minscouttavling 

## Installation av war-filen 
Det gör du enklast genom att surfa in till tomcats webbaserade admingränssnitt. Finns på http://localhost:8080/manager (beror på vilken url du har till servern, portar etc.)
Där kan du ladda upp war-filen (efter du eventuellt ändrat kopplingarna till databasen, se ovan) via file upload på war-file to deploy.

## Användarnamn och lösenord för webbåtkomsten
Du hanterar behörigheten inne i applikationen. Vid installationen finns inget konto utan du behöver lägga till ditt första administrativa konto direkt i databasen. Kör följande sql-kommando när du har loggat in mot databasen gokopen:

insert into users (enabled,password,role,username) VALUES (1,"losenord","ROLE_ADMIN","Adminnamn");

(och byt ut användarnamn och lösenord till det du vill ha)

 Logga in med det kontot så kan du sedan lägga till fler användare under menyn administration - användare.

## Konfigurera
Se konfigurationssidan.