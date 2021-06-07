# Chattprogram 2.0 post-mortem

Filip Norberg 1/6 - 2021


## Inledning

Syftet med projektet var att skapa ett chattprogram med en server och en klient samt en namnfunktion. Det var tänkt att man skulle kunna välja ett användarnamn som skulle synas när man chattar. Senare ändrades planen till att använda en databaskoppling för att spara olika användare och göra en login-funktion.


## Bakgrund

### ChatGUI.java 
Denna klass kontrollerar det grafiska gränssnittet och bestämmer vad de olika delarna i gränssnittet har för uppgift. Gränssnittet består av en chatterminal, en meddelanderuta med send-knapp, två textrutor för ip och port, två knappar för HOST server och CONNECT till server samt en ruta för att visa vilket namn man har valt.

### Controller.java
Den här klassen kör programmet. Klassen importerar gränssnittet och dess funktioner. I denna klass skapas också den variabel som skriver ut användarens namn i gränssnittet.

### Server.java
Den här klassen kontrollerar servern. Klassen är oanvänd eftersom att jag inte lyckades integrerar en connection i gränssnittet.

### Client.java
Den här klassen kontrollerar klienten. Den är tom eftersom att jag aldrig gjorde klart servern.


## Positiva erfarenheter

Jag har genom detta projekt lärt mig mer om hur javaswing-GUI fungerar. Jag har även lärt mig mer om actionlisteners och vad de har för syntax. Jag är mest nöjd med hur jag lyckades fixa en textterminal där den text man skriver dyker upp. Om jag behåller de kunskaper jag lärt mig med detta projekt kan jag fokusera på andra delar i nästa projekt.


## Negativa erfarenheter
Jag lyckades inte uppfylla projektets syfte. Jag trodde att det skulle vara lätt att göra om connection-programmet med en GUI men det var svårare än vad jag väntat. Jag lyckades inte skapa någon server/klient-koppling eller få in det i min GUI. Den databaskoppling för användare/lösenord som jag senare planerade att inkludera hann jag inte skapa. Dessa problem uppstådde på grund av min brist av egenskaper när det kommer till Java-programmering och att det projekt jag tog mig an var lite för svårt för mig. Nästa gång borde jag fundera mer på vad jag är bra på och vad som skulle vara lämpligt att försöka sig på.


## Sammanfattning

Jag har skapat en GUI där man kan skriva text och få det att dyka upp i en textruta med sitt namn framför. Jag hade velat få med en databaskoppling och framförallt lyckas med att inkludera en connection.