# Shake interaction

De shake interaction heeft een aantal stappen die het afloopt om goed te werken:
1. Toestemming voor sensors aanvragen
2. Luisteren naar het `DeviceMotion` event, wachtend tot je de telefoon schudt
3. Zodra je de telefoon schudt, een `MatterJS` physics engine initialiseren
4. Alle elementen verbergen, en in plaats daarvan de physics simulatie tonen

## Stap 1: Toestemming voor sensors

Ik kwam er al snel achter dat je op iOS toestemming nodig hebt van de gebruiker om de sensors van de telefoon te kunnen gebruiken. Hiervoor maak ik een nieuwe functie aan, die ik vervolgens aanroep met de knop onderaan de pagina.

```js
const  permission = () => {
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