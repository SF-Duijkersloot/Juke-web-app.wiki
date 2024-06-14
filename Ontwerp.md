# Beschrijving van mogelijke concepten

### Muziek ontdekkings app
Met deze app kunnen muziekliefhebbers nieuwe muziek ontdekken, gebaseert op hun muziek smaak. Dit doen we door de account te linken aan de gebruiker's Spotify, hiermee heeft de app meteen in goed inzicht over de de muziek smaak en geschiedenis van de gebruiker. Vervolgens kunnen de gebruikers als een soort tinder swipen op de muziek wat ze wel of niet leuk vinden. Ook zou het mooi zijn om ervoor te zorgen dat je nieuwe nummers kan zoeken op basis van artiesten, genres of gewoon een bepaald nummer. Zo geven we de gebruikers veel vrijheid om nieuwe muziek te ontdekken op basis van hun eigen voorkeuren.

### Reisbuddy matchmaker
Een app die de gebruikers helpt om reisgezelschap te zoeken voor hun volgende avontuur. Gebruikers kunnen hun reisplannen en interesses delen, zoals bestemmingen, reisdata, activiteiten die ze willen doen, budget en reisstijl (bijvoorbeeld avontuurlijk, cultureel, ontspannend). Op basis van deze informatie zoekt de app naar potentiële reisbuddies die overeenkomende plannen en interesses hebben. Gebruikers kunnen profielen bekijken, chatten en mogelijk afspreken om samen te reizen als ze een goede match vinden.

### Taaluitwisselingsplatform
Deze app koppelt taalstudenten aan moedertaalsprekers voor conversatie en taaluitwisseling op basis van gedeelde interessegebieden en beschikbaarheid. Gebruikers geven aan welke talen ze willen leren en welke ze kunnen onderwijzen, waarna ze gematcht worden op basis van hun taalniveau. Dit biedt studenten praktijkervaring en de mogelijkheid om direct met moedertaalsprekers te oefenen, terwijl taaldocenten anderen kunnen helpen en hun eigen kennis kunnen delen.

# Onderbouwde keuze voor definitief concept
Ons definitieve concept wordt de **Muziek ontdekkings app**, wij gaan door met dit concept omdat het ten eerste ook relevant is voor ons. Wij zijn muziek liefhebbers en wij zijn dus al deel van de doelgroep. Na een klein onderzoekje hebben wij gevonden dat de Spotify web API perfect hiervoor is, hier kunnen wij ook recommendations opvragen.
#### Onze app zal "**Juke.**" heten

# Beschrijving van de doelgroep
- Kenmerken:
  - Leeftijd: Voornamelijk jongvolwassenen en volwassenen tussen 18 en 35 jaar.
  - Interesses: Passie voor muziek, van casual luisteraars tot fanatieke muziekliefhebbers.
  - Technologiegebruik: Comfortabel met het gebruik van digitale platforms zoals Spotify en mobiele apps.

- Wensen en doelen:
  - Ontdekken van nieuwe muziek: Ze willen hun muzikale horizon verbreden en nieuwe artiesten en nummers ontdekken die passen bij hun smaak en voorkeuren.
  - Personalisatie: Ze willen graag op maat gemaakte aanbevelingen die zijn afgestemd op hun individuele luistergeschiedenis en voorkeuren.
  - Gemak: Ze zoeken naar een eenvoudige en intuïtieve manier om nieuwe muziek te ontdekken, zonder veel tijd te hoeven besteden aan het zoeken naar geschikte nummers.

- Uitdagingen:
  - Overweldiging: Het grote aanbod van muziek kan overweldigend zijn, waardoor het moeilijk kan zijn om nieuwe artiesten en nummers te vinden die echt aanspreken.
  - Muzikale stagnatie: Sommige gebruikers kunnen vast komen te zitten in een routine van het luisteren naar dezelfde muziekgenres of artiesten, en hebben moeite om nieuwe inspiratie op te doen.

