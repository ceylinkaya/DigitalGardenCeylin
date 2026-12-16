https://github.com/ceylinkaya/DigitalGardenCeylin/blob/5b184e4c53127864870362fdb2b252866cbd66fe/index.html#L33-L38

## Dinsdag 1 december | Practicum Formulieren

Tijdens dit practicum heb ik geleerd uit welke elementen een formulier bestaat en hoe je deze kunt vormgeven met HTML en CSS. Hierbij heb ik onder andere gewerkt met labels, inputvelden, checkboxes, fieldsets en verschillende states, zoals hover en focus.
Ik heb het formulier direct in mijn eigen Digital Garden toegevoegd en alvast een beetje aangepast aan mijn ontwerp.

<img src="readme-images/form1.png" alt="code form" width="300">
<img src="readme-images/form2.png" alt="code form" width="300">
<img src="readme-images/form3.png" alt="final form" width="300">

## Woensdag 2 december | Wireflows & Dark Patterns

Tijdens de les hebben we gekeken naar dark patterns. Hiervoor hebben we een wireflow gemaakt van Roblox, waarin we verschillende dark patterns hebben aangegeven.

Bij het kopen van Robux worden bepaalde opties bijvoorbeeld aangeduid als 'meest gekocht' of 'voor jou'. Hierdoor word je als gebruiker gestuurd naar een bepaalde aankoop.

Ook heeft Roblox een kopje met 'games die je mist'. Hierdoor krijg je het gevoel dat je iets mist, terwijl de aanbevolen games niet altijd aansluiten bij je interesses.

<img src="readme-images/wireframedp.png" alt="darkpattern wire frame" width="500">

### 1. Wat is een wireflow en wat heb je eraan?

Een wireflow is een combinatie van wireframes en een flowchart. Hiermee maak je duidelijk hoe een gebruiker door verschillende schermen van een website of app heen gaat.

### 2. Wat zijn dark UX patterns? Geef drie voorbeelden.

Dark UX patterns zijn ontwerpkeuzes die gebruikers misleiden of beïnvloeden om iets te doen wat ze misschien helemaal niet willen.

- Social proof: een aankoop aantrekkelijker maken door er 'meest gekocht' bij te zetten.
- FOMO: gebruikers het gevoel geven dat ze iets missen.
- Hidden costs: extra kosten die pas aan het einde van een aankoop zichtbaar worden.## Maandag 30 november | Sprint 2

### Check-out

**1. Wat zijn HTML landmark role elements?**

Landmark elements zijn HTML-elementen die de verschillende onderdelen van een website aangeven, zoals `<header>`, `<nav>`, `<main>` en `<footer>`. Ze zorgen voor een duidelijke structuur en helpen mensen die een screenreader gebruiken om makkelijker door een website te navigeren.

**2. Wat zijn heading elementen en hoe horen deze 'genest' te worden?**

Heading elementen zijn de koppen van een website, van `<h1>` tot en met `<h6>`. De h1 is de belangrijkste titel, gevolgd door h2 voor tussenkopjes en h3 voor eventuele subonderwerpen. Het is belangrijk om een logische volgorde aan te houden en geen niveaus over te slaan.

**3. Hoe ga jij met cookies om?**

Ik ben altijd al heel bewust bezig met cookies. Ik zet altijd alle cookies die niet noodzakelijk zijn uit, omdat ik niet wil dat websites onnodig gegevens over mij verzamelen of mijn online gedrag volgen. Na het volgen van dit college is mijn gedrag niet echt veranderd, maar begrijp ik wel beter waarom het belangrijk is om hier bewust mee om te gaan.

## 28 en 29 november | Verder ontwikkelen Digital Garden

### Achtergrond & Light/Dark mode

Na mijn gesprek met Barbera wilde ik mijn achtergrond meer laten aanvoelen als een echte houten tafel waarop mijn archiefmapjes liggen. Via ambientCG heb ik een gratis houttextuur gevonden. Deze heb ik met Adobe lichter en donkerder gemaakt voor mijn light en dark mode.

