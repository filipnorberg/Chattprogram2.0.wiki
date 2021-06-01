# Chattprogram 2.0 post-mortem

Filip Norberg 1/6 - 2021


## Inledning

Syftet med projektet var att skapa ett chattprogram med en server och en klient samt en namnfunktion. Det var tänkt att man skulle kunna välja ett användarnamn som skulle synas när man chattar. Senare ändrades planen till att använda en databaskoppling för att spara olika användare och göra en login-funktion.


## Bakgrund

### ChatGUI.java 
Denna klass kontrollerar det grafiska gränssnittet och bestämmer vad de olika delarna i gränssnittet har för uppgift. Gränssnittet består av en chatterminal, en meddelanderuta med send-knapp, två textrutor för ip och port, två knappar för HOST server och CONNECT till server samt en ruta för att visa vilket namn man har valt.

### Controller.java
Den här klassen kör programmet. Klassen importerar gränssnittet och dess funktioner. I denna klass skapas den variabel som skriver ut användarens namn i gränssnittet.

### Server.java
Den här klassen kontrollerar servern. Klassen är oanvänd eftersom att jag inte lyckades integrerar en connection i gränssnittet.

### Client.java
Den här klassen kontrollerar klienten. Den är tom eftersom att jag aldrig gjorde klart servern.


## Positiva erfarenheter

Här beskriver du vad som har gått bra i ditt projekt och analyserar varför. Hur ska du upprepa framgångarna.


## Negativa erfarenheter
Här beskriver du det som du anser har gått mindre bra med ditt projekt och analyserar hur du kan undvika detta i framtida projekt.


## Sammanfattning

Här redovisar du dina slutsatser, erfarenheter och lärdomar. Reflektera över din produkt och dess/dina utvecklingsmöjligheter.
Vad kan vidareutvecklas och finns det utrymme att bygga vidare på projektet.