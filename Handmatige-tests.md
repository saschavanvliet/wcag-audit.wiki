# Handmatige testen
Handmatige testen zijn essentieel bij het waarborgen van de toegankelijkheid en bruikbaarheid van een website. Hoewel geautomatiseerde tools een deel van de problemen kunnen opsporen, kunnen ze niet alles detecteren. Daarom zal ik op deze pagina uitleggen hoe ik de site van mijn basisschool (zaanlands.nl) controleer op testen die een computer wellicht minder goed kan uitvoeren.

## Keyboard navigatie test
Tijdens het tabben vielen mij een paar dingen op. Allereerst was het mij telkens niet duidelijk waar ik mij precies bevond op de site. Er kwam geen kleurtje of lijn om een indicatie te geven van waar je was gebleven. Alleen onderin het scherm stond een klein zinnetje waaruit je het kon opmaken. Ik vind dit zeer problematisch, want als je bijvoorbeeld slechtziend bent is dit helemaal niet toegankelijk. Je moet heel erg je best doen om te zien wat je aan het doen bent en waar je op wil gaan klikken. Daarnaast viel het me op dat sommige links niet goed gedefinieerd waren. Zoals de svg van Instagram; Je ziet alleen een vage linknaam waaruit niet echt duidelijk wordt dat het gaat om de Instagram-link van de school. Daarnaast is het irritant voor mensen die bijvoorbeeld een screenreader gebruiken, omdat de hele link inclusief cijfers en letters zal worden voorgelezen. Ten slotte viel het mij op dat sommige namen die gegeven zijn aan bijvoorbeeld een knop helemaal niet overeenkomen met de naam die gegeven is bij de tabfunctie. Zo staat er "onze historie" in plaats van "160 jaar". Zo krijgt iemand verkeerd informatie binnen. Wel heb ik het idee dat de volgorde van de links en knoppen goed chronologisch is in de natuurlijke volgorde van de website. Dit geldt ook als je tab shift gebruikt en dus achteruit gaat tabben.

Oplossing: Voeg een duidelijke focusstijl toe aan de interactieve elementen. Gebruik bijvoorbeeld CSS om een rand toe te voegen wanneer een element in focus is.

```html
a:focus, button:focus, input:focus {
    outline: 2px solid #red; 
    outline-offset: 4px;
```
Nog een oplossing: Zorg ervoor dat links beschrijvende en duidelijke teksten hebben. Gebruik bij SVG-afbeeldingen voor pictogrammen een duidelijke aria-label. Zorg er ook voor dat de toegankelijke naam (bijvoorbeeld met aria-label) overeenkomt met de visuele tekst. 

## Screen reader test 
De screen reader test scoorde wat mij betreft een onvoldoende. Misschien kwam het door de voice-over die ik gebruikte op mijn laptop (ingebouwd), maar sommige nederlandse woorden werden door de Engelse voice-over stem uitgesproken en sommigen door de Nederlandse stem. Dit maakte dat bepaalde woorden volstrekt onduidelijk waren. Het was niet te horen wat er nou gezegd werd. Daarnaast mistte er bij veel componenten; zoals bij de kleine pictogrammen bovenin de website; een goede beschrijving/benaming. Nu werd er gewoon gezegd: ongelabelde afbeelding. Als jij niet kan zien heb jij hier uiteraard niks aan.

Oplossing: Zorg ervoor dat de taal van de website goed is ingesteld in de HTML-tag en gebruik lang-attributen voor tekstfragmenten in een andere taal.

```html
<p lang="en">This text is in English.</p>
```

## Interactive elements test 
Deze site scoort slecht op het gebied van de keyboard navigatie test. Je kan dus niet makkelijk met het tabben een knop aanklikken en er wordt niet duidelijk weergegeven dat je je op de link bevindt. De zogeheten 'focusring' is nergens te bekennen. De knoppen hebben onduidelijke beschrijvingen. Kijk maar bijvoorbeeld bij Youtube en Instagram. Daar komt gewoon de volledige naam van de link te staan en dit is niet toegankelijk, want het zorg voor meer verwarring. 

Oplossing: Voeg een duidelijke visuele indicatie toe voor de focusring, zoals eerder beschreven, gebruik beschrijvende teksten en voeg aria-labels toe om knoppen en links begrijpelijker te maken.

## Headings and landmarks 
Het valt mij op dat er wel gebruik wordt gemaakt van aria-labels, zoals header en footer, maar ik kan nergens een main of een aside of iets vinden. Er staan namelijk alleen grote stukjes section in beeld die niet eens een goede en duidelijke benaming hebben als je kijkt in de chrome DevTools. Dit is wederom frustrerend voor mensen die een screenreader gebruiken bijvoorbeeld. 

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/56f3abbc-2ca5-4676-bd48-c6aa7acc21d8">

Wat mij verder opvalt is dat ik niet een duidelijke chronologische volgorde zie als het gaat om hierarchische elementen van de koppen. Alles zit verstopt in divs en dit is niet alleen rommelig in code, maar ook onhandig voor een gebruiker van de site.

<img width="524" alt="image" src="https://github.com/user-attachments/assets/3ec2861f-3e10-41c5-8670-74110cc341b7">

Oplossing: Gebruik de juiste HTML-structuur voor koppen (```<h1>, <h2>```, enz.) en secties (```<main>, <aside>, <header>, <footer>```).

## W3 html validator
Er waren een paar errors te vinden in de html aan de hand van de w3 html validator. Zo mag je geen 'alt' gebruiken voor een form. Dit kan je namelijk alleen gebruiken voor afbeeldingen. Wat je wel kan gebruiken is een 'aria-label' of een ```<label>```.

<img width="1376" alt="image" src="https://github.com/user-attachments/assets/99f60ade-eee0-46ff-8516-94b17ae272a6">