Met behulp van een voorbeeld uit de les heb ik een toggle gemaakt waarmee je kunt wisselen tussen de twee thema's. Hierbij heb ik gebruikgemaakt van :has(), :checked en een pseudo-element (::after). Ook heb ik met position relative en absolute de toggle rechtsboven geplaatst.

Bron: https://ambientcg.com/

### Custom properties

Ik heb de kleuren uit mijn eerder gemaakte kleurenpaletten verwerkt in custom properties. Eerst had ik op verschillende plekken in mijn CSS losse HEX-codes staan. Door gebruik te maken van custom properties kan ik mijn kleuren makkelijker aanpassen en blijft mijn code overzichtelijker.

Ook heb ik ervoor gezorgd dat de tekstkleur mee verandert wanneer je wisselt tussen light en dark mode.

### Archiefmapjes

Tijdens het zoeken naar inspiratie kwam ik de website Mosby's Files tegen. Ik vond vooral de overlappende mapjes en de manier waarop deze geopend worden interessant. Ik wil dit idee verder ontwikkelen op een manier die bij mijn eigen concept past.

Ik heb gebruikgemaakt van details en summary, waardoor de mapjes zonder JavaScript geopend en gesloten kunnen worden. Met CSS Grid heb ik de tabbladen verdeeld over vier kolommen, zodat ze steeds een stukje naar rechts verspringen.

In het begin had ik moeite met het grid, omdat niet alleen mijn tabbladen maar ook mijn volledige mapjes en introductieteksten naast elkaar kwamen te staan. Uiteindelijk heb ik de selectors voor de kleuren en de posities van elkaar gescheiden, waardoor dit is opgelost.

Ook heb ik crèmekleurige vlakken aan de binnenkant toegevoegd die op papieren moeten lijken. Met een negatieve margin overlappen de mapjes elkaar nu.

Inspiratie: https://mosbyfiles.com/

### Typografie

Voor mijn titel heb ik uiteindelijk twee lettertypes gekozen:

- Tangier Bold voor 'Cey's'
- Anzeigen Grotesk Regular voor 'ARCHIVE'

Ik vind het contrast tussen het sierlijke en het dikke, strakke lettertype mooi passen bij de persoonlijke en editorial uitstraling van mijn Garden. Ik heb de lettertypes via een webproject van Adobe Fonts toegevoegd aan mijn HTML en met een span afzonderlijk vormgegeven in CSS.

Voor de lopende teksten en tabbladen moet ik nog een definitief lettertype kiezen.

## Vrijdag 27 november | Retrospect 1 & Check-out

### Oriënteren en begrijpen

Het doel van deze opdracht is om meer te leren over HTML en CSS en hoe ik hiermee zelf een website kan bouwen. Inmiddels begrijp ik beter dat HTML voor de inhoud en structuur van een website is en CSS voor de vormgeving. Ik vind het soms nog lastig om te weten welke codes ik precies nodig heb en wat er allemaal mogelijk is. Ook moet ik rekening houden met toegankelijkheid, responsive design en light- en darkmode. Omdat ik ziek ben geweest, heb ik helaas minder tijd gehad om mij hierin te verdiepen en aan mijn website te werken.

### Verbeelden en conceptualiseren

Aan het begin van deze sprint heb ik verschillende ideeën bedacht, waaronder Gaudí, astronomie, een interactieve kamer en een persoonlijk archive. Uiteindelijk heb ik voor het archive gekozen omdat ik hierin meerdere interesses van mezelf kan verwerken. Ik heb visual research gedaan, een moodboard gemaakt, kleurenpaletten samengesteld en verschillende layouts geschetst met de Crazy 8-methode. Ik ben alleen nog niet helemaal tevreden met de huidige uitstraling van mijn website, omdat deze nog niet goed aansluit bij de sfeer die ik voor ogen heb. Daarom wil ik nog verder experimenteren met de layout, texturen, typografie en kleuren.

### Prototypen en uitwerken

