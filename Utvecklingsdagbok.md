Welcome to the slutprojektvt19webbserver wiki!

## Inlägg 1 (2019-03-21)
### Vad har jag gjort?
Gjort all grundläggande mappstruktur och länk till github. Även kommit på en idé och gjort en idé beskrivning. 

### Vad har jag haft för problem?
Tog ett tag att komma på flera olika ideer som var kul men också inte för svåra.

### Vad ska jag göra nästa gång?
Skapa sekvensdiagram, Databas, slimfiler och börja koda sidan.

## Inlägg 2 (2019-03-28)
### Vad har jag gjort?
Gjort klart inloggningssystemet, databasen för detta och gjort att man kan se om man är inloggad eller inte.

### Vad har jag haft för problem?
Tog lång tid att förstå hur man jämför hashat lösenord i databasen med det man skriver in.

### Vad ska jag göra nästa gång?
Göra så att man kan göra inlägg.

## Inlägg 3 (2019-04-04)
### Vad har jag gjort?
Jag har lagt till fixat så att när man skriver in fel saker i login fältet så kommer man till en fin error sida. 
Gjort en ny tabell i databasen för inlägg på forumet.
Lagt till en ny slimsida där man skriver sina text inlägg, har också försökt skriva SQL koden för att då in denna text till databasen.

### Vad har jag haft för problem?
I slutet fick jag ett problem med att länka ihop id från en användare med id på inläggen i databasen. Började ändra på att jämföra id istället för username vid saker som login för att spara id i params istället för username, han dock inte klart med att felsöka detta.

### Vad ska jag göra nästa gång?
Försöka åtgärda det problem jag hade idag och sedan förmodligen lägga till kommentarer och sedan mer avancerad funktionalitet som "uppvote" av inlägg. Ska även göra sekvensdiagram. 

## Inlägg 4 (2019-04-11)
### Vad har jag gjort?
Jag har åtgärdat felet med loginsytemet (Jämförde username till id på ett ställe), gjorde så att inläggen syns på startsidan + man ser vem som har skrivit dem. La även till en logga ut knapp.

### Vad har jag haft för problem?
Tog rätt mycket felsökande för att hitta login felet, hur man gjorde så att inläggen som låg på databasen skrevs ut till slim hade jag en del problem med. 

### Vad ska jag göra nästa gång?
Möjligtvis lägga till en kommentars funktion för inläggen eller göra så att man kan lägga in bilder i sina inlägg. 

## Inlägg 5 (2019-04-25)
### Vad har jag gjort?
Uppdaterade min produktbeskrivning och började att lägga till så att man kan kommentera på inlägg.
### Vad har jag haft för problem?
Fattade inte hur jag skulle länka kommentaren till både en visst inlägg och en användare. Hur tabellen i databasen skulle se hade jag också svårigheter med men jag tror att jag löste det, (text, user_id, comment_id).
### Vad ska jag göra nästa gång?
Fortsätta med att implementera kommentarer. 

## Inlägg 6 (2019-05-02)
### Vad har jag gjort?
Försökt få kommentarer att fungera, också skrivit mer på dokumentationen.
### Vad har jag haft för problem?
Inte fått kommentarer att fungera, något med databasen som inte funkar.
### Vad ska jag göra nästa gång?
Finslipa och lämna in

## Inlägg 7 (2019-05-09)
### Vad har jag gjort?
Började dela upp min kod mellan sql kod och ruby. 
### Vad har jag haft för problem?
Hur man fick data som används i båda filerna att föras över på ett korrekt sätt. Fixade det genom att returnera den data som krävs i module.rb och sedan anropa funktionen i app.rb. 
### Vad ska jag göra nästa gång?
Komplimentera mitt projekt utefter bedömningen av läraren.

## Inlägg 8 (2019-05-16)
### Vad har jag gjort?
Fixade ett problem med inloggningssystemet som gjorde så att lösenordet inte spelade roll om det var rätt eller inte, det enda som krävdes var att användarnamnet fanns i databasen. Slutförde även uppdelningen av kod.
### Vad har jag haft för problem?
Blev ett error när både lösenord och användarnamn var fel, den kunde inte hantera när funktionen returnerade nil. Fixade detta genom att lägga till ett if statement som gjorde att man redirectades direkt till error sidan om funktionen returnerade nil. 
### Vad ska jag göra nästa gång? 
Ska se om jag måste komplettera något mer.  

## Inlägg 9 (2019-05-23)
### Vad har jag gjort?
Har lagt till before filter som kollar att man är inloggad innan man får komma in på vissa routes. 
### Vad har jag haft för problem?
Syntaxen till configure var oklar men löstes med hjälp av lärare.
### Vad ska jag göra nästa gång?
Ska fixa så att man använder configure istället för en global variabel när man validerar. 