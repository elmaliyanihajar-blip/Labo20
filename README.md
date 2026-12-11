# Labo 20

Zorg dat je de volgende folderstructuur volgt:

```
webtechnologie/
├─ labo-01/
│  ├─ oefening-01/
│  │  ├─ index.html
│  │  ├─ assets/
│  │  │  ├─ image-1.jpg 
│  │  │  └─ image-n.jpg 
│  │  ├─ css/
│  │  │   ├─ normalize.css
│  │  │   └─ style.css
│  │  └─ js/
│  │     └─ script.js
│  ├─ oefening-02/
│  └─ oefening-n/
├─ labo-02/
└─ labo-n/      
```

- Gebruik steeds JS modules om globale variabelen te vermijden (`<script type="module" src="./path/to/script.js"></script>`)
- Volg de [Coding Guidelines](https://webtechnologie.programmeren-ap.be/coding-guidelines)
- De nodige bestanden staan reeds klaar in deze repository

## Oefening 1 – De toestanden van een Promise

### Leerdoelen
- Je kent de drie toestanden van een Promise: `pending`, `fulfilled` en `rejected`.
- Je begrijpt waarom je `await` nodig hebt om de waarde uit een Promise te halen.
- Je weet waar je `await` mag gebruiken en waar niet.

### Opdracht
Neem onderstaande code over in je script:

```javascript
const multiply = (number1, number2) => {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve(number1 * number2);
        }, 2000);
    });
};

console.log("Zonder await:", multiply(4, 7));
```

1. Open de pagina. Je krijgt niet `28` te zien. Wat zie je wel?
2. Klap in de console het pijltje voor dat object open. In welke toestand staat de Promise op het moment van loggen? Welke toestand zie je als je de regel na die 2 seconden opnieuw openklapt?
3. Voeg nu een `await` toe: `console.log("Met await:", await multiply(4, 7));`. Nu krijg je wel `28`. Verklaar het verschil in commentaar in je script.
4. Zet die `await`-regel in een **gewone** functie (dus zonder `async`) en roep die functie aan. Welke foutmelding krijg je?
5. Zet `async` voor die functie. Nu werkt het weer. Laat geen code in commentaar achter: de coding guidelines verbieden dode code, dus verwijder wat je niet meer gebruikt.

> Dit is een leesoefening. Je hoeft zelf nog geen Promise te schrijven, dat komt in oefening 7.

## Oefening 2 – Notificatie-toestemming vragen via een Promise

### Leerdoelen
- Je begrijpt hoe `Notification.requestPermission()` werkt als een Promise.
- Je leert reageren op de uitkomst van een permissie-aanvraag met `await`.

### Opdracht
Vraag toestemming aan de gebruiker om notificaties te tonen via de Notifications API:

1. Maak een `async`-functie die `Notification.requestPermission()` met `await` aanroept, en roep die functie aan wanneer de pagina geladen is.
2. Als de gebruiker **toestemming geeft**, toon dan een notificatie met de tekst: **"Hello world"**.
3. Als de gebruiker **weigert**, toon dan in de console: **"Toestemming geweigerd"**.

## Oefening 3 – Een eigen Promise gebruiken

### Leerdoelen
- Je leert met `await` wachten op het resultaat van een asynchrone functie.
- Je oefent met het verwerken van asynchrone resultaten.

### Opdracht
Gebruik onderstaande functie die een vermenigvuldiging uitvoert na 5 seconden:

```javascript
const multiply = (number1, number2) => {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve(number1 * number2);
        }, 5000);
    });
};
```

1. Roep deze functie aan met twee willekeurige getallen, bijvoorbeeld `multiply(4, 7)`.
2. Wacht op het resultaat met `await`, binnen een `async`-functie.
3. Voorzie een `try`/`catch` voor het geval er een fout optreedt.
4. Toon het resultaat in de console.

De `setTimeout` simuleert een trage bewerking.

## Oefening 4 – Meerdere stappen na elkaar

### Leerdoelen
- Je leert meerdere asynchrone stappen aan elkaar koppelen.
- Je oefent met het doorgeven van resultaten van de ene `await` naar de volgende.

### Opdracht
Kopieer je eerdere werk rond de `multiply()`-functie naar de map voor deze oefening en doe dan volgende aanpassingen:

1. Vermenigvuldig twee getallen met `multiply()` en toon het resultaat.
2. Gebruik dat resultaat als input voor een nieuwe `multiply(result, 2)`-aanroep.
3. Herhaal dit proces minstens vijf keer.
4. Toon telkens het tussenresultaat in de console.

Je hebt hiervoor maar één `async`-functie nodig. Hergebruik dezelfde variabele voor elk tussenresultaat.

> Tip: om testing wat gemakkelijker te maken, verlaag je de timing van de timeout-functie binnen multiply.

## Oefening 5 – Foutafhandeling met try/catch

### Leerdoelen
- Je leert hoe je fouten afvangt rond meerdere `await`-stappen.
- Je begrijpt dat de rest van het `try`-blok niet meer wordt uitgevoerd zodra er een fout optreedt.

### Opdracht
Kopieer je oplossing voor de vorige oefening naar de map voor de huidige oefening en zorg dan voor volgende uitbreidingen:

1. Laat ergens halverwege de reeks een fout ontstaan met `throw new Error("foutboodschap")`.
2. Zorg dat de fout correct wordt afgehandeld met `try`/`catch`.
3. Toon de foutboodschap in de console met `fout.message`.
4. Controleer in de console dat de stappen **na** de `throw` niet meer worden uitgevoerd. Verklaar waarom in commentaar.

## Oefening 6 – Dezelfde code met then en catch

### Leerdoelen
- Je leert de oudere `.then()`- en `.catch()`-notatie lezen en schrijven.
- Je ziet welke valkuilen `async`/`await` voor je oplost.

### Opdracht
In bestaande code en in heel veel voorbeelden online kom je `.then()` en `.catch()` tegen in plaats van `await`. Herschrijf daarom oefening 2, 4 en 5 met die notatie.
Kopieer opnieuw eerst je eerdere oplossingen naar de map voor deze oefening en doe dan de nodige aanpassingen.

1. Vervang elke `await` door een `.then()` die het resultaat als parameter ontvangt.
2. Vervang `try`/`catch` door één `.catch()` achteraan.
3. Vermijd geneste `.then()`-blokken. Schrijf ze op één niveau (flat) door in elke `.then()` de volgende Promise te **returnen**.
4. Laat in oefening 4 bewust één `return` weg. Wat krijgt de volgende `.then()` dan binnen? Zet de `return` daarna terug.

## Oefening 7 (extra) – Zelf een Promise schrijven

### Leerdoelen
- Je leert zelf een Promise maken met `new Promise(resolve, reject)`.
- Je leert het verschil tussen een Promise die slaagt (`resolve`) en één die mislukt (`reject`).

### Opdracht
Tot nu toe kreeg je de `multiply()`-functie cadeau. Nu schrijf je er zelf een.

1. Schrijf een functie `checkStock(amount)` die een Promise teruggeeft.
2. Laat de Promise na 2 seconden een beslissing nemen:
   - is `amount` **groter dan of gelijk aan 5**, dan `resolve` je met de boodschap `"Genoeg op voorraad: X stuks"`;
   - anders `reject` je met `new Error("Te weinig voorraad: X stuks")`.
3. Roep de functie twee keer aan met `await`: één keer met een waarde die slaagt, één keer met een waarde die mislukt. Handel beide af met `try`/`catch`.
4. Toon bij een fout enkel de boodschap, dus `fout.message`, en niet het volledige Error-object.

> Let op het verschil met oefening 5: daar ontstond de fout met een `throw` in je eigen code. Hier mislukt de Promise zelf, via `reject`.

## Oefening 8 (extra) – Promise.all en Promise.race

### Leerdoelen
- Je leert meerdere Promises tegelijk starten in plaats van ze na elkaar af te wachten.
- Je kent het verschil tussen `Promise.all()` en `Promise.race()`.

### Opdracht
Schrijf drie functies die elk een Promise teruggeven en die elk een andere wachttijd hebben: `fetchUser()` (1200 ms), `fetchMessages()` (500 ms) en `fetchSettings()` (1800 ms). Elke functie `resolve`t met een eenvoudige string.

1. Wacht de drie functies eerst **na elkaar** af met drie `await`-regels. Hoe lang duurt dat in totaal?
2. Start ze nu samen met `await Promise.all([...])` en toon het resultaat. Wat krijg je terug, en in welke volgorde staan de resultaten?
3. Hoe lang duurt die `Promise.all()` ongeveer? Verklaar waarom het niet de som van de drie wachttijden is.
4. Doe hetzelfde met `await Promise.race([...])`. Welk resultaat krijg je, en waarom net dat ene?
5. Voeg een vierde functie `failFast()` toe die na 300 ms `reject`t met `new Error("Netwerkfout")`. Geef die samen met `fetchUser()` aan `Promise.all()` en kijk wat er in je `catch`-blok gebeurt.