Ik heb een begin gemaakt aan mijn HTML en CSS, maar ben helaas nog niet zo ver als ik had willen zijn doordat ik ziek was. Ik merk dat ik het soms lastig vind om mijn ideeën om te zetten naar code. Mijn volgende stap is om eerst de HTML-structuur verder uit te werken en daarna met CSS de vormgeving toe te passen. Ik wil ook meer experimenteren met CSS Grid en ervoor zorgen dat mijn website op verschillende schermgroottes goed werkt. Daarna wil ik testen of de website duidelijk en toegankelijk is voor bezoekers.

### Evalueren

Ik wilde tijdens deze sprint een persoonlijke website maken waarin mijn interesses en mijn eigen stijl terugkomen. Het bedenken van het concept, het verzamelen van inspiratie en het maken van schetsen vond ik leuk. Het technische gedeelte vind ik nog wat lastiger. Door mijn ziekte heb ik achterstand opgelopen en voldoet mijn website nog niet aan alle eisen van de Definition of Done. Ik moet onder andere mijn HTML verder uitwerken en controleren, mijn CSS verbeteren en mijn website testen op toegankelijkheid, responsive design en light- en darkmode. Ook moet ik letten op het gebruik van afbeeldingen en de rechten hiervan. Voor de komende tijd wil ik meer aandacht besteden aan het daadwerkelijk bouwen van mijn website en minder lang blijven hangen bij het bedenken van de perfecte vormgeving.

<img src="readme-images/zelfevaluatie1.png" alt="Retrospective pagina 2" width="500">

### Retrospect 1

Tijdens de retrospect hebben we teruggekeken op de afgelopen twee weken. We hebben een piek- en daltekening gemaakt en gekeken naar onze ontwikkeling binnen de verschillende CMD-competenties.

In de eerste week vond ik de leerstof interessant en vond ik het leuk om bezig te zijn met mijn concept en de verschillende opdrachten. In de tweede week ging de leerstof voor mijn gevoel erg snel. Door OV-problemen en doordat ik ziek was heb ik lessen gemist, waardoor ik achterstand heb opgelopen.

<img src="readme-images/RS1-1.png" alt="Retrospective pagina 1" width="460">
<img src="readme-images/RS1-2.png" alt="Retrospective pagina 2" width="500">

### Metafoor: Een reis met vertraging

Ik heb gekozen voor een treinreis als metafoor. Ik begon enthousiast aan deze sprint, maar liep onderweg letterlijk en figuurlijk vertraging op. In Sprint 2 wil ik mijn achterstand zoveel mogelijk inhalen en verder werken aan mijn Digital Garden.

<img src="readme-images/metafoor.png" alt="Retrospective pagina 1" width="500">

### Check-out

Dit weekend wil ik vooral mijn HTML en CSS verder uitwerken en up-to-date brengen met de theorie die we de afgelopen twee weken hebben geleerd. Ook wil ik mijn README verder aanvullen en meer aandacht besteden aan het daadwerkelijk bouwen van mijn Digital Garden, zodat ik met een betere basis aan Sprint 2 kan beginnen.

## Woensdag 23 november | Check-out

### 1. Noem 3 Gestalt- of Designprincipes.

- Nabijheid: elementen die dicht bij elkaar staan, worden gezien als een groep.
- Contrast: door verschil in bijvoorbeeld kleur of grootte vallen bepaalde elementen meer op.
- Hiërarchie: door middel van grootte, kleur en positie maak je duidelijk welke elementen het belangrijkst zijn.

### 2. Hoe biedt een grid vrijheid, maar tegelijkertijd ook eenheid en structuur?

Een grid geeft je een vaste basis waarin je elementen kunt plaatsen. Binnen deze structuur kun je nog steeds spelen met verschillende groottes, posities en overlappingen. Hierdoor kun je creatief zijn zonder dat de layout onoverzichtelijk wordt.

### 3. Welk principe neem ik mee in een laatste iteratie van mijn Garden?

Ik wil vooral letten op balans. Omdat mijn Garden een scrapbook- en archive-uitstraling heeft, wil ik spelen met verschillende afbeeldingen, texturen en overlappingen. Ik wil dat het er speels en persoonlijk uitziet, maar tegelijkertijd wel overzichtelijk blijft.## Maandag 21 november | Check-out

