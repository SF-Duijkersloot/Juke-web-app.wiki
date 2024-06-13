_Elk teamlid maakt een eigen persoonlijke pagina._

# Verslag per week
## Week 3
### Wat heb ik deze week gedaan per competentie?
> Prototypen en uitwerken: MongoDB aangemaakt!
> Ontwerpen: UI doorgenomen(mijn groepje heeft het ontworpen)

### Welke hulpvragen heb ik?
> Wat is MongoDB precies. Database?

### Welke feedbackvragen heb ik?
/

### Welke feedback heb ik ontvangen?
/

## Week 4
_Herhaal deze structuur voor elke projectweek_

### Wat heb ik deze week gedaan per competentie?
> **Verbeelden en conceptualiseren**: Ik heb onderzoek gedaan naar de Spotify API. En vanuit het perspectief van de gebruiker bepaald welke endpoints en requests we allemaal nodig gingen hebben. En daar een lijstje van gemaakt. Dit zal er voor zorgen dat we tijdens het bouwen makkelijker weten wat we wel en niet kunnen bouwen en linkjes naar de info ervan hebben. Op deze manier ben ik ook bekender geworden met de termen uit de api.

> **Oriënteren en begrijpen**: We hebben deze week gespard over ons concept en schermen flow, zodat iedereen op een lijn zat met welke pagina's we zouden gaan maken en wisten wat wel en niet mogelijk was met de app. Bijvoorbeeld muziek swipen gebaseerd op genre. We hebben dus de keuze gemaakt om alleen te kunnen swipen op tracks en artiesten.

### Welke feedbackvragen heb ik?

> Hoe moet ik nu verder? Ik heb nooit eerder met backend code gewerkt en het is me niet duidelijk waar ik nu moet beginnen. Vooral omdat Sep ook wel al wat dingen had opgezet. Hier was ik nog maar een klein beetje over ingelicht.

### Welke feedback heb ik ontvangen?
> Sep heeft wat uitleg gegeven over hoe verder en wat hij al had opgezet qua code. Ook heb ik gehoord dat het handig was om de uitleg video over Github te kijken. Dit zou later in het project minder chaos veroorzaken.

## Week 5

### Wat heb ik deze week gedaan per competentie?
> Prototypen en uitwerken: MongoDB aangemaakt! (als oefening)
> Samen ontwerpen / Oriënteren en begrijpen: Ik heb samen met Sep de User Requirement list opgesteld. Om daaruit prioriteiten te stellen hebben we de MoSCoW methode toegepast op de lijst.

### Welke hulpvragen heb ik?
> Wat is MongoDB precies. Database?

## Week 6

### Wat heb ik deze week gedaan per competentie?
> **Evalueren**: Sep en ik hebben geïttereerd over wat handig zou zijn met swipen. Alleen op je toptracks en artiesten (wat we al aan het bouwen waren > "is dit goed genoeg?"), of ook op eventuele zoekresultaten, zodat je je beeld meer kan verbreden in de app. Omdat de gebruiker zijn/haar doel is om nieuwe muziek te leren kennen, vonden we het een goed idee om swipen gebaseerd op zoekresultaten, in onze website toe te voegen. Zo kan de gebruiker evt nog nieuwe genres leren kennen die hij/zij in eerste instantie nooit zou beluisteren, en zijn 'muziekscope' verbreden.

> **Prototypen en uitwerken**: Deze week heb ik gewerkt aan wat simpele functies waarvan we ook zeker wisten dat we dit wilde verwerken in de website. Denk aan een logout button, het ophalen van profielgegevens en ik heb een begin gemaakt aan het toevoegen van een nummer in een playlist.

Logout:

<img width="492" alt="Scherm­afbeelding 2024-06-13 om 17 14 08" src="https://github.com/SF-Duijkersloot/Juke-web-app/assets/58852113/42d081d5-d3bf-4376-98fd-16f435443dd2">

Profielgegevens opvragen: 

<img width="460" alt="Scherm­afbeelding 2024-06-13 om 17 15 37" src="https://github.com/SF-Duijkersloot/Juke-web-app/assets/58852113/79b3ddba-e44c-450c-9c88-54cf83c38875">

Recommendations: 
Sep had het voor elkaar gekregen om de toptracks aan te vragen, dus ben ik aan de slag gegaan met het opvragen recommendations op basis van die toptracks. Dit is me uiteindelijk goed gelukt. Wel had ik wat errors die ik uiteindelijk in chatGPT heb gezet. Zie bron: https://chatgpt.com/share/11f59830-5e14-43c0-b184-7dfb79c088b2. 

<img width="733" alt="Scherm­afbeelding 2024-06-13 om 17 53 51" src="https://github.com/SF-Duijkersloot/Juke-web-app/assets/58852113/f526d03d-af32-4513-af0b-f653d1270718">

