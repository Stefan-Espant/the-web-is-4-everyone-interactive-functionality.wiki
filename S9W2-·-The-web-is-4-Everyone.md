## Progressive Enhancement
> maandag 27 maart 2023

## Differentiatie
> dinsdag 28 maart 2023


## Browsers en Feature detection
> woensdag 29 maart 2023

Vandaag had ik Jalal geholpen zijn data te laten posten op de API.
Hij had de code die ik had geschreven voor het reserveringsformulier van mij overgenomen en proberen het zelf werkend te maken. Dat lukte nog niet helemaal en dat kwam door een aantal factoren. Om de input te laten koppelen met de objecten uit de API moest de naamgeving overeenkomen. Dat ontbrak er om dat veel `for=""` en `id=""` incorrect waren gaf dat problemen. Dit was eenvoudig op te lossen in de html. 

Ook ontbrak in de node omgeving het volgende statement dat de input om word gezet in JSON data.
Nadat dit stond ingesteld kon er data worden gepost op de API. 
```js
// Stelt afhandeling van formulieren in
server.use(express.json());
server.use(express.urlencoded({
	extended: true
}));
```
Tot slot heb ik ook een nieuwe html tag ontdekt, namelijk `optgroup`.
Hiermee is het mogelijk om `options` binnen een `select` te groeperen. Dit was wel een ontdekking voor mij en gaf mij weer het besef dat mijn kennis is html ver is, maar nog steeds ruimte bestaat om te ontdekken.


## Differentiatie
> donderdag 30 maart 2023

## Code & Design review + we love web
> vrijdag 31 maart 2023

Deze week sloten we af met de tweede code en design review van deze sprint. Ook nam ik vandaag mijn oude Toshiba laptop uit 2015 mee.