### 1. Wanneer wordt een website 'lelijk' en hoe kun je dit oplossen?

Een website kan lelijk worden als er geen goede samenhang is tussen de kleuren, lettertypes en afbeeldingen. Ook als elementen niet goed uitgelijnd zijn of er te weinig witruimte is, kan een website rommelig worden. Dit kun je oplossen door een consistent kleurenpalet te gebruiken, te letten op visuele hiërarchie en elementen beter uit te lijnen.

### 2. Welke volgende stap neem ik om mijn website responsive te maken?

Ik wil eerst mijn mobiele layout verder uitwerken. Daarna wil ik met CSS Grid en media queries ervoor zorgen dat mijn website zich aanpast aan verschillende schermformaten. Ook wil ik tussendoor testen hoe mijn website eruitziet op verschillende schermgroottes.

### 3. Kan ik het ontwerp en de bouw van mijn Garden onderbouwen in Webby vocabulaire?

Mijn Garden is een persoonlijk archief met een nostalgische, gelaagde en speelse uitstraling. Ik wil dit bereiken door verschillende texturen, overlappende elementen en typografie te gebruiken. Met visuele hiërarchie wil ik ervoor zorgen dat de website ondanks de verschillende elementen overzichtelijk blijft. Ik werk mobile-first en gebruik HTML voor de structuur en CSS voor de vormgeving. Later wil ik ook hover-effecten en transitions toevoegen.

## Vrijdag 20 november | Mobile-first schetsen, kleurenpalet, typografie, voortgang en Check-out

### Check-out

### Welke feedback heb je gehad?

Ik heb tijdens mijn voortgangsgesprek feedback gekregen van Barbera. Ze gaf aan dat ik goed bezig was met mijn concept, maar dat ik mijn README beter moest bijhouden, omdat ik nog niet alles wat ik had gedaan erin had verwerkt.

Ook gaf ze aan dat ik een definitieve keuze moest maken voor mijn typografie. Omdat ik nog niet zo ver was met mijn HTML, adviseerde ze mij om online inspiratie te zoeken bij soortgelijke websites. Hierdoor kan ik mijn concept beter visualiseren en onderzoeken hoe ik mijn ideeën kan realiseren in HTML en CSS.

### Wat neem ik mee?

- Mijn README beter bijhouden.
- Lettertypes kiezen voor mijn Digital Garden.
- Inspiratie zoeken bij soortgelijke websites.
- Mijn HTML en CSS verder uitwerken.

### Mobile-first: van schermschetsen naar HTML/CSS

Tijdens de les hebben we onze mobile-first schetsen en eerste HTML-opzet besproken. Ik was op dat moment nog niet heel ver met mijn HTML. Ik had alleen een basisstructuur met navigatie, een titel en een introductietekst. Aan de vormgeving in CSS was ik nog niet begonnen.

### Typografie

Voor mijn typografieonderzoek heb ik een poster gezocht met lettertypes die passen bij de uitstraling van mijn Digital Garden. Ik vond vooral de combinatie van een sierlijk, handgeschreven lettertype en een strak, dikgedrukt lettertype interessant.

<img src="readme-images/typografieinspo.png" alt="poster inspo typografie" width="300">

Ik heb de poster in Adobe Fonts geüpload om met behulp van AI soortgelijke lettertypes te vinden. Hieruit kwamen verschillende mogelijkheden naar voren, zoals Gratia, Canora Verso en Savoir Faire JF.

<img src="readme-images/Fontmogelijkheden.png" alt="mogelijkheden voor de font" width="500">

Ik wil graag twee verschillende lettertypes combineren, zodat mijn titel een persoonlijke en speelse uitstraling krijgt. Voor de overige teksten wil ik een rustiger lettertype gebruiken, zodat alles goed leesbaar en overzichtelijk blijft. Mijn definitieve lettertypes wil ik nog kiezen.

### Kleurenpalet