## Empathy map
#### Voor deze doelgroep hebben wij ook een empathy map gemaakt, de empathy map is gebaseert op het huidige gedrag van de gebruiker.
<img src="https://i.ibb.co/0Cz5Gp9/IMG-0475.jpg" width="700" alt="Empathy map">


# Onderzoek naar vergelijkbare sites
Welke vergelijkbare applicaties heb je bekeken? Wat voor features hebben die sites of wat lijkt daar juist te ontbreken? Wat kun je daaruit gebruiken om je eigen ontwerp te verbeteren?

# Onderzoek naar vergelijkbare sites
Welke vergelijkbare applicaties heb je bekeken? Wat voor features hebben die sites of wat lijkt daar juist te ontbreken? Wat kun je daaruit gebruiken om je eigen ontwerp te verbeteren?

## Apps die vergelijkbaar zijn met ons concept zijn en:
 - Spotify
 - Stats.fm (Spotistats)
 - Tinder

### Features die wij willen overnemen van **Spotify**:
 - Data van Spotify (Web API)
 - Styling baseren op die van spotify
 - Playlists/Collections maken

### Features die wij willen overnemen van **Stats.fm**:
 - Visualistie en verzamelen van Spotify data
   - Zoals: Top nummers, genres, recente activiteit op spotify

### Features die wij willen overnemen van **Tinder**:
 - Items (in ons geval nummers) laten zien in cards
 - Het swipe systeen
   - Rechts = Like
   - Links = Dislike

