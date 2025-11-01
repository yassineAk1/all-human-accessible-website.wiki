## Lighthouse Accessibility test   
Ik heb een Lighthouse Accessibility test uitgevoerd op de website.
De score was 98/100, wat laat zien dat de site over het algemeen goed toegankelijk is.
Hieronder staan de resultaten, de uitleg van het enige probleem dat werd gevonden, en wat goed ging volgens de test.
<img width="1304" height="898" alt="image" src="https://github.com/user-attachments/assets/b82f7e99-50d6-42d5-b0d6-c281bfd0a454" />   
Lighthouse gaf één waarschuwing:
“Kopelementen worden niet weergegeven in aflopende volgorde.”   
Dat betekent dat de koppen (zoals ```<h1>```, ```<h2>```, ```<h3>```) niet netjes op volgorde staan.
Screenreaders gebruiken deze structuur om te begrijpen hoe een pagina is opgebouwd.
Als je een niveau overslaat bijvoorbeeld direct van ```<h1>``` naar ```<h3>``` dan raakt de logica verloren.

In mijn geval ging het om de kop “Gifts”, die als ```<h3>``` stond zonder dat er een ```<h2>``` boven zat.

Oplossing in de code, een h2 boven toegevoegd:

```<h2>Get gift inspiration in your inbox!</h2>```

geslaagde tests in eigen woorden:

Alle knoppen hebben namen of labels, zodat screenreaders weten waar ze voor zijn.

Alle afbeeldingen hebben alt-teksten, dus gebruikers weten wat er wordt getoond.

Het kleurcontrast is sterk genoeg, waardoor tekst goed leesbaar is.

Het document heeft een titel, wat helpt bij oriëntatie in het browsertabblad.

De taal van de pagina is ingesteld met lang="en", zodat screenreaders de juiste uitspraak gebruiken.

Formuliervelden hebben labels, dus ook met een screenreader is duidelijk wat je moet invullen.

Links zijn duidelijk benoemd, er staan geen lege of onduidelijke links.

Lijsten zijn netjes opgebouwd, alle ```<li>```-elementen staan in een ```<ul> of <ol>```.

De knoppen en links zijn groot genoeg om makkelijk aan te klikken of aan te raken.

Er is een ‘skip to content’-link, zodat je snel naar de hoofdinhoud kunt springen met het toetsenbord.

Alt-teksten zijn niet te lang of onnodig uitgebreid, ze zeggen gewoon wat nodig is.

Er zijn geen verkeerde of ongeldige ARIA-attributen, alles is goed toegepast.

Gebruikers kunnen zelf inzoomen op de pagina, er is geen beperking in de schaal ingesteld.

## Handmatige tests   

## keyboard test  
bij de eerste tab kom je terecht bij een skip link links bove in de pagina, hiermee kan je naar de main content skippen op de pagina, wat hier naar de gifts verwijst 
<img width="335" height="307" alt="image" src="https://github.com/user-attachments/assets/9bb22b05-96b5-4937-ab23-93bbe4059167" />

Wanneer een gift-item in focus komt, verschijnt er een dunne zwarte border rondom het element.   
<img width="1855" height="678" alt="image" src="https://github.com/user-attachments/assets/177dc609-8365-48bd-8066-87c3caa5b249" />

De iconen in de navigatiebalk krijgen dezelfde duidelijke focusstijl met een zwarte rand, waardoor ook daar goed te zien is welk element actief is.   
<img width="482" height="193" alt="image" src="https://github.com/user-attachments/assets/78bcbb6c-07c5-43c2-8cd3-c52b3626c99c" />
<img width="462" height="159" alt="image" src="https://github.com/user-attachments/assets/329aa7bf-7f61-4d44-8c74-4e5de6dacc0b" />

De zoekbalk verandert subtiel wanneer deze in focus komt.
Het verschil is klein vanwege de kleuren rondom de zoekbalk, maar bij de focusstate verschijnt er een witte laag tussen de zwarte rand en de kleurverloop-animatie.   
<img width="611" height="282" alt="image" src="https://github.com/user-attachments/assets/2dc02b61-2dcd-44a1-a912-06422eddbc70" />
<img width="621" height="115" alt="image" src="https://github.com/user-attachments/assets/68cafb71-fa55-4112-a38e-c777b5e73f28" />

de submit knop, hier gebeurd hetzelfde met de wit en zwarte border 
<img width="626" height="123" alt="image" src="https://github.com/user-attachments/assets/89448314-d758-4802-a722-3fad3b3ae03f" />   

het nieuwsbrief-formulier is goed toegankelijk.
Wanneer het invoerveld in focus komt, verschijnt er een zwarte rand om het witte veld, waardoor het meteen duidelijk is waar je aan het typen bent.   
<img width="964" height="102" alt="image" src="https://github.com/user-attachments/assets/4443fea0-abad-4625-af88-fd352ecc91c1" />   

de linkjes in de footer zijn ook goed zichtbaar door een zwarte border 
<img width="264" height="259" alt="image" src="https://github.com/user-attachments/assets/fc67d1ca-4185-4085-b2f8-8d7f4b5700ef" />




## screenreader test  
De website is getest met een screen reader en de bevindingen zijn vastgelegd.
Over het algemeen worden alle koppelingen goed benoemd.
De screen reader leest de linkteksten duidelijk voor, waardoor het voor gebruikers zonder visuele input goed te volgen is waar de links naartoe leiden.

Bij de gift listings worden soms ook de alt-teksten van iconen voorgelezen.
Dat komt doordat er afbeeldingen zijn gebruikt in plaats van echte buttons.
De screen reader ziet deze afbeeldingen als losse elementen en leest daarom de alt-tekst.   

Verder viel op dat sommige teksten dubbel worden voorgelezen, vooral bij het nieuwsbriefveld en de zoekbalk.
Waarschijnlijk komt dit doordat zowel het label als een placeholder wordt gelezen

https://github.com/user-attachments/assets/736fde87-01f7-4b49-9193-70c9c481a373


## interactive elements test   




https://github.com/user-attachments/assets/2ea12dcb-cb27-486b-8515-2696051e3ade





## headings and landmarks test