Op basis van mijn directe visuele beelden heb ik via Adobe Color twee kleurenpaletten gemaakt voor mijn light en dark mode. In mijn visual research kwamen vooral donkerrode, bruine en crème kleuren terug. Deze kleuren passen goed bij de warme, persoonlijke en nostalgische sfeer die ik wil creëren.

Na een gesprek met Barbera ben ik verder gaan nadenken over hoe ik deze sfeer kan versterken. Ik wil in plaats van een effen achtergrond een houten achtergrond gebruiken, zodat het lijkt alsof mijn archiefmapjes op een tafel liggen. Dit past ook goed bij mijn inspiratie fotos/DIRECTE VISUELE BEELDEN op miro.

Mijn kleurenpaletten verschillen daarom niet heel veel van elkaar. Voor dark mode wil ik donker hout gebruiken en voor light mode licht hout. De overige kleuren wil ik grotendeels hetzelfde houden of omdraaien. Als bepaalde combinaties uiteindelijk niet mooi zijn of niet genoeg contrast hebben, wil ik deze
later nog aanpassen.

<img src="readme-images/KPD.png" alt="kleurenpalette donker" width="400">
<img src="readme-images/KPL.png" alt="kleurenpalette licht" width="400">

### Uitwerking Crazy 8

Vanuit mijn Crazy 8 en visual research heb ik vijf mobile-first schetsen gemaakt (schets 1 van de crazy 8). Ik ben verdergegaan met het idee van een persoonlijk archief en heb verschillende manieren onderzocht om mijn content en navigatie vorm te geven.

<img src="readme-images/mobileschets1.png" alt="mobile schetsen" width="400">
<img src="readme-images/mobileschets2.png" alt="mobile schetsen" width="400">

Ik heb geëxperimenteerd met de plaatsing van tabbladen, overlappende papieren, foto's, paperclips en de vorm van een notitieboek.

### Welke schets spreekt mij het meeste aan?

Schets 3 spreekt mij het meeste aan, omdat de verschillende mapjes duidelijk zichtbaar zijn en de bezoeker zelf kan kiezen welk onderwerp die wil bekijken. Ook wil ik elementen uit de andere schetsen meenemen en dan nogsteeds verwerken in de uitklapbare paginas, zoals de losse papieren en polaroids, om de scrapbook-uitstraling te behouden.

### Wat neem ik mee?

Ik wil verder onderzoeken hoe ik de archiefmapjes interactief kan maken en hoe ik mijn content overzichtelijk kan houden, ondanks de verschillende overlappende elementen.

## Woensdag 18 november | Practicum mooie kleuren en gradients

### Wat heb ik gedaan?

Ik ben naar de extra les van Sanne gegaan, waar we uitleg kregen over kleuren en verschillende soorten gradients in CSS. In CodePen heb ik zelf de kleuren aangepast en geëxperimenteerd met linear, radial en conic gradients.

<img src="readme-images/gradientpracticum.png" alt="gradient turkse vlag gecodeert" width="500">

We hebben de eerste twee opdrachten gemaakt. Bij de tweede opdracht hebben we samen met Sanne de Turkse vlag nagemaakt met CSS. Deze viel onder de moeilijkere opdrachten.
<img src="readme-images/turksevlaggradient.png" alt="gradient turkse vlag gecodeert" width="300">

### Wat heb ik geleerd?

Ik heb geleerd dat je met gradients niet alleen kleurverlopen, maar ook verschillende vormen en patronen kunt maken zonder afbeeldingen te gebruiken.

### Wat neem ik mee?

Ik zou deze techniek eventueel willen gebruiken om patronen en decoratieve elementen te maken die passen bij de uitstraling van mijn Digital Garden.

## Woensdag 18 november | Crazy 8 & Check-out

### Crazy 8

### Wat zijn de beste ideeën en waarom? En waarom de andere minder?

