## De test zelf
Ik heb een lighthouse test gedaan op de site van mijn middelbare school. Wat mij opviel na het uitvoeren van de test was dat de site erg laag scoorde op het gebied van toegankelijkheid. Ik ging kijken waarom dit getal maar 59 was en na wat onderzoek begreep ik waar de lage score vandaan kwam.

Via Google chrome kan je een extensie toevoegen waardoor je elke site kan testen op toegankelijkheid. Dit is belangrijk doordat je inzicht krijgt op welk gebied qua code of op visueel gebied nog niet genoeg toegankelijk is. Iedereen zou zich moeten kunnen navigeren op jouw site. Om de extensie te gebruiken of in werking te stellen moet je nog een paar stappen verrichten. Als je namelijk alleen informatie wil over de toegankelijkheid, is het misschien een idee om andere functies uit te zetten. Op deze manier hoef je minder te scrollen en ben je meer gefocust op wat je echt wil weten. 

<img width="850" alt="image" src="https://github.com/user-attachments/assets/f254bd01-b5cc-4221-89b3-dbebecea0f9f">
<img width="400" alt="image" src="https://github.com/user-attachments/assets/c019af44-2cc5-4316-b391-df1a66c71ad2">

## Wat gaat er fout?
Er zijn een aantal dingen die niet helemaal kloppen. 

- Contrast tussen achtergrond- en voorgrondkleuren

De kleuren hebben niet genoeg contrast, waardoor de tekst moeilijk leesbaar is voor mensen met visuele beperkingen. Het is belangrijk om kleuren te kiezen die voldoen aan de aanbevolen contrastverhouding.

- [tabindex] waarde groter dan 0

Sommige elementen hebben een tabindex waarde groter dan 0, wat de tabvolgorde kan verstoren. Gebruik tabindex="0" om de natuurlijke volgorde aan te houden.

- Opeenvolgende koptekst-elementen

De koppen zijn niet in de juiste volgorde geplaatst. Zorg ervoor dat ```<h1>``` gevolgd wordt door ```<h2>```, en zo verder, om de hiërarchie van de inhoud duidelijk te maken.

- Grootte en ruimte tussen elementen

Sommige elementen waar je op kan klikken zijn te klein of staan te dicht bij elkaar, wat het moeilijk maakt om ze aan te tikken. Zorg ervoor dat ze minstens 44x44 pixels groot zijn en voldoende padding hebben.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/6096eecb-c1fd-46a4-ad0c-ac3fadbd1e84">

<img width="300" alt="image" src="https://github.com/user-attachments/assets/77f5d31a-3166-4d7e-a7d8-477f82be2bbd">

<img width="504" alt="image" src="https://github.com/user-attachments/assets/21b47abb-7fc1-48ef-90e9-96ad3f427b1e">

<img width="535" alt="image" src="https://github.com/user-attachments/assets/faeefe02-83b4-470e-87a5-a3959917b423">





