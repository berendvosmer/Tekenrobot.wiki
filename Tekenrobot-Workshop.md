# Bouw en programmeer je eigen robot

## Wat kan hij eigenlijk?
Als je robot af is, kun je hem programmeren met Snap. Snap is een programmeertaal waarmee je kunt programmeren door blokken onder elkaar te zetten. Door hem instructies te geven(vooruit 100 mm, links 90 graden, enz.) kun je hem figuren laten tekenen bijvoorbeeld op een stuk papier.

## De Robot
De robot is gemaakt van milieuvriendelijk plastic. De meeste plastic onderdelen zijn geprint op een een 3D-printer. Hoe cool is dat? Naast de geprinte onderdelen heb je de microcontroller, het brein van je robot, de motoren om de wielen te laten draaien, een servomotor om de pen op en neer te bewegen, en een batterijhouder. Met een bluetooth draadloze module  kan de robot met je computer praten.

## Wat gaan we doen?
### Hebben we alles?
Voordat we beginnen met bouwen checken we of alles compleet is.
[De onderdelenlijst](https://github.com/berendvosmer/Tekenrobot/raw/master/Hardware/Bill%20of%20Materials.xlsx)
In de map Hardware/Fotos kun je van de meeste onderdelen een foto vinden.

## Het bouwen
### Dag 1 De Mechanica
* romp nabewerken
* monteren van de motoren
* de zwenkbal
* de servomotor
* de geleiding voor de penhouder
* de penhouder en het tandwiel
* de batterijhouder
* we maken het af met de ogen en de helm
* bedenk een naam voor je robot

### Dag 2 De Elektronica
* De bluetooth module
* de microcontroller, het brein
* alle kabels aansluiten
* alles nog eens controleren
* Aanzetten en testen

### Dag 3 Bedenk een programma
* Maak een tekening
* Zet de tekening om in een programma in Snap
* Test het programma op het scherm

### Dag 4 Laat je robot tekenen
* Kalibreer je robot
* Experimenteer met de parameters van het testprogramma
* zet je eigen programma om in Arduino code
* Laat je robot tekenen
* Wat is je volgende project?

## Het programmeren
###Droogzwemmen
Eerst gaan we met standaard Snap! spelen om een idee te krijgen wat we allemaal met de robot kunnen laten tekenen. Standaard Snap! kun je gewoon online gebruiken. Je hoeft daarvoor niets te installeren op je computer. 

Ga naar [https://snap.berkeley.edu/](https://snap.berkeley.edu/) en klik op “Run Snap! Now”. Je komt nu in Snap!.

Snap is afgeleid van de programmeertaal Scratch, dus als je wel eens hebt geprogrammeerd met Scratch dan komt Snap je ook bekend voor.

Als je wilt kun je de taal aanpassen door op het "tandwiel"-icoontje te klikken en dan “Language …” te kiezen. Klik dan op Nederlands en je kunt in het Nederlands aan de slag.



### Verbinding maken met je robot
Zet je robot aan. We gaan nu naar de instellingen voor Bluetooth. 

**Apple Mac:**
Open _Instellingen → Bluetooth-voorkeuren_:
![Bluetooth prefs](https://github.com/berendvosmer/Tekenrobot/raw/master/Documentation/Images/Snap4Arduino/Bluetooth%20prefs.png)

Zoek je robot op en klik op verbinden. Het standaard wachtwoord is 1234. Voer het wachtwoord in en controleer dat het apparaat verbonden is.

### Het installeren van de Snap4Arduino software
Wij gebruiken voor onze robot een variant van Snap, namelijk Snap4Arduino, waarmee we de robot kunnen aansturen. Snap4Arduino kun je downloaden op [https://snap4arduino.rocks](https://snap4arduino.rocks).

Volg de instructies op de website om de software te downloaden en installeren. Start Snap4Arduino op.

De blokken die we gebruiken om met de robot te tekenen moeten we via een apart bestand importeren.

Download [Tekenrobot blokken](https://github.com/berendvosmer/Tekenrobot/raw/master/Snap4Arduino/Tekenrobot%20blokken.xml).

Als het goed is, staat nu een bestand “Tekenrobot blokken.xml” in je Downloads folder.

Dit bestand importeer je in Snap4Arduino via het "blanco pagina"-icoon en "Import ...".

Selecteer links bovenin het venster van Snap4Arduino de turquoise knop "Arduino". Je ziet nu de blokken voor Tekenrobot.
![Snap4Arduino met Tekenrobot blokken](https://github.com/berendvosmer/Tekenrobot/raw/master/Documentation/Images/Snap4Arduino/Snap4Arduino.png)

Klik nu op verbinding maken en selecteer de poort die begint met "/dev/cu.":
![Selecteer Arduino poort](https://github.com/berendvosmer/Tekenrobot/raw/master/Documentation/Images/Snap4Arduino/select%20port.png)
