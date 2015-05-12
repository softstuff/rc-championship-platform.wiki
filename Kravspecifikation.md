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
* Det ska gå att höra om man är inne på sina bästa tider
* De bilar som är och har varit på banan under en viss tid ska läggas upp på en förarlista.
* Bör kunna köras som en tjänst

Förarlistan ska innehålla: 
* förarensnamn eller transpondernummer
* bilens klass
* senaste varvtid
* summan av ett konfigurerbart antal av det bästa sammanhängande varven
* summan av de bästa sammanhängande varven under ett konfigurerbart antal minuter

Historik av de bästa tider uppdelat per klass för den aktuella banan

## Tävling
Konceptet är att man har en deltagarlista som man ska importera till en tävling. Deltagarlistan skapas av ett externt system i ett eller flera kända format. En tävling beskrivs av en fil av ett känt format som kan öppnas och stängas i plattformen.

### Skapa en tävling
* En tävling skapas med en wizzard och resulterar i en fil av ett känt format.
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

### Skapa tävlingsinbjudan
* Hantera rapport mallar
* Fill i information om tävlingen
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
* Automatisk nedräkning

### Under tävlingen

### Under heat
* Sortera förarlistan
* Hantera audio feedback, mic och text to speech (TTS)

### Efter heat
* Generera heat rapport (automatiskt och manuellt)

### Avsluta tävlingen
* Generera resultat rapport
* Generera rapport till SBF

### Efter tävlingen
* Skicka tack meddelande och resultat till alla deltagare
