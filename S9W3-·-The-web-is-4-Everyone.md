## Workshop State, Flow en Feedback
> maandag 3 april 2023

Vandaag kregen we een workshop over de control flow. Een methode hoe de structuur, logica en stroming van het proces in Node visueel  weergegeven kan worden. Ook was het mij vandaag gelukt om de boeken op te halen op het id in plaats van het isbn nummer van een boek. Dit was een doorbraak voor mij. 

```js
// Maakt een route voor de detailpagina
item.get("/item", async (request, response) => {
	let id = request.query.id || "|oba-catalogus|279240";

	let uniqueQuery = "?id=";
	const uniqueUrl =
		urlBase + uniqueQuery + id + urlKey + urlOutput;
```

## Differentiatie
> dinsdag 4 april 2023

Tijdens het coderen vanuit huis wilde ik mijn code refactoren en mijn code opdelen om mijn `index.js` opschonen. 
Ik baseerde mijn code op het [Voorbeeld](https://github.com/ju5tu5/the-web-is-for-everyone-interactive-functionality/blob/main/server.js)
van mijn docent. Hier liep ik vast omdat de code vrijwel overeenkwam met het voorbeeld. Ik stelde deze vraag in het discord-kanaal van onze opleiding en mijn medestudent Luuk kwam met de oplossing om `server.get` te gebruiken in plaats van `server.use`. Dit was de oplossing.

<img width="720" alt="Schermafbeelding 2023-04-05 om 10 55 09" src="https://user-images.githubusercontent.com/89298385/230032372-386144d6-ae39-4bc5-8cc7-9509c6f64726.png">


## Wrap-up
> woensdag 5 april 2023

Vandaag was de laatste dag van de sprint. Ik benutte vandaag om de wiki in orde te maken. 
Ook had ik vandaag in `css` twee media-queries aangemaakt voor het verhogen van het contrast en het verminderen van beweging en animaties. 

<img width="1280" alt="Schermafbeelding 2023-04-05 om 14 33 23" src="https://user-images.githubusercontent.com/89298385/230304476-6f826370-43e7-475e-af22-548a12f29586.png">

<img width="1280" alt="Schermafbeelding 2023-04-05 om 14 36 57" src="https://user-images.githubusercontent.com/89298385/230304481-d71a55ea-85c1-4f04-9f59-80ebca9778d6.png">

## Sprint review met de opdrachtgever & Retrospect 
> donderdag 6 april 2023

Vandaag was het dan zover: de sprint review met de opdrachtgever en de retrospect. 
Onze review van de oba werd via Microsoft Teams gehouden en we kregen allemaal veel feedback. 

<img width="1080" alt="Schermafbeelding 2023-04-06 om 11 24 26" src="https://user-images.githubusercontent.com/89298385/230335346-45280396-f660-452f-b828-34fa39d337ef.png">

<img width="1080" alt="Schermafbeelding 2023-04-06 om 13 44 42" src="https://user-images.githubusercontent.com/89298385/230367266-b5b5f2f7-2013-4db7-b37c-0d15cb7d9511.png">


## Goede vrijdag
> vrijdag 7 april

Vrij vanwege deze feestdag.