<img width="821" alt="Scherm­afbeelding 2024-06-13 om 17 55 47" src="https://github.com/SF-Duijkersloot/Juke-web-app/assets/58852113/53924464-4021-419f-a328-49cc6919c8c6">

<img width="954" alt="Scherm­afbeelding 2024-06-13 om 17 56 49" src="https://github.com/SF-Duijkersloot/Juke-web-app/assets/58852113/9ac156b1-6fa7-4096-b7ed-1151c0fe6407">

Recommendations vervolg > like + dislike + playPreview
Begin gemaakt aan het liken en disliken van nummers (het lukte me nog niet helemaal. Sep heeft het uiteindelijk wel helemaal werkend gemaakt met zijn verdere code): zie ChatGPT chat: https://chatgpt.com/share/e4259390-f82a-41b0-bd90-670ce1cda0e1.
Terwijl Sep bezig was met dat te fixen ben ik verder gegaan met een playPreview function. Om nieuwe muziek te leren kennen moet je wel de muziek kunnen horen tijdens het swipen. Zie code hieronder. 

<img width="736" alt="Scherm­afbeelding 2024-06-13 om 20 11 45" src="https://github.com/SF-Duijkersloot/Juke-web-app/assets/58852113/59023801-78e4-4f75-af02-41f6defb3183">

Na deze code te hebben geschreven en het werkte kwam ik erachter dat niet elk nummer een preview heeft. Ik heb voorgesteld aan sep om dat ergens eruit te filteren. Vervolgens heeft Sep de filterRecommendations functie geschreven in de server.js.

Searchbar op de zoek.ejs: 
Aan het eind van de week ben ik ook nog begonnen aan de searchResults en zoek pagina. Allereerst heb ik bij verkennen een zoekbalk erin gecodeerd. We hebben er voor besloten om dit niet met list.js te doen, maar via de backend. List.js hebben we uiteindelijk wel op andere plekken nog toe kunnen passen (Joost zijn code). 

zie searchbar code: 
<img width="1117" alt="Scherm­afbeelding 2024-06-13 om 17 30 35" src="https://github.com/SF-Duijkersloot/Juke-web-app/assets/58852113/1b9b931c-ac79-424f-ac68-757040c34c64">

<img width="903" alt="Scherm­afbeelding 2024-06-13 om 17 29 46" src="https://github.com/SF-Duijkersloot/Juke-web-app/assets/58852113/f4cd1891-5230-4c59-8c10-41b37faf839b">

Searchresults.ejs:
<img width="1023" alt="Scherm­afbeelding 2024-06-13 om 20 44 53" src="https://github.com/SF-Duijkersloot/Juke-web-app/assets/58852113/b25be98d-f6a1-4edf-9dd9-1e73bdcbaba6">

Nu zou ik alleen nog de "get recommendations" knop op de searchResults pagina moeten laten werken door de track.id mee te geven in de parameter.


> **Oriënteren en begrijpen**: We hebben deze week gespard over ons concept en schermen flow, zodat iedereen op een lijn zat met welke pagina's we zouden gaan maken en wisten wat wel en niet mogelijk was met de app. Bijvoorbeeld muziek swipen gebaseerd op genre. We hebben dus de keuze gemaakt om alleen te kunnen swipen op tracks en artiesten.

### Welke feedbackvragen heb ik?

> Hoe moet ik nu verder? Ik heb nooit eerder met backend code gewerkt en het is me niet duidelijk waar ik nu moet beginnen. Vooral omdat Sep ook wel al wat dingen had opgezet. Hier was ik nog maar een klein beetje over ingelicht.

### Welke feedback heb ik ontvangen?
> Sep heeft wat uitleg gegeven over hoe verder en wat hij al had opgezet qua code. Ook heb ik gehoord dat het handig was om de uitleg video over Github te kijken. Dit zou later in het project minder chaos veroorzaken.
## Week 7
## Week 8

# Technisch onderzoek
## Naam onderwerp
Beschrijf het volgende:
* Welk technisch onderwerp heb je onderzocht?
* Welke bronnen heb je geraadpleegd?
* Wat heb je geleerd over het onderwerp, welke conclusies heb je getrokken?
* Welke alternatieve oplossingen heb je onderzocht? Denk bv aan verschillende libraries of modules, frontend of backend oplossingen, verschillende manieren om je data te organiseren etc.
* Welke oplossing heb je gekozen en waarom?

## Naam onderwerp
## Naam onderwerp
_Vul naar behoefte aan met meer onderwerpen_

# Evaluatie
Beschrijf het volgende:
* Op welke manieren heb je je prototype geevalueerd? Benoem gebruikte [CMD methods](https://cmdmethods.nl/)
* Beschrijf de aanpak van je test / evaluatie
* Beschrijf de resultaten van je test / evaluatie
* Hoe ga je deze resultaten gebruiken om je prototype verder te verbeteren?