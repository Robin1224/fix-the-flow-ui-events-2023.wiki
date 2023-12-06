# Shake interaction

De shake interaction heeft een aantal stappen die het afloopt om goed te werken:
1. [Toestemming voor sensors aanvragen](https://github.com/Robin1224/fix-the-flow-ui-events-2023/wiki/Javascript-walkthrough#stap-1-toestemming-voor-sensors)
2. [Luisteren naar het devicemotion event, wachtend tot je de telefoon schudt](https://github.com/Robin1224/fix-the-flow-ui-events-2023/wiki/Javascript-walkthrough#stap-2-luisteren-naar-devicemotion-events)
3. [Zodra je de telefoon schudt, een MatterJS physics engine initialiseren](https://github.com/Robin1224/fix-the-flow-ui-events-2023/wiki/Javascript-walkthrough#stap-3-de-physics-engine-matterjs)

## Stap 1: Toestemming voor sensors

Ik kwam er al snel achter dat je op iOS toestemming nodig hebt van de gebruiker om de sensors van de telefoon te kunnen gebruiken. Hiervoor maak ik een nieuwe functie aan, die ik vervolgens aanroep met de knop onderaan de pagina.

```js
const permission = () => {
  if (
    typeof DeviceMotionEvent !== "undefined" &&
    typeof DeviceMotionEvent.requestPermission === "function"
  ) {
    DeviceMotionEvent.requestPermission()
      .then((response) => {
        if (response == "granted") {
          console.log("Device permission granted!");
          if (!shakeListenerExists) {
            shakeListener();
          };
        }
      })
      .catch(
        console.log("%cDevice permission denied.", "background-color: red;")
      );
  } else {
    if (!shakeListenerExists) {
      shakeListener();
    };
  }
}
```

Het eerste wat deze code doet, is kijken of er wel toestemming gevraagd hoeft te worden. Op devices waar dit nodig is, is er een `DeviceMotionEvent` object aanwezig op het `window` object, en op devices waar geen permission nodig is, is dit object er niet. Daarom check ik of het nodig is om permissions te vragen door te testen of dit object *niet* `"undefined"` is, oftewel dat er een object is, en daarna ook of de ingebouwde `requestPermission` functie aanwezig is.

Als dit wel het geval is, dan gebruik ik deze functie om toestemming te vragen bij de gebruiker. Deze functie geeft mij dan een promise met een response als body. Ik gebruik een callback functie waarbij ik deze body lees, en als dit `'granted'` is, roep ik mijn `shakeListener` functie aan.

## Stap 2: Luisteren naar `devicemotion` events

```js
const shakeListener = () => {
  shakeListenerExists = true;

  // Shake sensitivity (a lower number is more)
  var sensitivity = 25;

  // Position variables
  var x1 = 0,
    y1 = 0,
    z1 = 0,
    x2 = 0,
    y2 = 0,
    z2 = 0;

  // Listen to motion events and update the position
  window.addEventListener(
    "devicemotion",
    function (e) {
      x1 = e.accelerationIncludingGravity.x;
      y1 = e.accelerationIncludingGravity.y;
      z1 = e.accelerationIncludingGravity.z;
    },
    false
  );

  // Periodically check the position and fire
  // if the change is greater than the sensitivity
  setInterval(function () {
    var change = Math.abs(x1 - x2 + y1 - y2 + z1 - z2);
    console.log(change);

    if (change > sensitivity) {
      // Shake detected!
      // console.log("%cShake!", "background-color: red;");

      // Check if the engine exists already so we don't make several
      if (!engineExists) {
        // Make the header text say "Shake!" before we create the engine, otherwise the position will be off
        document.querySelector("header>span").textContent = "Shake!";
        // Finally, initialize the engine
        createMatterEngine();
      }
      // Wait for the engine to be created before hiding the elements to avoid a weird bug
      sleep(100).then(() => {
        // Hide all elements except for the canvas which contains the physics engine
        document.querySelectorAll("header, section, h2, button").forEach((el) => {
          el.classList.toggle("hidden", true);
        });
      });
    }

    // Update new position
    x2 = x1;
    y2 = y1;
    z2 = z1;
  }, 150);
};
```

Er is geen ingebouwde manier om te luisteren naar een device shake. Om toch te kunnen detecteren dat de telefoon geschud is, voer ik een aantal stappen uit:


### 1. Update `shakeListenerExists`

Ten eerste update ik een globaal variabel `shakeListenerExists`. Dit doe ik zodat ik de `devicemotion` listener niet per ongeluk meerdere keren aanmaak.

### 2. Variabelen initialiseren

```js
// Shake sensitivity (a lower number is more)
  var sensitivity = 25;

  // Position variables
  var x1 = 0,
    y1 = 0,
    z1 = 0,
    x2 = 0,
    y2 = 0,
    z2 = 0;
```

Vervolgens maak ik een paar variabelen aan die de functie nodig heeft:
  * `sensitivity` - hoe gevoelig de functie is voor beweging
  * `positions` - om de huidige snelheid en de vorige gemeten snelheid bij te houden

### 3. EventListener aanmaken

```js
  window.addEventListener(
    "devicemotion",
    function (e) {
      x1 = e.accelerationIncludingGravity.x;
      y1 = e.accelerationIncludingGravity.y;
      z1 = e.accelerationIncludingGravity.z;
    },
    false
  );
```

Daarna maak ik een `eventListener` aan die luistert naar het event `devicemotion`. Iedere keer dat er beweging is, zorgt deze eventlistener er dan voor dat de snelheid van de sensors in de eerder gemaakte positie variabelen gezet worden.

### 4. Constant verschil tussen huidige en eerdere snelheid vergelijken met sensitivity

```js
  setInterval(function () {
    var change = Math.abs(x1 - x2 + y1 - y2 + z1 - z2);
    console.log(change);

    if (change > sensitivity) {
```

De functie die checkt of de telefoon geschud is, staat in een `setInterval` functie. Dit betekent dat het keer op keer wordt uitgevoerd, met een delay tussen iedere call van in dit geval 150 milliseconden. In deze functie bereken ik eerst het verschil tussen de variabelen `x1,y1,z1` (huidige snelheid) en de variabelen `x2,y2,z2` (vorige snelheid). Vervolgens kijk ik of dit verschil groter is dan de sensitivity die ik eerder heb ingesteld. 

Als dit het geval is, betekent het dat de telefoon genoeg bewogen is, en dus is het tijd om de interactie te activeren.

### 5. 2D Physics engine initialiseren en alle elementen verbergen

```js
      if (!engineExists) {
        // Make the header text say "Shake!" before we create the engine, otherwise the position will be off
        document.querySelector("header>span").textContent = "Shake!";
        // Finally, initialize the engine
        createMatterEngine();
      }
      // Wait for the engine to be created before hiding the elements to avoid a weird bug
      sleep(100).then(() => {
        // Hide all elements except for the canvas which contains the physics engine
        document.querySelectorAll("header, section, h2, button").forEach((el) => {
          el.classList.toggle("hidden", true);
        });
      });
```

Ten eerste kijk ik of er al een engine is geinitialiseerd. Dit wil ik namelijk maar 1 keer doen. Als dit niet het geval is, betekent het dus dat ik een engine kan initialiseren, waarvoor ik dan mijn `createMatterEngine` functie call.

Daarna wil ik alle elementen op de pagina verbergen, zodat alleen de canvas met de physics engine te zien is. Dit doe ik simpelweg door al deze elementen te selecteren (dit geeft mij een nodeList object), en vervolgens op dit object te itereren met een loop, waarbij ik voor iedere entry in dit object (oftewel ieder HTML element in de lijst) een css class `"hidden"` toevoeg, wat `display: hidden !important` heeft in de stylesheet.

## Stap 3: De physics engine (MatterJS)

```js
const createMatterEngine = () => {
  // Let future functions know that the engine exists
  engineExists = true;

  // module aliases
  var Engine = Matter.Engine;
  var Render = Matter.Render;
  var Runner = Matter.Runner;
  var Bodies = Matter.Bodies;
  var Composite = Matter.Composite;

  // create an engine
  var engine = Engine.create();

  // create a renderer
  var render = Render.create({
    element: document.body,
    engine: engine,
    options: {
      wireframes: false,
      height: window.innerHeight,
      width: window.innerWidth,
      pixelRatio: 1,
      background: "#050840",
    },
  });

  var totalObjects = [];

  // create objects
  totalObjects.push(createObjectFromSelector("header>h1", "event-text"));
  totalObjects.push(createObjectFromSelector("header>span", "event-description"));

  totalObjects.push(createObjectFromSelector("a:nth-of-type(1)", "frontend"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(2)", "design"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(3)", "and"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(4)", "development"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(5)", "sprint-5"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(6)", "fix"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(7)", "the"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(8)", "flow"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(9)", "user"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(10)", "interface"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(11)", "events"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(12)", "interaction"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(13)", "user-flow"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(14)", "wireflow"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(15)", "feedback"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(16)", "feedforward"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(17)", "labels"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(18)", "states"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(19)", "navigation"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(20)", "code"));

  // Creating ground plane
  totalObjects.push(
    Bodies.rectangle(
      window.innerWidth / 2,
      window.innerHeight,
      window.innerWidth,
      1,
      { isStatic: true }
    )
  );

  // Left wall
  totalObjects.push(
    Bodies.rectangle(0, window.innerHeight / 2, 1, window.innerHeight, {
      isStatic: true,
    })
  );

  // Right wall
  totalObjects.push(
    Bodies.rectangle(
      window.innerWidth,
      window.innerHeight / 2,
      1,
      window.innerHeight,
      { isStatic: true }
    )
  );

  // add all of the bodies to the world
  Composite.add(
    engine.world,
    totalObjects
  );

  // run the renderer
  Render.run(render);

  // create runner
  var runner = Runner.create();

  // run the engine
  Runner.run(runner, engine);
};

const createObjectFromSelector = (selector, spriteName) => {
  const el = document.querySelector(selector);
  var { x, y, width, height } = el.getBoundingClientRect();

  x += width / 2;
  y += height / 2;

  const object = Matter.Bodies.rectangle(x, y, width, height, {
    render: {
      sprite: {
        texture: `assets/sprites/${spriteName}.png`,
        xScale: 0.5,
        yScale: 0.5,
      },
    },
  });

  return object;
};
```

Nu komt het lastige deel: de physics engine.

Voor het simuleren van zwaartekracht heb ik een library gebruikt genaamd MatterJS. Dit wordt vaak gebruikt bij het maken van games, maar was ook perfect voor het maken van de zwaartekracht simulatie. 

```js
var Matter = require("matter-js");
```

Om een third party library te kunnen gebruiken, heb ik ervoor gekozen om te werken met een bundler. Ik heb gebruik gemaakt van Browserify, zodat ik vervolgens de MatterJS engine kon installeren via NPM. Deze importeer ik vervolgens bovenaan het JS bestand met de CommonJS syntax. Dit betekent dat ik MatterJS nu kan gebruiken door middel van het Matter variabel.

Het aanmaken van de physics engine heeft een aantal stappen:

### 1. Update `engineExists`

Wanneer ik de engine aanmaak, wil ik ervoor zorgen dat ik in de toekomst ook weet dat deze nu bestaat. Daarom is het eerste wat ik doe wederom het updaten van een variabel die dit bijhoudt.

### 2. Module aliases

```js
  // module aliases
  var Engine = Matter.Engine;
  var Render = Matter.Render;
  var Runner = Matter.Runner;
  var Bodies = Matter.Bodies;
  var Composite = Matter.Composite;
```

Ten eerste maak ik variabelen aan die gelijk staan aan de Matter functies die ik van plan ben te gebruiken. Matter heeft dit nodig om te weten welke functies wel geïnitialiseerd moeten worden, en welke functies het niet hoeft te initialiseren. Ook maakt dit het makkelijker om vervolgens de verschillende functies aan te roepen.

### 3. Engine & Renderer

```js
  // create an engine
  var engine = Engine.create();

  // create a renderer
  var render = Render.create({
    element: document.body,
    engine: engine,
    options: {
      wireframes: false,
      height: window.innerHeight,
      width: window.innerWidth,
      pixelRatio: 1,
      background: "#050840",
    },
  });
```

De volgende stap is om een engine te initialiseren. De engine is uiteindelijk de functie die alle simulaties berekent. Deze engine geef ik vervolgens als argument mee aan de volgende functie die ik aanroep; de renderer.

Het is de taak van de renderer om alle berekeningen en informatie van de engine te lezen, en dit vervolgens om te zetten naar een visueel wat getoond kan worden op het scherm. We geven de renderer een aantal opties mee om ervoor te zorgen dat de simulatie er uiteindelijk juist uitziet.

* `element: document.body` - zet het canvas element waar de engine in komt direct in de document body
* `engine: engine` - gebruik de engine die we net aangemaakt hebben
* `wireframes: false` - render de sprites van de objecten, niet alleen de outlines (staat op true by default)
* `height: window.innerHeight`, `width: window.innerWidth` - zorg ervoor dat de simulatie het hele scherm omvat
* `pixelRatio: 1` - gebruik de native resolutie van het scherm
* `background: "#050840"` - zet een kleur voor de achtergrond van de simulatie (zelfde kleur als de website achtergrond)

### 4. Objecten toevoegen aan simulatie

```js
  var totalObjects = [];

  // create objects
  totalObjects.push(createObjectFromSelector("header>h1", "event-text"));
  totalObjects.push(createObjectFromSelector("header>span", "event-description"));

  totalObjects.push(createObjectFromSelector("a:nth-of-type(1)", "frontend"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(2)", "design"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(3)", "and"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(4)", "development"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(5)", "sprint-5"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(6)", "fix"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(7)", "the"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(8)", "flow"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(9)", "user"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(10)", "interface"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(11)", "events"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(12)", "interaction"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(13)", "user-flow"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(14)", "wireflow"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(15)", "feedback"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(16)", "feedforward"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(17)", "labels"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(18)", "states"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(19)", "navigation"));
  totalObjects.push(createObjectFromSelector("a:nth-of-type(20)", "code"));

  // Creating ground plane
  totalObjects.push(
    Bodies.rectangle(
      window.innerWidth / 2,
      window.innerHeight,
      window.innerWidth,
      1,
      { isStatic: true }
    )
  );

  // Left wall
  totalObjects.push(
    Bodies.rectangle(0, window.innerHeight / 2, 1, window.innerHeight, {
      isStatic: true,
    })
  );

  // Right wall
  totalObjects.push(
    Bodies.rectangle(
      window.innerWidth,
      window.innerHeight / 2,
      1,
      window.innerHeight,
      { isStatic: true }
    )
  );

  // add all of the bodies to the world
  Composite.add(
    engine.world,
    totalObjects
  );
```

Nu we een engine hebben, en een renderer die er aan gekoppeld is, willen wij objecten toevoegen aan onze simulatie. Eerst maak ik een array aan waar ik deze objecten in zet, om het makkelijker te maken deze straks toe te voegen aan de simulatie. Daarna roep ik voor ieder element een functie aan genaamd createObjectFromSelector om dit proces makkelijker te maken. Deze functie neemt twee argumenten: een selector, en een sprite naam.

Om ervoor te zorgen dat ieder object in de simulatie er uit ziet als de originele elementen, geef ik ze een sprite. Dit is in principe gewoon een foto die aan het element gekoppeld is. Deze sprites heb ik gemaakt door een screenshot te maken van de originele pagina, en vervolgens alle elementen 1 voor 1 uit te knippen & de achtergrond van deze screenshots weg te halen.

Deze screenshots staan allemaal in de assets folder, en om de juiste sprite te koppelen aan het object, geef ik de naam van het bestand dus mee als argument.

```js
const createObjectFromSelector = (selector, spriteName) => {
  const el = document.querySelector(selector);
  var { x, y, width, height } = el.getBoundingClientRect();

  x += width / 2;
  y += height / 2;

  const object = Matter.Bodies.rectangle(x, y, width, height, {
    render: {
      sprite: {
        texture: `assets/sprites/${spriteName}.png`,
        xScale: 0.5,
        yScale: 0.5,
      },
    },
  });

  return object;
};
```

De `createObjectFromSelector` functie is vrij simpel. Het zoekt eerst het juiste element op via de selector die we meegegeven hebben aan de functie. Vervolgens gebruikt het de ingebouwde browser functie `getBoundingClientRect` om informatie te krijgen over de positie en de grootte van dit element op het scherm. 

Omdat de `getBoundingClientRect` functie de coördinaten geeft van de hoek linksboven het element, en de Matter object positie juist de coördinaten van het midden van het object nodig heeft, zetten we deze values om door simpelweg de helft van de element hoogte/breedte bij de coördinaten toe te voegen.

Uiteindelijk gebruik ik de `Bodies.rectangle` functie in matter om een nieuw object aan te maken die ik vervolgens kan toevoegen aan de simulatie. Hierbij geef ik de positie en groottes mee die we eerder hebben berekend, zodat de dimensies van het physics object overeen komen met die van het HTML element.

Ten slotte voegen we een sprite toe aan het object, wat gewoon overeenkomt met de sprite naam die we meegeven wanneer we de functie aanroepen. Het daadwerkelijke object geven we dan mee terug, zodat we deze direct aan de totalObjects array kunnen toevoegen.

```js
  // Creating ground plane
  totalObjects.push(
    Bodies.rectangle(
      window.innerWidth / 2,
      window.innerHeight,
      window.innerWidth,
      1,
      { isStatic: true }
    )
  );

  // Left wall
  totalObjects.push(
    Bodies.rectangle(0, window.innerHeight / 2, 1, window.innerHeight, {
      isStatic: true,
    })
  );

  // Right wall
  totalObjects.push(
    Bodies.rectangle(
      window.innerWidth,
      window.innerHeight / 2,
      1,
      window.innerHeight,
      { isStatic: true }
    )
  );
```

Om ervoor te zorgen dat de objecten niet gewoon uit het scherm vallen, maken we een vloer en muren aan. We zorgen ervoor dat de dimensies van deze objecten overeenkomen met de hoogte en breedte van het scherm, en dat ze gepositioneerd worden aan de randen ervan. We maken geen plafond aan, omdat we willen dat wanneer je de telefoon schudt, ook de objecten boven je viewport naar beneden kunnen vallen. Als we een plafond aanmaken bovenin de viewport, zou het deze elementen blokkeren.

```js
  // add all of the bodies to the world
  Composite.add(
    engine.world,
    totalObjects
  );
```

We hoeven dan alleen nog de Matter functie `Composite.add` te gebruiken om alle objecten in onze `totalObjects` array toe te voegen aan de engine world.

### 5. Runner aanmaken en simulatie starten

```js
  // run the renderer
  Render.run(render);

  // create runner
  var runner = Runner.create();

  // run the engine
  Runner.run(runner, engine);
```

Als alle objecten eenmaal zijn toegevoegd aan onze simulatie, willen we de simulatie ook echt uitvoeren. Hiervoor gebruiken we een Matter `runner`. Deze functie houdt onder anderen bij hoeveel tijd er verstreken is, en roept constant de engine aan om de berekeningen uit te voeren. We voeren de renderer uit met `Render.run`, maken een runner aan met `Runner.create` en voeren deze vervolgens uit met `Runner.run`. 

Onze simulatie is compleet en de engine neemt het verder over.