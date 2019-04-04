# slutprojektvt19webbserver

# Projektplan

## 1. Projektbeskrivning
Ett forum likt Reddit/Flashback med användar skapta inlägg som folk sedan kan kommentera på.

## 2. Vyer (sidor)
- Homepage, startsidan dit man kommer när man surfar in på sidan. Här kan man se alla inlägg och även knappar för att
logga in och registrera ett nytt konto.
- Registrerings delsida, sidan dit man kommer om man klickar på "register" knappen på Homepage. Här skapar man ett 
konto genom att skriva in ett användarnamn, lösenord och email-adress.
- Login delsida, sidan dit man kommer om man klickar på "login" knappen på Homepage. Här skriver man in sitt användarnamn och lösenord och klickar sedan på login för att då bli redirectad till Homepage igen.  

## 3. Funktionalitet (med sekvensdiagram)
Basic funktionalitet:
- Alla inlägg är bara text. 
- Inloggningssystem + registrering (databas). 
- Skriva egna inlägg.
- Läsa andras inlägg. 
- Kommentera under sina egna och andras inlägg.  
- Man ska kunna läsa inlägg även om man inte är inloggad.
- Man måste dock vara inloggad för att skapa inlägg och kommentera.

Mer avancerad funktionalitet:
- Rösta upp och ner inlägg + kommentarer.
- Kunna lägga till andra användare som vänner. 
- Kunna lägga till bilder + videor i sina inlägg. 

## 4. Arkitektur (Beskriv filer och mappar)
- misc (miscellaneous, filer som inte passar in i någon annan mapp)
- psd (Photoshop filer)
- site (där all kod för hemsidan finns)
  - css (alla css-filer)
  - db (databas-filer)
  - img (bilder)
  - JS (Javascript)
  - views (slim-filer)
  - app.rb 
## 5. (Databas med ER-diagram)
