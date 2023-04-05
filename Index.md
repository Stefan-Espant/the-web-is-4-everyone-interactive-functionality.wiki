## Analyseren
Voor het analyseren koos ik een nieuwe userstory. Omdat ik hoorde dat er een API was opgezet waar we data op konden posten, koos ik de volgende twee user stories:
> [Als gebruiker wil ik een boek zoeken en kunnen reserveren, zodat ik het later op kan halen](https://github.com/fdnd-agency/oba/issues/24)

> [Als student wil ik een studieplek kunnen reserveren, zodat ik verzekerd ben van een plek als ik naar de OBA ga om te studeren.](https://github.com/fdnd-agency/oba/issues/23)

## Ontwerpen

Tijdens het ontwerpen maakte ik ook een `control flow` op waarmee de stroming visueel weergegeven kon worden. 
Dit maakt het proces en mijn code meer helder voor anderen en mijzelf.

### Sitemap

![IMG_4900](https://user-images.githubusercontent.com/89298385/229473837-5b769ee3-69e8-4f63-aee3-4d280bdd7916.jpg)

### Control flow oba
<img width="540" alt="Schermafbeelding 2023-04-03 om 11 46 58" src="https://user-images.githubusercontent.com/89298385/229474297-6722daea-1b00-43f1-b5ab-3bb1c2725678.png">

## Bouwen
Voor het bouwen ging ik verder waar ik de vorige keer was gebleven. 
Verder heb ik de site verbetert met een aantal voorbeelden:

### Routes in Node

### Zoekbalk

### Reserveringspagina

### Contrast vergroting en verminderde animaties

## Integreren
Voor het integreren heb ik gebruik gemaakt van Cyclic en in Visual Studio Code van de module Nodemon die bij iedere save van de `index.js` de site ververste. 

## Testen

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



