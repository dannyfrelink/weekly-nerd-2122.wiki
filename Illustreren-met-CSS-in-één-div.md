Bij het vak CSS to the Rescue heb ik veel ervaringen opgedaan als het gaat om CSS. Het was de bedoeling om een website te bouwen door alleen gebruik te maken van HTML en CSS. Er mocht hierbij dus geen gebruik gemaakt worden van Javascript. Ik wist niet zo goed wat ik hiervoor moest gaan doen tot dat ik iets voorbij zag komen wat mij erg interessant leek om te leren. Dit betreft het maken van illustraties.

De inspiratie begon allemaal bij het zien van de Weekly Nerd Alvaro Montoro. Van tevoren was ik al het één en ander over hem gaan opzoeken en kwam ik terecht op zijn Codepen waar veel inspirerend werk te vinden was. (Montoro, z.d.) Alvaro maakt prachtige illustraties van karakters, voorwerpen en zelfs spelletjes zijn niet te gek voor hem. Door het zien van al zijn werk, kwam ik erachter hoeveel er mogelijk is met alleen HTML en CSS. Dit doet mij ook inzien dat ik nog heel veel te leren heb, aangezien ik geen idee heb hoe ik dit zou moeten aanpakken. Ik besluit hier dus verder onderzoek naar te doen.

![Work of Alvaro Montoro](https://github.com/dannyfrelink/weekly-nerd-2122/blob/master/images/alvaro-montoro.png)

Na veel onderzoek te hebben gedaan over hoe het illustreren met CSS precies in zijn werk gaat, kwam ik nog iets interessants tegen. Het is namelijk mogelijk om van alles te illustreren door gebruik te maken van maar één `div`. (A Single Div, z.d.) Dit betekent dat je een gehele website zou kunnen creëren door alleen gebruik te maken van één HTML regel. Ik vond dit erg interessant om te zien en het inspireerde mij om dit ook zelf te gaan proberen.

![A Single Div](https://github.com/dannyfrelink/weekly-nerd-2122/blob/master/images/a-single-div.png)

Ik deed onderzoek naar hoe dit precies in zijn werk gaat en vroeg hulp aan mijn docenten. Uiteindelijk besloot ik om gewoon het één en ander is te gaan proberen en gaandeweg te kijken waar ik tegenaan zou lopen. Met een concept in gedachte was het tijd voor de code. Ik had bedacht om een Eiffeltoren te gaan maken en dit allemaal door één `div` te gebruiken. Ik splitste de toren op in kleinere stukken met behulp van `background-size` en zorgde dat deze allemaal de juiste positie hadden met `background-position`. Vervolgens kon ik met `background-image` aan ieder stukje een gradient meegeven om uiteindelijk tot de Eiffeltoren te komen. (GitHub, z.d.)

```css
/* Eiffel Tower */
body>div:nth-of-type(2) {
    position: relative;
    margin: var(--heightTowerTop) auto 0;
    height: 72vmin;
    width: 32vmin;
    background-image:
        radial-gradient(ellipse at 10% -200%, transparent 78%,  var(--backgroundDarkMode) 78%),
        radial-gradient(ellipse at 90% -200%, transparent 78%,  var(--backgroundDarkMode) 78%),
        radial-gradient(ellipse at -150% -800%, transparent 85%, var(--backgroundDarkMode) 80% 92%, transparent 92% 100%),
        radial-gradient(ellipse at 250% -800%, transparent 85%, var(--backgroundDarkMode) 80% 92%, transparent 92% 100%),
        linear-gradient(90deg, transparent 0% 6.5%, var(--backgroundDarkMode) 6.5% 93.5%, transparent 93.5% 100%),
        radial-gradient(circle at bottom, transparent 45%, var(--backgroundDarkMode) 45% 90%, transparent 90%);
    background-size: 50% 60%, 50% 60%, 50% 23%, 50% 23%, 100% 6%, 100% 13%;
    background-position: top left, top right, 0% 77.5%, 100% 77.5%, 0% 86.5%, bottom;
    background-repeat: no-repeat;
}
```

![Eiffeltoren](https://github.com/dannyfrelink/weekly-nerd-2122/blob/master/images/eiffel-tower.png)

## Bronnen:

* Montoro, A. (z.d.). Alvaro Montoro. Codepen. Geraadpleegd op 26 mei 2022, van https://codepen.io/alvaromontoro
* A Single Div. (z.d.). A Single Div. Geraadpleegd op 26 mei 2022, van https://a.singlediv.com/
* Fireworks. (z.d.). GitHub. Geraadpleegd op 26 mei 2022, van https://dannyfrelink.github.io/firework-show/