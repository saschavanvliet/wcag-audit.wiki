- Interactive controls are keyboard focusable

Controleer handmatig of alle aangepaste bedieningselementen via het toetsenbord kunnen worden gefocust en een focusindicator worden weergegeven. De volgorde waarin de elementen worden gefocust, moet erop gericht zijn de DOM-volgorde te volgen. Als u niet zeker weet welke elementen aandacht moeten krijgen, bekijk dan [de focusmodule](https://web.dev/learn/accessibility/focus?hl=nl) in de [cursus Learn Accessibility](https://web.dev/learn/accessibility?hl=nl) die beschikbaar is op web.dev.

Om te testen of het aangepaste besturingselement focusbaar is en een focusindicator weergeeft, bladert u eerst door uw site. Gebruik TAB (of SHIFT + TAB ) om tussen de bedieningselementen te bewegen, en gebruik de pijltoetsen en ENTER en SPACE om hun waarden te manipuleren (zie ook [Basisprincipes van toetsenbordtoegang](https://web.dev/articles/keyboard-access?hl=nl) ):


- Interactive elements indicate their purpose and state
Interactieve elementen geven hun doel en staat aan 

bookmark_border
Interactieve elementen, zoals links en knoppen, moeten hun status aangeven en te onderscheiden zijn van niet-interactieve elementen. Om te controleren of interactieve elementen hun doel en status aangeven, gebruikt u zowel een visuele test als een schermlezertest.

Hoe u de visuele focus handmatig kunt testen
Als u de visuele focus handmatig wilt testen, TAB door uw pagina.

Kunt u met de tab naar elk interactief element gaan?
Wanneer u bij een interactief element komt, is er dan een visuele aanwijzing dat gebruikers ermee kunnen communiceren?
Verandert elk interactief element van uiterlijk wanneer u het selecteert?
Er zijn veel manieren om de focusindicatoren voor elk interactief element vorm te geven. Eén zekere manier is om :focus te gebruiken. Met de pseudo-klasse :focus kunt u een uniforme stijl op een element toepassen. Die stijl wordt elke keer toegepast wanneer het element wordt gefocust, ongeacht het invoerapparaat of de methode die wordt gebruikt om het te focusseren.

Lees meer in [Stijlfocus](https://web.dev/articles/style-focus?hl=nl) .

Handmatig testen met een schermlezer
Gebruik een schermlezer om door uw pagina te navigeren en controleer of de schermlezer de naam van elk interactief besturingselement, de rol van dat besturingselement en de huidige interactieve status kan aankondigen. Als de rol van een element onduidelijk is en de status van het element onduidelijk is, moet u mogelijk de juiste ARIA-rollen toevoegen. Meer informatie vindt u in [Aangepaste besturingselementen hebben ARIA-rollen](https://developer.chrome.com/docs/lighthouse/accessibility/custom-control-roles?hl=nl) .

Het is ook belangrijk om goed te letten op de manier waarop interactieve elementen worden gelabeld. Gebruikers van schermlezers en andere ondersteunende technologieën vertrouwen op labels om de context van dat element te begrijpen. Vage labels komen vaak voor en zijn niet nuttig bij het navigeren door de inhoud. Leer hoe u [labels en tekstalternatieven](https://web.dev/articles/labels-and-text-alternatives?hl=nl) kunt verbeteren.

Waarom dit ertoe doet
Door visuele hints te geven over wat een besturingselement zal doen, kunnen mensen uw site bedienen en navigeren. Deze hints worden 'affordances' genoemd. Door betaalbare prijzen te bieden, kunnen mensen uw site op een breed scala aan apparaten gebruiken.

- The page has a logical tab order
De pagina heeft een logische tabvolgorde 

bookmark_border
Veel verschillende gebruikers vertrouwen op het toetsenbord om door toepassingen te navigeren, van gebruikers met tijdelijke en permanente motorische beperkingen tot gebruikers die sneltoetsen gebruiken om efficiënter en productiever te zijn. Een logische tabvolgorde is een belangrijk onderdeel van een soepele toetsenbordnavigatie.

Handmatig testen
Als u wilt controleren of de tabvolgorde van uw toepassing logisch is, bladert u door uw pagina. De volgorde waarin de elementen worden gefocust, moet erop gericht zijn de DOM-volgorde te volgen. Over het algemeen moet de focus de leesvolgorde volgen, van links naar rechts, van boven naar beneden op uw pagina.

Meer informatie vindt u in [Basisprincipes van toetsenbordtoegang](https://web.dev/articles/keyboard-access?hl=nl) .

Kunt u alle interactieve bedieningselementen op de pagina bereiken? Als dit niet het geval is, moet u mogelijk tabindex gebruiken om de focusbaarheid van deze besturingselementen te verbeteren. De algemene vuistregel is dat elk besturingselement waarmee een gebruiker kan communiceren of input kan geven, focusseerbaar moet zijn en een focusindicator moet weergeven. Als een toetsenbordgebruiker niet kan zien wat de focus is, heeft hij geen enkele mogelijkheid om met de pagina te communiceren.

- Visual order on the page follows DOM order
De visuele volgorde op de pagina volgt de DOM-volgorde 

bookmark_border
Het implementeren van een logische tabvolgorde is een belangrijk onderdeel van het bieden van een soepele toetsenbordnavigatie aan uw gebruikers. Schermlezers en andere ondersteunende technologieën navigeren door de pagina in DOM-volgorde. De informatiestroom moet zinvol zijn.

Handmatig testen
Om te controleren of de tabvolgorde van uw toepassing logisch is, bladert u door uw pagina. Over het algemeen moet de focus de leesvolgorde volgen, van links naar rechts, van boven naar beneden op uw pagina.

Er zijn twee belangrijke ideeën waarmee u rekening moet houden bij het beoordelen van uw tabbladvolgorde:

Zijn de elementen in de DOM in een logische volgorde gerangschikt?
Wordt de inhoud buiten het scherm correct verborgen voor navigatie?
Let op eventuele sprongen in de navigatie die schokkend lijken. Let ook op eventuele sprongen buiten het scherm, waarbij tabben u naar inhoud brengt die niet bedoeld is om zichtbaar te zijn.

Meer informatie vindt u in [Basisprincipes van toetsenbordtoegang](https://web.dev/articles/keyboard-access?hl=nl) .

- User focus is not accidentally trapped in a region
De focus van de gebruiker komt niet per ongeluk vast te zitten in een regio 

bookmark_border
De toetsenbordfocus mag nooit worden vergrendeld of vastgezet op een bepaald pagina-element. Gebruikers moeten alleen met het toetsenbord van en naar alle pagina-elementen kunnen navigeren.

Handmatig testen
Om te testen of uw gebruikers niet per ongeluk hun aandacht kunnen vasthouden, navigeert u naar en van alle pagina-elementen met alleen het toetsenbord. Gebruik TAB om "vooruit" te navigeren en SHIFT + TAB om "achteruit" te navigeren.

Als u niet alle pagina-elementen met succes kunt doorlopen, bent u niet geslaagd voor de test. Let bij het testen vooral op autocomplete-widgets, waarbij de toetsenbordfocus vastloopt.

- The user's focus is directed to new content added to the page
De focus van de gebruiker wordt gericht op nieuwe inhoud die aan de pagina wordt toegevoegd 

bookmark_border
Telkens wanneer er nieuwe inhoud aan een pagina wordt toegevoegd, moet u ervoor zorgen dat de aandacht van de gebruiker op die inhoud wordt gericht, zodat hij of zij daar actie op kan ondernemen.

Handmatig testen
Apps met één pagina zijn belangrijk om te testen, vooral als het gaat om het beheren van de focus van een gebruiker op nieuwe inhoud.

Normaal gesproken zal het klikken op een link in een app met één pagina geen harde vernieuwing veroorzaken. In plaats daarvan haalt een routewijziging nieuwe gegevens op voor het <main> inhoudsgebied.

Voor ziende gebruikers werkt dit prima. Maar gebruikers die navigeren met een schermlezer of andere ondersteunende technologie weten mogelijk niet dat de nieuwe inhoud aan de pagina is toegevoegd. Er zijn geen aanwijzingen dat ze terug moeten navigeren naar het <main> -gebied.

Wanneer dit gebeurt, wilt u de focus van de gebruiker beheren om de waargenomen context van de gebruiker synchroon te houden met de visuele inhoud van de site.

- HTML5 landmark elements are used to improve navigation
HTML5-oriëntatiepuntelementen worden gebruikt om de navigatie te verbeteren 

bookmark_border
HTML5-elementen zoals main , nav en aside fungeren als oriëntatiepunten of speciale gebieden op de pagina waar schermlezers en andere ondersteunende technologieën naartoe kunnen springen. Door oriëntatiepuntelementen te gebruiken, kunt u de navigatie-ervaring op uw site voor gebruikers van ondersteunende technologie aanzienlijk verbeteren. Lees meer in [HTML 5 en ARIA Landmarks](https://dequeuniversity.com/rules/axe/4.4/landmark-one-main) van Deque University.

Hoe u oriëntatiepunten handmatig kunt controleren
Gebruik [de lijst met oriëntatiepunten van het W3C](https://www.w3.org/WAI/ARIA/apg/example-index/landmarks/HTML5.html) om te controleren of elk hoofdgedeelte van uw pagina een oriëntatiepuntelement bevat. Bijvoorbeeld:

- Offscreen content is hidden from assistive technology
Inhoud buiten het scherm is verborgen voor ondersteunende technologie 

bookmark_border
Zorg ervoor dat alleen relevante delen van de pagina worden blootgesteld aan schermlezers en andere ondersteunende technologieën. Inhoud die zich buiten het scherm bevindt of alleen maar presentatief is, moet bijvoorbeeld worden verborgen voor ondersteunende technologieën.

Handmatig testen
Om te controleren of inhoud buiten het scherm verborgen is, moet u die inhoud handmatig testen met een schermlezer. - Voor Mac-gebruikers: bekijk [deze video over het gebruik van VoiceOver](https://www.youtube.com/watch?v=5R-6WvAihms&%3Blist=PLNYkxOF6rcICWx0C9LVWWVqvHlYJyqw7g&%3Bindex=6&hl=nl) . - Voor pc-gebruikers: bekijk [deze video over het gebruik van NVDA](https://www.youtube.com/watch?v=Jao3s_CwdRU&%3Blist=PLNYkxOF6rcICWx0C9LVWWVqvHlYJyqw7g&%3Bindex=4&hl=nl) . - Voor Chromebooks-gebruikers: bekijk [ChromeVox, de ingebouwde schermlezer](https://support.google.com/chromebook/answer/7031755?hl=nl) .

Gebruik de TAB toets om door uw pagina te bladeren. De schermlezer mag geen verborgen inhoud aankondigen.

- Custom controls have associated labels
Aangepaste besturingselementen hebben bijbehorende labels 

bookmark_border
Aangepaste interactieve bedieningselementen moeten focusseerbaar zijn. Als u JavaScript gebruikt om van een <div > een fraaie vervolgkeuzelijst te maken, wordt deze niet automatisch in de tabvolgorde ingevoegd. U moet handmatig controleren of alle aangepaste bedieningselementen via het toetsenbord kunnen worden gefocust. Zie ook [Basisprincipes van toetsenbordtoegang](https://web.dev/articles/keyboard-access?hl=nl) .

Handmatig testen
Om te testen of het aangepaste besturingselement focusbaar is, drukt u op de TAB -toets om door de site te navigeren:


Kunt u alle interactieve bedieningselementen op de pagina bereiken? Als dat niet het geval is, moet u mogelijk tabindex gebruiken om de focusbaarheid van deze besturingselementen te verbeteren. Zie ook [Focus regelen met tabindex](https://web.dev/articles/control-focus-with-tabindex?hl=nl) .

- Custom controls have ARIA roles
Aangepaste besturingselementen hebben ARIA-rollen 

bookmark_border
Controleer of alle aangepaste besturingselementen de juiste role hebben en eventuele vereiste ARIA-attributen die hun eigenschappen en status verlenen. Een aangepast selectievakje heeft bijvoorbeeld een role="checkbox" en aria-checked="true|false" nodig om de status correct weer te geven. Zie de [Inleiding tot ARIA](https://web.dev/articles/semantics-aria?hl=nl) voor een algemeen overzicht van hoe ARIA ontbrekende semantiek voor aangepaste besturingselementen kan bieden.

Handmatig testen
Om te controleren of alle aangepaste interactieve besturingselementen de juiste ARIA-rollen hebben, test u de pagina met behulp van het [toegankelijkheidspaneel van Chrome DevTools](https://developer.chrome.com/docs/devtools/accessibility/reference?hl=nl#pane) of een schermlezer. [JAWS](https://www.freedomscientific.com/products/software/jaws/) en [NVDA](https://www.nvaccess.org/) zijn twee van de populairste schermlezers voor Windows. [VoiceOver](https://www.apple.com/accessibility/mac/vision/) is de schermlezer die in MacOS is ingebouwd.

Met behulp van CSS is het mogelijk om de <div> - en <button> -elementen zo op te maken dat ze dezelfde visuele voordelen overbrengen, maar de twee ervaringen zijn heel verschillend bij gebruik van een schermlezer. Een <div> is slechts een algemeen groepselement, dus een schermlezer kondigt alleen de tekstinhoud van de <div> aan. De <button> wordt aangekondigd als een "knop", een veel sterker signaal voor de gebruiker dat het iets is waarmee hij kan communiceren. Zie ook [Semantiek en schermlezers](https://web.dev/articles/semantics-and-screen-readers?hl=nl) 