# Front-end
This wikipage contains the following chapters:
* [Progressive enhancement](#Progressive-enhancement)
* [Loops](#loops)
* [Higher-order functions](#Higher-order-functions)
* [Scope](#Scope)
* [Closure](#Closure)
* [Context](#Context)
* [Hoisting](#Hoisting)
* [Sources](#Sources)

## Progressive enhancement
Progressive Enhancement betekent dat je een website maakt die bruikbaar is op elke browser, hoe out-dated deze ook mag zijn. De belangrijkste gegevens moeten altijd zichtbaar zijn voor de gebruiker, ook zonder Javascript en CSS. Je kan je pagina verbeteren, maar moet ervoor zorgen dat de belangrijkste functies nooit worden gelimiteerd. 
Een formulier zou bijvoorbeeld altijd in te vullen moeten zijn, maar zou door middel van Javascript en CSS een fijnere/leukere/betere/handigere user experience kunnen geven.

Om een website progressive enhanced te maken, moet je met een aantal dingen rekening houden: 

* Fonts. Voor het gebruik van fonts moet je altijd terugvallen op een basis font. Een font kan niet geinstalleerd zijn op iemand’s computer, en een web font kan niet laden, door een standaard lettertype als fall back te hebben, zorg je dat tekst altijd geladen kan worden. Deze standaarden zijn bijvoorbeeld: serif, sans serif, monospace etc. 
* Zorg ervoor dat de belangrijkste content in een normaal HTML bestand zit. Door HTML in een script te zetten, bestaat de kans dat dit niet (snel) laadt. Belangrijke content moet in een gewoon HTML bestand staan zodat dit bestand snel kan laden, zo heeft de gebruiker een betere experience. 
* Zorg ervoor dat er oplossingen zijn als de gebruiker geen javascript kan laden. Verberg je iets tot er een event plaats vind? Zorg ervoor dat het op een andere manier alsnog zichtbaar kan worden, meteen als het bestand laad. 
Om Progressive Enhancement toe te passen kan je het beste beginnen met een basis pagina maken. Waarin alles voorkomt dat noodzakelijk is voor jouw website. Zorg ervoor dat je zeker weet dat al deze dingen kunnen werken, zonder Javascript. Heb je dit alles goed kunnen verwerken? Dan kan je uitbreiden met speciale functies en mooie layouts. Zolang dit de basis maar niet door de war haalt.  

Voor mijn jobstory heb ik een chat gemaakt, die mensen helpt verzinnen waarover ze met de andere persoon zouden kunnen praten. Ik heb 10 onderwerpen toegevoegd. In een chat zonder Javascript krijgen ze deze 10 onderwerpen in een keer te zien als “een paar suggesties” om over te praten.

Om dit iets leuker te maken krijgen ze met behulp van Javascript maar een van deze suggesties te zien. Deze wordt willekeurig bepaald met een math.random.

Binnen een chat ontvangt een gebruiker natuurlijk ook berichten van anderen. Javascript maakt het mogelijk om deze berichten zonder de pagina te hoeven verversen binnen te kunnen halen, echter zal iemand die geen Javascript op zijn browser heeft zelf de pagina moeten verversen. Hiervan krijgt de gebruiker dan ook een melding te zien, zodat hij weet dat hij zelf af en toe zijn pagina kan verversen. Hierdoor blijft de chatfunctie bruikbaar zonder Javascript. 

Ook is het mogelijk voor de gebruiker om zijn bericht aan te passen. Met alleen html is dit zo ontworpen dat het bericht en het aanpassingsveld onder elkaar staan. De gebruiker kan dan meteen vanaf de chat het bericht aanpassen. Met behulp van Javascript wordt het aanpasveld verborgen onder een knop. De gebruiker krijgt het veld pas te zien als hij op deze knop drukt, dit bespaart in ruimte en ziet er prettiger uit. Echter is de functie in beide precies hetzelfde. 

[Terug naar boven](#Front-end)

## Loops
* While loop
Een while loop herhaalt een stuk code, tot er een eis is behaalt. Zo kun je bijvoorbeeld een stuk code 10 keer laten loopen.:

```
i = 0
while (i <10) {
  i ++
}
```

Zodra het “hoger” is als 10 stopt de loop omdat er een “false”statement uitkomt.

* Do-while loop
Hierbij wordt de code eerst gerunt waarna wordt gekeken of de “while” nog true is.

```
i = 0
Do{
  i ++
} while (i <10) 
```

Hierbij doet hij de loop een keer meer, omdat de while pas false wordt nadat de code was gerund. 
Do-while loop wordt altijd minstens een keer gerund, voor de eerste while

* For loop
In een for loop wordt een variable met conditie bepaalt. Hierna een statement en een i++ die telkens een bij de som optelt.
De forloop loopt het aantal keer dat in de tweede colomn wordt bepaald.

```
for (i = 0, i <10, i++){
  Console.log(i)
}
```

Hierbij zou de for loop oplopen tot getal 9 waarna deze stopt. 

* For-in loop
Met een for-in loop haal je de data uit een object. 

```
var student = { name:"Bill", age: 25, degree: "Masters" };
for (var item in student) {
  alert(student[item]); => 
  // "Bill", then 25, then "Masters
}
```

* Break statement
Als je een infinite (for) loop maakt, kan je deze stopzetten doormiddel van een break. De break zorgt ervoor dat de loop niet meer uitgevoerd word.

* Continue Statement
Al seen continue statement wordt aangeroepen, dan voert javascript niet de rest van de code in de loop uit maar begint hij opnieuw. Zo kun je bepaalde nummers overslaan.

[Terug naar boven](#Front-end)

## Higher-order functions
Een higher-order function is een functie die een andere functie aanroept. Hierdoor kan je bijvoorbeeld twee variabele, waarbij er een uit een andere functie komt, aan elkaar koppelen (+).

Ex: 

```
Let fullName = (firstName) => (lastName) => firstName + lastName
```

Higher-order functies houden de code netter omdat je minder snel dingen dubbel hoeft te typen. Je kan ook sneller gegevens uit grotere functies opvragen met behulp van higher-order functions.

[Terug naar boven](#Front-end)

## Scope
Javascript is opgedeeld in meerdere scopes, namelijk: Module scope, function scope, block scope, lexical scope en global scope. Een variabele leeft in zijn scope en is hierbuiten niet te bereiken. Als je dus een variabele aanmaakt binnen een functie, dan kan je deze niet aanroepen buiten deze functie om. Om dit wel te doen moet je de variabele boven de functie noteren.

* Global Scope
Alle variabelen die niet binnen functies, blocks of modules zitten, zitten in de global scope. Deze variabelen zijn overal aan te roepen. Een variabele binnen de global scope kan op twee manieren worden aangemaakt: 
Binnen het HTML bestand met: 

```
<script>
  let GLOBAL_DATA = { value : 1};
</script>
```

of in een js bestand met: 

```
window.GLOBAL_DATA = { value: 1 };
```
 
* Module scope
De module scope is wat voorheen de global scope was. Een module scope variabele is bereikbaar binnen het bestand waarin deze zit. De variabele moet los staan van functies om een module scope variabele te zijn. Alleen als een module wordt geëxporteerd kan een variabele ook bereikbaar zijn in een ander bestand.
Exporteren gaat op deze manier,
Bestand met desbetreffende variabele: 

```
export { nameVariable };
```

bestand dat desbetreffende variabele nodig heeft: 

```
import { nameVariable } from "./fileName"
```

* function scope
Variabelen die worden aangemaakt binnen een functie zitten in een functie scope. Buiten deze functie kunnen deze variabelen niet aangeroepen worden. 

* block scope
Als er {} om variabelen heen zit, dan zitten deze in een block scope, function scope is bijvoorbeeld ook een block scope. Maar een loop heeft ook een block scope, maar geen function scope.

* lexical scope
Een lexical scope houdt in dat een functie scope de module scope en global scope kan bereiken, omdat deze hierin verwerkt zit. 

* Scope chain
Om een variabele te zoeken, zal javascript van binnen naar buiten werken. Roep je bijvoorbeeld een variabele aan binnen een functie en staat deze in de module scope, dan zal javascript eerst kijken of de variabele in de functie scope zit, en pas als hij deze hier niet kan vinden, zal hij verder kijken in de module scope (en daarna in de globale scope).

Voorbeeld: 

```
const yesjs = document.getElementById("yesjs");

yesjs.classList.remove("nojs");


for (i = 0; i < 3; i++) {
  let x = i
  let editMsg = document.querySelector('#editButton' + x)

function showBox() {
  const clickEdit = document.getElementById('editMsg' + x)
  const saveMsg = document.getElementById('saveMsg' + x)
  const hideMsg = document.getElementById('theMsg' + x)
  const hideButton = document.getElementById('editButton' + x)
  clickEdit.classList.remove('hideEdit')
  saveMsg.classList.remove('hideEdit')
  hideMsg.classList.toggle('hideMsg')
  hideButton.classList.toggle('hideButton')
}
```

Const yesjs is hier de enige variabele die zich in de module scope bevindt. 
x en editMsg zitten in een block scope, maar geen functie scope. Buiten de {} kan je deze variabelen niet meer aanroepen. Binnen de block scope zit ook een functie scope, de variabelen die ik hierin aanmaak zijn alleen vanuit de functie scope aan te roepen, dus ook niet in de block scope waarin deze functie zich bevindt.
Vanuit de functie roep ik variabele x op. Javascript zal binnen de functie zoeken naar x, maar zal deze niet vinden. Vervolgens zal hij een scope omhoog gaan, naar de block scope. Hierin staat x wel vermeldt. Omdat de functie zich ook binnen deze block scope bevindt, zal de variabele x bruikbaar zijn. 

[Terug naar boven](#Front-end)

## Closure

Closure betekend dat een functie zich binnen een andere functie bevindt. De binnenste functie kan de buitenste functie scope bereiken en dus variabelen aanroepen die zich binnen deze functie scope bevinden. 
Voorbeeld:

```
function makeAdder(x) {
  return function(y) {
    return x + y;
  };
}

var add5 = makeAdder(5);
var add10 = makeAdder(10);

console.log(add5(2));  // 7
console.log(add10(2)); // 12

```

In dit voorbeeld bevat function(y) zich in function makeAdder. Doordat function(y) zich hierbinnen bevind kan hij x aanroepen vanuit de functie boven hem. De binnenste functie is opgedeeld met deze scope chain: 
* Local Function Scope – zijn eigen scope
* Outer Function(s) scope – de scope(s) van functie(s) waarbinnen deze functie zich bevindt
* Module Scope
* Global Scope 

Als je veel functies in elkaar gaat nestelen dan zorgt dit ervoor dat de scope chain erg groot word voor de binnenste functie. 

[Terug naar boven](#Front-end)

## Context

Context in Javascript behandeld objecten. Om dit te doen gebruik je this. Dit gebruik je bijvoorbeeld om een bepaald deel van een object te kunnen selecteren.
 
Voorbeeld:

```
Let account = {
  name: ‘Jonny Baldwin’
  age: ‘26’
  interests: “Videogames, cats”
}
jonnyInterests = account. name + ‘ likes ’ + account.interests
console.log(jonnyInterests)
```

Hiermee kan je alleen laten zien wat iemand’s interesses zijn en overige informatie kan je weg laten. 

[Terug naar boven](#Front-end)

## Hoisting
Hoisting houdt in dat variabelen in Javascript altijd zover omhoog worden gepushed als mogelijk, waardoor het niet uitmaakt wanneer je deze aanroept, zolang je maar rekening houdt met Scopes. Ook functions worden gehoist, deze komen nog boven de variabelen uit. Je kan in je code dus eerst een variabele aanroepen, zonder dat deze nog is aangemaakt, als hij later in het bestand nog wel wordt aangemaakt.

Echter wordt alleen de aangemaakte variabele naar boven gepushed, een waarde die aan een variabele wordt meegegeven blijft op zijn plek, dus als je een variabele aanroept voordat je hem aanmaakt (en waarde mee geeft) zal hij een waarde undefined hebben. Dit is enkel het geval bij een var. Const en let dienen altijd een waarde te hebben en krijgen anders een reference error. Toch worden const en let wel gehoist. Als een variabele in zo’n geval aangeroepen wordt voordat deze is aangemaakt, dan krijg je meteen een reference error.

Om ervoor te zorgen dat je code goed werkt, is het dus belangrijk dat je er goed op let hoe de code is opgebouwd, zorg ervoor dat een variabele altijd eerst wordt aangemaakt en de juiste waarde mee krijgt voordat hij ergens wordt aangeroepen. 

[Terug naar boven](#Front-end)

## Sources
* Dubay, P (2018, 26 november). What is Progressive Enhancement, and why it matters. Geraadpleegd op 13 april 2020, van https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/
* DoFactory (z.d.). JavaScript Loops. Geraadpleegd op 13 april 2020, van https://www.dofactory.com/tutorial/javascript-loops
* Cosset, D (2019, 16 februari). Higher-order functions in Javascript. Geraadpleegd op 13 april 2020, van https://dev.to/damcosset/higher-order-functions-in-javascript-4j8b
* Salcescu, C (2019, 1 april). An introduction to scope in JavaScript. Geraadpleegd op 13 april 2020, van https://www.freecodecamp.org/news/an-introduction-to-scope-in-javascript-cbd957022652/
* MDN Contributors (2020, 6 maart). Closures. Geraadpleegd op 13 april 2020, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
* Engel, D (2019, 3 juni). Scope vs. Context in JavaScript. Geraadpleegd op 13 april 2020, van https://medium.com/better-programming/scope-vs-context-in-javascript-b31818f58558
* Sandhu, S (2018, 27 augustus). What is Hoisting in JavaScript?. Geraadpleegd op 13 april 2020, van https://medium.com/javascript-in-plain-english/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1

[Terug naar boven](#Front-end)
