Teknisk dokumentation ”GökAppen”
## Teknisk miljö
Testad runtime: Tomcat 7 (java 7), mySql 5.5
Koppling mellan tomcat och mySql: direktkoppling från Gök-applikationen i filen webcontent/web-inf/jdbc.properties. Kan redigeras genom att gå in med zip-manager eller winzip i installationsfilen och redigera detta textdokument. Följnade är satt nu:
jdbc.driverClassName= com.mysql.jdbc.Driver
jdbc.dialect=org.hibernate.dialect.MySQLDialect
jdbc.databaseurl=jdbc:mysql://localhost:3306/gokopen
jdbc.username=root
jdbc.password=qwerty1

## SQL för att initiera databasen:
CREATE DATABASE `gokopen` /*!40100 DEFAULT CHARACTER SET utf8 */
Tabellerna skapar applikationen själv första gången den startar på servern så det behöver inte göras manuellt.

## Min egen uppsättning
Jag använde min egen routers sätt att öppna upp till min server. Därmed kunde jag också maska bort portnumret. Det kan förstås göras på flera sätt. Till exempel via en http-server. Det beror på den egna uppsättning.

## Installera war-filen i tomcat
Det gör du enklast genom att surfa in till tomcats webbaserade admingränssnitt. Finns på http://localhost:8080/manager (beror på vilken url du har till servern, portar etc.)
Där kan du ladda upp war-filen (efter du eventuellt ändrat kopplingarna till databasen, se ovan) via file upload på war-file to deploy.
Användarnamn och lösenord för webbåtkomsten
Användarnamn och lösenord finns kopplade i en annan fil i war-filen. Du ändrar på samma sätt som för kopplingen till databasen fast i detta fall är det filen: webcontent/web-inf/spring-security.xml. Nedan visas de påhittade värden. De två översta kontona har samma admin-behörighet och kommer åt administrationsgränssnittet i ”gökappen”. Övriga är tänkta att användas av kontrollanterna. Det går att utöka med fler konton genom att lägga till i ovan nämnda fil. Eventuellt behöver applikationen startas om på tomcat-servern för att läsa in användarna.
<user name="admin" password="pass" authorities="ROLE_ADMIN,ROLE_USER" />
<user name="start" password="pass" authorities="ROLE_ADMIN,ROLE_USER" />
<user name="k1" password="pass" authorities="ROLE_USER" />
<user name="k2" password="pass" authorities="ROLE_USER" />
<user name="k3" password="pass" authorities="ROLE_USER" />
<user name="k4" password="pass" authorities="ROLE_USER" />
<user name="k5" password="pass" authorities="ROLE_USER" />
<user name="k6" password="pass" authorities="ROLE_USER" />
<user name="k7" password="pass" authorities="ROLE_USER" />
<user name="k8" password="pass" authorities="ROLE_USER" />
<user name="k9" password="pass" authorities="ROLE_USER" />
<user name="k10" password="pass" authorities="ROLE_USER" />
<user name="k11" password="pass" authorities="ROLE_USER" />