Ik vind schets 1 en 4 het beste passen bij mijn concept. Bij schets 1 wil ik met verschillende tabbladen werken, zodat mijn Garden echt op een persoonlijk archief lijkt. Bij schets 4 wil ik mijn favoriete recepten op een interactieve manier laten zien. De andere schetsen vind ik ook interessant, maar ik weet nog niet precies hoe ik deze wil verwerken. Schets 8 laat ik voor nu achterwege, omdat ik het openen van mijn Garden liever met een animatie wil doen.

### Zijn de uitgangspunten terug te zien in de schetsen? Hoe is dat zichtbaar?

Mijn sfeerwoorden komen terug in verschillende schetsen. Het nostalgische zie je bijvoorbeeld terug in de polaroids, camera en vinylplaten. Het gelaagde en geordend chaotische zie je terug in de overlappende foto's en archiefmappen. Het speelse wil ik vooral terug laten komen in de interactieve elementen.

### Is het idee online te vertalen? Hoe zouden vorm, kleur en typografie in een schermontwerp kunnen worden getoond?

Ik wil werken met warme kleuren, zoals donkerrood, bruin en crème. Daarnaast wil ik verschillende texturen en materialen gebruiken, zoals papier, dantel en patronen van Turkse tapijten. Qua typografie wil ik verschillende lettertypes combineren, bijvoorbeeld handgeschreven letters met een wat klassieker lettertype.

### Is het idee expressief? Zit er genoeg uitdaging in? Ga je hiermee nieuwe CSS-technieken leren?

Ik denk dat er genoeg uitdaging in mijn ontwerp zit, vooral door de verschillende lagen en interactieve elementen. Ik wil leren hoe ik afbeeldingen naar voren kan laten komen wanneer je eroverheen hovert. Ook wil ik experimenteren met animaties, transities en het overlappen van elementen.

### Is het idee leuk en verrassend? Heb je zin om dit ontwerp te maken?

Ik heb zin om dit ontwerp te maken omdat ik veel van mijn eigen interesses, persoonlijkheid en cultuur erin kwijt kan. Het lijkt me vooral leuk om een website te maken waarbij bezoekers zelf dingen kunnen ontdekken en niet meteen alles te zien krijgen.

<img src="readme-images/mijnonderwerp.png" alt="donkere versie site" width="400">

<img src="readme-images/posters.png" alt="UITGANSPUNTEN OPSCHRIJVEN" width="500">
<img src="readme-images/crazy8.png" alt="crazy 8 schetsen" width="400">

### Check-out

### 1. Leg uit waar het Visual Research in 3 stappen naartoe werkt.

Bij Visual Research begin je met het verzamelen van beelden die passen bij de sfeer van je onderwerp. Daarna zoek je naar beelden die jouw sfeerwoorden op een andere manier laten zien. Als laatste haal je hier visuele kenmerken en eigenschappen uit die je kunt gebruiken als uitgangspunten voor je eigen ontwerp.

### 2. Vertel in 2 zinnen waar jouw Garden over gaat en met welke content je dat gaat doen.

Mijn Digital Garden wordt een persoonlijk digitaal journal/archief waarin ik mijn interesses, herinneringen en cultuur verzamel. Dit wil ik laten zien door middel van foto's, tekeningen, teksten, verschillende texturen en interactieve elementen.

### 3. Vertel kort welk idee van de Crazy 8 je het liefst zou willen uitvoeren of verder zou willen onderzoeken.

Ik wil vooral schets 1 en 4 verder uitwerken. Schets 1 wil ik gebruiken als basis voor mijn Garden en bij schets 4 wil ik onderzoeken hoe ik mijn favoriete recepten op een speelse en interactieve manier kan laten zien. De andere ideeën wil ik misschien later verwerken.

## Dinsdag 17 november | Practicum Light & Dark

Vandaag ben ik extra naar school gegaan om de les over light en dark mode te volgen.

### Oefening 1: Light & Dark

Ik heb geoefend met custom properties en de light-dark() functie in CSS. Hiermee kon ik de kleuren van de website veranderen tussen een licht en donker thema.

### Oefening 2: Twee thema's

Bij deze oefening heb ik verder geoefend met het maken van een licht en donker thema voor een website.