Gebruikte CMD Methode:
[https://cmdmethods.nl/cards/library/benchmark-creation](https://cmdmethods.nl/cards/library/benchmark-creation)

# Job stories
Beschrijf de functionaliteit die jullie willen gaan realiseren in de vorm van meerdere job stories. Zie: [https://jtbd.info/replacing-the-user-story-with-the-job-story-af7cdee10c27](https://jtbd.info/replacing-the-user-story-with-the-job-story-af7cdee10c27).

 - Wanneer ik de aanvelingen van Juke ga luisteren, wil ik een korte snippet van het nummer horen, zodat ik niet lang hoef te wachten op het refrein/belangrijke stuk van het nummer.
 - Wanneer ik een nummer hoor dat ik leuk vind tijdens het beluisteren van de Juke aanbevelingen, wil ik de optie hebben om het nummer op te slaan in mijn Spotify-afspeellijst (of makkelijk een nieuwe lijst kunnen aanmaken), zodat ik het later gemakkelijk terug kan vinden.
 - Wanneer ik niet geïnteresseerd ben in een bepaald nummer dat wordt aanbevolen door Juke, wil ik de mogelijkheid hebben om het nummer over te slaan of af te wijzen, zodat mijn aanbevelingen beter aansluiten bij mijn smaakvoorkeuren
 - Wanneer... , wil ik... , zodat...

# User Requirement List
Hieronder is onze user requirement list te zien, de verschillende requirements hebben een prioriteit gekregen door de MoSCoW methode te gebruiken.
- **M** -> Must have
- **S** -> Should have
- **C** -> Could have
- **W** -> Won't have

- Aanmeldings- en Gebruikersbeheer
  - **(M)** Gebruikers moeten zich kunnen aanmelden met hun Spotify-account.
  - **(M)** Gebruikers moeten hun profiel kunnen bekijken.
  - **(M)** Gebruikers moeten zich kunnen afmelden van de web-app.

- Muziekaanbevelingen
  - **(M)** Aanbevelingen op Basis van Luistergeschiedenis: De web-app moet aanbevelingen doen op basis van de recente luistergeschiedenis van de gebruiker op Spotify.
  - **(M)** Aanbevelingen op Basis van persoonlijke top Nummers: De web-app moet aanbevelingen doen op basis van de top nummers van de gebruiker op Spotify.
  - **(C)** Populaire Aanbevelingen: De web-app moet populaire nummers aanbevelen die veel worden beluisterd door andere gebruikers met vergelijkbare smaak.

- Interactie met Aanbevelingen
  - **(M)** Swipe Functie: Gebruikers moeten nummers naar rechts kunnen swipen als ze het nummer leuk vinden en naar links kunnen swipen als ze het nummer niet leuk vinden.
  - **(M)** Nummer Opslaan: Gebruikers moeten de optie hebben om een nummer dat ze leuk vinden op te slaan in een Spotify-afspeellijst.
  - **(M)** Nummer Overslaan: Gebruikers moeten de optie hebben om een nummer over te slaan als ze het niet leuk vinden.

- Gebruikerservaring
  - **(S)** Zoekfunctie: Gebruikers moeten handmatig naar nummers of artiesten kunnen zoeken binnen de web-app.
  - **(M)** Afspelen van Fragmenten: Gebruikers moeten een fragment van elk aanbevolen nummer kunnen beluisteren voordat ze besluiten het leuk te vinden of over te slaan.

- Feedback en Optimalisatie
  - **(W)** Feedback Functie: Gebruikers moeten feedback kunnen geven over de nauwkeurigheid van de aanbevelingen.
  - **(C)** Voorkeuren Instellen: Gebruikers moeten hun muziekvoorkeuren kunnen instellen of aanpassen voor betere aanbevelingen.

- Integratie met Spotify
  - **(S)** Synchronisatie met Spotify: De web-app moet naadloos synchroniseren met de Spotify-bibliotheek van de gebruiker.
  - **(C)** Afspelen op Spotify: Gebruikers moeten de mogelijkheid hebben om een aanbevolen nummer direct af te spelen op Spotify.
  - **(C)** Afspeellijsten Beheren: Gebruikers moeten hun Spotify-afspeellijsten kunnen beheren binnen de web-app.

- Beveiliging en Privacy
  - **(S)** Gegevensbescherming: De web-app moet voldoen aan de GDPR en andere relevante regelgeving omtrent gegevensbescherming.
  - **(S)** Privacy Instellingen: Gebruikers moeten hun privacy-instellingen kunnen beheren, zoals welke gegevens worden gedeeld en hoe hun gegevens worden gebruikt.

- Ondersteuning en Hulp
  - **(C)** Helpsectie: De web-app moet een helpsectie bevatten waar gebruikers antwoorden kunnen vinden op veelgestelde vragen.
  - **(C)** Contact Ondersteuning: Gebruikers moeten contact kunnen opnemen met de ondersteuningsteam voor hulp en technische ondersteuning.

# Wireframes en schermontwerpen
Maak wireframes en schermontwerpen voor de verschillende pagina's in je interface. Het kan heel nuttig zijn om, voordat je gaat coderen, van de verschillende pagina's van je site een wireflow of flowchart te maken, zodat je een goed beeld krijgt hoe de gebruiker door je site heen navigeert en hoe de verschillende onderdelen van je site met elkaar samenhangen.

### Lofi en MeFi schermen
<img width="1192" alt="image" src="https://github.com/SF-Duijkersloot/Juke-web-app/assets/43574905/cdb199f2-3149-4aca-a1e6-728da45f5289">

### Probeersel voor de inlog pagina styling
<img width="1236" alt="image" src="https://github.com/SF-Duijkersloot/Juke-web-app/assets/43574905/7337d127-0cac-4af4-8bab-9e9cdae05862">


### Een paar HiFi schermen
<img width="1337" alt="image" src="https://github.com/SF-Duijkersloot/Juke-web-app/assets/43574905/232d722f-6e01-4717-b34e-95da3c557517">


## Moodboard
<img src="https://i.ibb.co/74kGtxy/moodboard.png" width="700" alt="Moodboard for the Juke web-app">

### Logo ideeën
<img src="https://i.ibb.co/TL5BYdN/Juke-logo-ideas.png" width="700" alt="Logo ideas for the Juke web-app">

We hebben uiteindelijk gekozen voor een woordlogo met het font "Unbounded".


# Stijlblad
Leg hier gezamenlijke stijlelementen vast:
* gezamenlijke iconen en navigatiestructuren
<img src="https://i.ibb.co/dbB5ZtY/Juke-styleguide.png" width="700" alt="Styleguide for the Juke web-app">