Welcome to the wcag-audit wiki!
<img width="586" alt="Scherm­afbeelding 2024-10-15 om 22 54 08" src="https://github.com/user-attachments/assets/8f382437-f0ae-4e60-bc2a-5262439e7afc">

Ik heb een lighthouse test gedaan op de website van mijn [voetbalvereniging](https://www.svparkhout.nl/)

Uit het report is gebleken dat de website een toegankelijkheid score heeft gekregen van 85. 

_**De lighthouse test heeft de volgende problemen ondervonden: **_

 - Afbeeldingselementen hebben geen [alt]-kenmerken

 1. Dit betekent: De computer weet niet wat er op een plaatje staat. Er moet een beschrijving bij het plaatje komen zodat mensen die het niet kunnen zien, weten wat er is afgebeeld. 

Oplossing: Voeg altijd een beschrijvende alt-tekst toe aan het :<img>-element:.
Voorbeeld in code: :<img src="afbeelding.jpg" alt="Beschrijving van de afbeelding">:


 - Links hebben geen herkenbare naam

 2. Dit betekent: Sommige knoppen of links op de pagina vertellen niet duidelijk wat ze doen. Het is alsof je op een knop klikt zonder te weten waar die je naartoe brengt.

Oplossing: Geef links beschrijvende tekst, zodat gebruikers weten waar de link naartoe gaat zonder te klikken.
Voorbeeld in code: :<a href="pagina.html">Lees meer over ons product</a>:


 - De contrastverhouding van achtergrond- en voorgrondkleuren is niet voldoende

 3. Dit betekent: De kleuren van de tekst en de achtergrond zijn te veel hetzelfde. Het is net als gele letters op een witte achtergrond: je kunt het moeilijk lezen.

Oplossing: Zorg ervoor dat de contrastverhouding tussen de tekstkleur en de achtergrondkleur voldoende is. 
Voorbeeld in code: body {
           color: #000000; /* Zwart */
           background-color: #ffffff; /* Wit */


 - Kopelementen worden niet weergegeven in aflopende volgorde

 4. Dit betekent: De titels op de pagina zijn niet netjes in volgorde, zoals hoofdstukken in een boek. Het moet bijvoorbeeld eerst een grote titel zijn (zoals "Hoofdstuk 1") en daarna kleinere kopjes (zoals "Paragraaf 1.1"), maar dat is hier niet goed gedaan.

Oplossing: Zorg ervoor dat de headers in de juiste volgorde worden gebruikt. Begin met <h1> voor de hoofdtitel, gevolgd door <h2> voor subkoppen, en zo verder.
Voorbeeld in code: <h1>Hoofdtitel</h1>
                   <h2>Subkop</h2>
                   <h3>Kleine subkop</h3>


_**Dit zijn de geslaagde controles van de lighthouse test:**_

 - [aria-*]-kenmerken komen overeen met hun rollen

 1. Dit betekent: De speciale woorden die we gebruiken om de computer te vertellen hoe onderdelen van de website werken, zijn goed gebruikt.

 
- [aria-hidden="true"] is niet aanwezig in het document <body>

 2. Dit betekent: Er zijn geen verstopte dingen op de pagina die de computer zou kunnen verwarren. Alles wat er is, is zichtbaar of goed gemarkeerd.


 - [role]-elementen bevatten alle vereiste [aria-*]-kenmerken

 3. Dit betekent: De speciale woorden voor knoppen, afbeeldingen en andere dingen op de pagina hebben alle informatie die ze nodig hebben om goed te werken.

 
- [aria-*]-kenmerken bevatten geldige waarden

 4. Dit betekent: De extra woorden die de computer helpen begrijpen hoe dingen werken, zijn correct geschreven.


 - [aria-*]-kenmerken zijn geldig en niet verkeerd gespeld

 5. Dit betekent: Er zijn geen spelfouten in de woorden die de computer helpen begrijpen wat er op de pagina gebeurt.

 
- Knoppen hebben een toegankelijke naam

 6. Dit betekent: Alle knoppen hebben een duidelijke naam zodat iedereen weet wat ze doen, zelfs mensen die de pagina niet kunnen zien.

 
- [user-scalable="no"] wordt niet gebruikt in het <meta name="viewport">-element en het [maximum-scale]-kenmerk is niet minder dan 5

 7. Dit betekent: De pagina staat mensen toe om in te zoomen zodat ze alles beter kunnen lezen, en dit werkt goed.

 
- ARIA attributes are used as specified for the element's role

 8. Dit betekent: De extra woorden die helpen uitleggen wat elk onderdeel op de pagina doet, worden correct gebruikt zoals het hoort.

 
- Elements use only permitted ARIA attributes

 9. Dit betekent: Alleen de juiste en toegestane speciale woorden zijn gebruikt om de onderdelen van de pagina te beschrijven.


 - [role]-waarden zijn geldig

 10. Dit betekent: De rollen (zoals knoppen of links) zijn correct en geven duidelijk aan wat ze zijn.


 - Document bevat een <title>-element

 11. Dit betekent: De pagina heeft een naam bovenaan, net zoals een boek een titel heeft, zodat je weet waar het over gaat.

 
- <frame>- of <iframe>-elementen hebben een titel

 12. Dit betekent: Elke "venster" zoals een video of een ander deel van een website heeft een naam, zodat mensen weten wat erin staat.


 - <html>-element bevat een [lang]-kenmerk

 13. Dit betekent: De computer weet in welke taal de website is, bijvoorbeeld Nederlands of Engels.

 
- <html>-element bevat een geldige waarde voor het [lang]-kenmerk

 14. Dit betekent: De taal die is opgegeven zoals Nederlands of Engels is goed aangegeven en niet fout geschreven.


 - Lijsten bevatten alleen <li>-elementen en elementen voor scriptondersteuning (<script> en <template>).

 15. Dit betekent: Lijsten op de pagina zijn netjes en bevatten alleen lijstitems, net zoals een boodschappenlijstje alleen boodschappen bevat.


 - Lijstitems (<li>) zijn geplaatst tussen bovenliggende <ul>-, <ol>- of <menu>-elementen

 16. Dit betekent: De lijstitems zijn goed genest, dus ze staan netjes in hun lijstje zoals het hoort.

 
- Geen element dat een [tabindex]-waarde heeft die groter is dan 0

 17. Dit betekent: Als je door de website navigeert met je toetsenbord, gaat alles in de juiste volgorde zonder gekke sprongen te maken.


 - Tikdoelen zijn groot genoeg en hebben voldoende lege ruimte

 18. Dit betekent: Knoppen en andere dingen die je kunt aanraken of klikken zijn groot genoeg, zodat mensen er makkelijk op kunnen drukken zonder per ongeluk iets anders te raken.

 
- Cellen in een <table>-element dat het [headers]-kenmerk gebruikt, verwijzen naar tabelcellen in dezelfde tabel

 19. Dit betekent: Tabellen op de pagina zijn netjes en duidelijk, zodat het voor iedereen begrijpelijk is welke informatie bij welke kolom hoort.

 
- De waarden die aan role="" zijn toegewezen, zijn geldige ARIA-rollen

 20. Dit betekent: De rollen die aan dingen zijn toegewezen zoals knoppen of links zijn correct en gelden echt.

 
- Deprecated ARIA roles were not used

 21. Dit betekent: Er zijn geen verouderde rollen gebruikt die de computer kunnen verwarren.

 
- Afbeeldingselementen hebben geen [alt]-kenmerken die overbodige tekst bevatten

 22. Dit betekent: De beschrijvingen van de plaatjes zijn kort en duidelijk, zonder onnodige woorden.

 
- Tabellen hebben verschillende content in het summary-kenmerk en <caption>

 23. Dit betekent: Als er een tabel is, heeft die zowel een samenvatting als een titel die verschillend zijn, zodat het duidelijk is waar de tabel over gaat.
