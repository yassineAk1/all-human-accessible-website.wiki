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

Oplossing in de code:

```<h2>Gifts</h2>```