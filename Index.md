## Analyseren
Voor het analyseren koos ik een nieuwe userstory. Omdat ik hoorde dat er een API was opgezet waar we data op konden posten, koos ik de volgende twee user stories:
> [Als gebruiker wil ik een boek zoeken en kunnen reserveren, zodat ik het later op kan halen](https://github.com/fdnd-agency/oba/issues/24)

> [Als student wil ik een studieplek kunnen reserveren, zodat ik verzekerd ben van een plek als ik naar de OBA ga om te studeren.](https://github.com/fdnd-agency/oba/issues/23)

## Ontwerpen

### Overzichtspagina en detailpagina

Na aanleiding van de vorige sprint werkte ik mijn schets uit waar ik naar toe wilde met mijn ontwerp.
Zo maakte ik de overzichtspagina en detailpagina op. 

<img width="250" alt="Schermafbeelding 2023-04-05 om 12 49 23" src="https://user-images.githubusercontent.com/89298385/230061270-445f9a09-5ffd-48ff-91b9-adc43268a54c.png">

Ook maakte ik een breakdownschets om weer te geven hoe de zoekbalk eruit zou komen te zien.

<img width="720" alt="Schermafbeelding 2023-04-05 om 12 54 58" src="https://user-images.githubusercontent.com/89298385/230063263-a91bd6b9-d710-4544-a16e-d63be3357424.png">

### Reserveringspagina
Omdat de gebruiker een reservering moet plaatsen, maakte ik een schets voor een formulier. Ik maakte er een breakdownschets bij hoe het in de html eruit zou komen te zien. Voor de invoervelden maakte ik ook een 

<img width="720" alt="Schermafbeelding 2023-04-05 om 12 50 02" src="https://user-images.githubusercontent.com/89298385/230061612-6d00c432-eb65-4eec-8597-7e0c44263422.png">

<img width="720" alt="Schermafbeelding 2023-04-05 om 12 49 54" src="https://user-images.githubusercontent.com/89298385/230061604-ba45e368-1328-4aa9-ac82-289009dd86c4.png">

<img width="447" alt="Schermafbeelding 2023-04-05 om 12 49 47" src="https://user-images.githubusercontent.com/89298385/230061598-7377d4ba-9a22-49fe-b471-c3a226db2012.png">

Tijdens het ontwerpen maakte ik ook een `control flow` op waarmee de stroming visueel weergegeven kon worden. 
Dit maakt het proces en mijn code meer helder voor anderen en mijzelf.

### Sitemap
Voordat we de workshop over control flows kregen had ik zelf al een sitemap geschetst.

<img width="250" alt="Schermafbeelding 2023-04-05 om 12 49 18" src="https://user-images.githubusercontent.com/89298385/230060764-f1bb9fe2-a6d2-4ddd-b1c0-309808e81ece.png">

![IMG_4900](https://user-images.githubusercontent.com/89298385/229473837-5b769ee3-69e8-4f63-aee3-4d280bdd7916.jpg)

### Control flow oba
<img width="540" alt="Schermafbeelding 2023-04-03 om 11 46 58" src="https://user-images.githubusercontent.com/89298385/229474297-6722daea-1b00-43f1-b5ab-3bb1c2725678.png">
 
## Bouwen
Voor het bouwen ging ik verder waar ik de vorige keer was gebleven. 
Verder heb ik de site verbetert met een aantal voorbeelden:

### Routes in Node
Om de refactoring te verbeteren heb ik meerdere statements opgesplitst in meerdere bestanden om zo de intensiteit van de index te verminderen. Zo importeerde ik de bestanden:

```js
// Importeert bestanden via routes
import indexRoute from './routes/index.js';
import categoryRoute from './routes/categorie.js';
import itemRoute from './routes/item.js';
import reservationRoute from './routes/reservering.js';
```

En ik stelde de routes in:
```js
// Stelt de routes in
server.use('/', indexRoute)
server.get('/categorieen', categoryRoute)
server.get('/item', itemRoute)
server.get('/reserveren', reservationRoute)
```

### Zoekbalk
Ik wilde een zoekfunctionaliteit verwerken zodat gebruikers kunnen zoeken naar boeken. Dit is mij gelukt met client-side javascript. Ik heb rekening gehouden met gebruikers die geen client-side javascript willen gebruiken. De zoekbalk staat standaard ingesteld op een `hide` class en wanneer Javascript aan staat, haalt die die class weg.

```js
window.addEventListener("load", () => {
	searchBar.classList.remove('hide')
})
```

<img width="1280" alt="Schermafbeelding 2023-04-05 om 14 33 23" src="https://user-images.githubusercontent.com/89298385/230082130-91a099e5-9f30-47f6-bd0a-4ed096b4afc1.png">

<img width="1280" alt="Schermafbeelding 2023-04-05 om 14 33 16" src="https://user-images.githubusercontent.com/89298385/230082114-0c029097-927d-400b-bee6-45bcae2142da.png">

### Reserveringspagina

### Contrast vergroting en verminderde animaties
Omdat ik mijn website toegankelijker wilde maken, had ik in `css` twee media queries aangemaakt. Eén voor het vergroten van contrast en één voor het verminderen van animaties en beweging.

```css
/* Kleurcontrast hoog */
@media (prefers-contrast: more) {
  :root {
        /* kleuren */
        --c-primary-100: #a00;
        --c-default: #fff;
        --c-accent-50: #555;
        --c-accent-100: #111;
        --c-invert: #111;
  }
}

/* Verminderde animaties */
@media (prefers-reduced-motion: reduce) {
  :root {
    /* animaties */
    --a-quick: 0.01s;
    --a-default: 0.01s;
    --a-medium: 0.01s;
    --a-large: 0.01s;
  }
}
```

Voorbeeld hoe de website eruit ziet als het contrast is verhoogd n.a.v. de besturingssysteem instelling:

<img width="1280" alt="Schermafbeelding 2023-04-05 om 14 36 57" src="https://user-images.githubusercontent.com/89298385/230082513-56a007d0-ff2b-4af7-8f91-18f0290317e5.png">


## Integreren
Voor het integreren heb ik gebruik gemaakt van Cyclic en in Visual Studio Code van de module Nodemon die bij iedere save van de `index.js` de site ververste. 

Ook heb ik mijn site door de w3 validator gehaald. Daar kwamen bijna geen errors uit, op 1 foutmelding na. 
Het gaf aan dat het niet toegestaan is om `|` te gebruiken in een link. Het ding is voornamelijk dat ik daar geen invloed in heb omdat de link vanuit de API word gegenereerd. Ik hoop in de toekomst achter het antwoord te komen om met bijvoorbeeld Javascript dit karakter eruit te filteren. 

<img width="1385" alt="Schermafbeelding 2023-04-05 om 11 31 44" src="https://user-images.githubusercontent.com/89298385/230305398-5bc6edd0-4fdf-4677-957d-0f9ccc717e0a.png">


## Testen

### Test met verschillende devices 
Mijn product heb ik op twee apparaten getest. Ik heb hem getest op mijn oude Toshiba laptop uit 2015 en op een Geeksphone Revolution uit 2014. 
Op de Toshiba bleef de site goed overeind staan. Behalve de tussenruimtes van de `articles`. Deze laptop had nog Chrome versie 58 en de `gap` property werd niet in deze versie ondersteund.

<img width="1440" alt="Schermafbeelding 2023-04-05 om 14 00 55" src="https://user-images.githubusercontent.com/89298385/230075761-1e2f019a-dc1f-4bfa-9f3c-43528e2b8e11.png">

https://caniuse.com/flexbox-gap

<img width="1080" alt="Schermafbeelding 2023-04-05 om 14 09 44" src="https://user-images.githubusercontent.com/89298385/230076117-21c35946-85cb-4d78-842a-f9b2906f79ca.png">

Tevens testte ik op de mobiele teelefoon Geeksphone Revolution en die bleef verrassend genoeg goed overeind.
Hij bleef goed responsive en de functionaliteit bleef ook goed in stand.

<img width="320" alt="Schermafbeelding 2023-04-05 om 14 12 45" src="https://user-images.githubusercontent.com/89298385/230077020-86f93acd-9a88-4821-9fab-c6b344423690.png">
<img width="320" alt="Schermafbeelding 2023-04-05 om 14 12 28" src="https://user-images.githubusercontent.com/89298385/230077017-abf85ec3-7134-422e-bac2-2b5a084e4cd7.png">
<img width="320" alt="Schermafbeelding 2023-04-05 om 14 12 35" src="https://user-images.githubusercontent.com/89298385/230077018-75d6e798-090b-4c04-891d-cfe9cd79843c.png">





### Test met Google Lighthouse

Voor het testen en het gebruiksvriendelijk maken van mijn website voor de oba, heb ik een media query aangemaakt voor het kleur contrast:

```css
/* Kleurcontrast hoog */
@media (prefers-contrast: more) {
  :root {
        /* kleuren */
        --c-primary-100: #a00;
        --c-default: #fff;
        --c-accent-50: #555;
        --c-accent-100: #111;
        --c-invert: #111;
  }
}
```

Ook heb ik diverse testen in Lighthouse uitgevoerd op mobiel en desktop:

![Schermafbeelding 2023-04-04 om 11 29 11](https://user-images.githubusercontent.com/89298385/229759037-7e96a0a6-0f65-413a-9104-f0910a298aaf.png)

Bij de eerste mobiele test kreeg ik op performance een score van 100. Eventuele tips die ik kan toepassen op mijn site is het gebruik van HTTP/2 en het verminderen van de server tijd. Hoe ik dit kan toepassen wil ik graag leren in het vervolg. 

![Schermafbeelding 2023-04-04 om 12 07 03](https://user-images.githubusercontent.com/89298385/229759383-9e0f7013-e346-440b-ad8a-d06d68250a6e.png)

Verder kreeg ik nog drie meldingen op het gebied van toegankelijkheid:

* Het formulier van de zoekbalk had geen bijbehorende labels 
* Linkjes hebben geen herkenbare naam
* Contrastverhouding is zeer laag (opgelost met het bovenstaande stuk CSS )

De link fout ging over de link terug naar de homepage en heb ik met, helaas, een aria-label weten op te lossen. 

```html
<header>
	<section>
		<a href="/" aria-label="Terug naar de hoofdpagina">
			[...]
		</a>
	</section>
</header>
```

Na deze aanpassing kreeg ik een score van 100 & 91.
Op desktop kreeg ik dezelfde score.

![Schermafbeelding 2023-04-04 om 12 01 56](https://user-images.githubusercontent.com/89298385/229783546-ff46b899-6fbc-4aee-b984-1a60d01fd4a5.png)