<img src="readme-images/Donker.png" alt="donkere versie site" width="400">
<img src="readme-images/licht.png" alt="donkere versie site" width="400">

### Oefening 3: Responsive afbeeldingen

Ik heb geleerd hoe je met het picture-element verschillende afbeeldingen kunt laten zien, afhankelijk van het thema en de grootte van het scherm.

### Wat neem ik mee?

Voor mijn eigen digital garden wil ik ook gebruikmaken van light en dark mode. Daarnaast vind ik custom properties handig, omdat ik hiermee makkelijk kleuren op meerdere plekken tegelijk kan aanpassen.

## Maandag 16 november | Sprintplanning & Check-out

### Sprintplanning

Vandaag zijn we begonnen met Sprint 1: Digital Garden. Ik heb een projectbord aangemaakt in GitHub met de kolommen Todo, In Progress en Done. Hierin heb ik de zelfstudieopdrachten gezet, zodat ik overzicht kan houden over wat ik nog moet doen.

<img src="readme-images/image.png" alt="ToDo list" width="400">

### Check-out

**1. Wat is een digital garden en waarom is dit anders dan een reguliere website?**

Een digital garden is een persoonlijke digitale plek waarin je jouw interesses, ideeën en kennis kunt verzamelen en delen. Het verschil met een reguliere website is dat een digital garden steeds kan blijven groeien en veranderen. Bezoekers kunnen ook zelf bepalen wat ze willen ontdekken.

**2. Wat maakt een website webby en welke websites inspireren jou het meest?**

Een website is webby als deze fluïde, interactief, toegankelijk, volwassen, expressief en verrassend is. Tamanotchi.world vond ik interessant vanwege de speelse en interactieve manier waarop je de website kunt ervaren.

**3. Waar wil jij mee aan de slag bij het maken van jouw eigen digital garden?**

Ik wil graag experimenteren met interactieve elementen. Ik weet nog niet precies waarover ik mijn digital garden wil maken. Ik heb drie verschillende ideeën:

- **Gaudí:** Een website gebaseerd op Casa Batlló, waarbij je de lamellen van de ramen kunt openen en op verschillende ramen kunt klikken om weetjes over Barcelona te ontdekken.
- **Astronomie:** Een space thema garden waarin je verschillende planeten en weetjes over het heelal kunt ontdekken.
- **Persoonlijk journal/archive:** Een digitale verzameling van dingen die mij mij maken, zoals mijn interesses, hobby's en persoonlijke ontdekkingen.

Omdat ik nog twijfelde, heb ik ervoor gekozen om voor nu Gaudí en zijn architectuur verder te onderzoeken.

## 9 november | Kick-off Check-out

**1. Wat is een source hosting platform en welke heb ik gekozen?**
Een source hosting platform is een plek waar je de bestanden en code van je website online kunt opslaan. Hierdoor kun je je website ook online zetten. Voor dit vak gebruiken we GitHub. Ik heb een fork gemaakt van de model repository. Dit betekent dat ik een eigen kopie heb gemaakt waarin ik zelf dingen kan aanpassen zonder het origineel te veranderen.

**2. Welke domeinnaam heb ik gekozen en hoe heb ik deze gekoppeld?**
Ik heb mijn digital garden de naam DigitalGardenCeylin gegeven. Mijn gebruikersnaam op GitHub en TransIP is ceylinkaya. Ik heb geprobeerd mijn domeinnaam via TransIP te koppelen aan GitHub Pages. Hiervoor moest ik een aantal instellingen aanpassen bij TransIP en mijn domeinnaam invullen bij GitHub. Helaas lukte het koppelen nog niet, omdat ik steeds een foutmelding kreeg bij GitHub.

**3. Hoe kan ik aanpassingen maken aan mijn pagina en deze publiceren?**
Ik kan mijn website aanpassen door de bestanden te openen in VSCodium. Als ik klaar ben, sla ik mijn aanpassingen op (Command + S) en zet ik ze via GitHub online. Via GitHub Pages worden de veranderingen dan zichtbaar op mijn website.
