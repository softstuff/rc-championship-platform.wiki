# Användare
* En klubb som har en bana utan internet access
* Ska skötas av någon med liten datorvana

# Kravlista:
* Ska gå att köra offline.
* Det ska gå att uppdatera systemet.
* Det ska vara enkelt att utöka systemet.
* Det ska finnas en vy för träning och en för tävling.
* Det ska gå att komma till banan med en färdig konfigurerad tävling på en usb sticka

## Träning
* Det ska gå att se på en skärm hur det har gått under träningsvarven
* Det ska gå att få varvtider upplästa via högtalare
* Det ska gå att höra om man är inne på sina bästa varv/tider
* De bilar som är och har varit på banan under en viss tid ska läggas upp på en förarlista.
* Bör kunna köras som en tjänst

Förarlistan ska innehålla: 
* Det ska gå att sätta namn och klass till ett transpondernummer
* förarens namn eller transpondernummer
* bilens klass
* senaste varvtid
* summan av ett konfigurerbart antal av det bästa sammanhängande varven
* summan av de bästa sammanhängande varven under ett konfigurerbart antal minuter

Historik av de bästa tider uppdelat per klass för den aktuella banan

## Tävling
En tävling beskrivs av en fil av ett känt format som kan öppnas och stängas i plattformen.

### Deltagarlista
* Konceptet är att man har en deltagarlista som man ska importera till en tävling. 
* Deltagarlistan ska kunna skapas av ett externt system i ett eller flera kända format. 

### Skapa en tävling
En tävling skapas med en guide (wizzard) och resulterar i en fil av ett känt format.

* Välj vilka tävlingsklasser som tävlingen ska innehålla t.ex 1:10 2wd & 1:10 4wd.
* Välj hur lång tid en omgång ska vara.
* Välj hur kvalet ska gå till.
* Välj hur många omgångar som ska köras.
* Välj hur många finaler som ska köras.
* Välj hur heatlistan ska sorteras: manuellt, slump eller från kvarl körning.
* Namnge tävlingen
* Skriv en beskrivande text
* Ange tävlingsdatum och tid
* Välj vart filen som representerar tävlingen ska sparas
* Välj om tävlingen ska öppnas
#### Heatlista

#### Manuellt
* Operatören drar deltagare från deltagarlistan in i rätt heat

#### Slump
* Systemet slumpar ut deltagare för att fylla heaten jämt

#### Kval
* Alla förare kör några varv och placerat därefter i heaten beroende av resultat
* hur många kval som skall köras
* hur många av dessa som räknas
* om det är round by round (dvs poäng på platsen i en kvalomgång) eller man använder tiden
* hur man separerar två förare med samma poäng om detta sker på näst bästa poäng, eller poäng av icke räknade rundor eller sluttid på bästa kval
* bumpningar, hur många som direktkvalar till en final, hur många som går vidare från underfinalerna om det skall tas 3 i toppen och 1 snabbaste tid som skall bumpa till nästa final

#### Ranking
?

### Skapa tävlingsinbjudan
* Hantera rapport mallar
* Fyll i information om tävlingen
* Spara tävlingsinbjudan (internt format)
* Generera public tävlingsinbjudan
* (Ladda upp till SBF)

### Förbered tävlingen
* Öppna en tävlingsfil
* Ladda upp förarlistan
* Hantera heatlistan, sortera och skapa rapport
* Testa alla transpondrar
* Checka av betalning och licens
* Hantera audio feedback, mic och text to speech (TTS)
* Hantera decoder

### Starta tävlingen
* ?(Lås heatlistan och deltagarlistan)

### Under tävlingen
* Automatiska utrop, typ 3 minuter till start

### Inför heat
* Automatisk nedräkning, 3,2,1 tuut

### Under heat
* Sortera förarlistan
* Automatisk nedräkning, 2 minuter kvar att köra

* master och slave kommunicerar med varandra och visar en varning om slaven registrerade ett varv medans mastern missade

### Efter heat
* Automatisk verifiering, bil x är i mål
* Generera heat rapport (automatiskt och manuellt)

### Avsluta tävlingen
* Generera resultat rapport
* Generera rapport till SBF

### Efter tävlingen
* Skicka tack meddelande och resultat till alla deltagare
