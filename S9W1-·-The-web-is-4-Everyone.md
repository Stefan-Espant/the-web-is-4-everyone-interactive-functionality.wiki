## Sprintplanning over The Web is for Everyone
> maandag 20 maart 2023

Afgelopen maandag was ik ziek tijdens de briefing. Gelukkig hadden mijn docenten mij toegevoegd via Teams om het college te livestreamen. 

## Differentiatie 
> dinsdag 21 maart 2023

Dinsdag werkte ik vanuit huis en importeerde ik `node` en dupliceerde ik het werk uit het vorige project. 
Ook maakte ik al diverse schetsen deze dag. 

## Workshop UI states formulieren
> woensdag 22 maart 2023

Vandaag kregen we een workshop hoe we data konden posten naar de API. 


```js
// Verstuurt de data naar de API
server.post("/reserveren", (request, response) => {
	const baseurl = "https://api.oba.fdnd.nl/api/v1";
	const url = `${baseurl}/reserveringen`;

	postJson(url, request.body).then((data) => {
		let newReservation = {
			...request.body
		};

		if (data.success) {
			response.redirect("/?reserveringenPosted=true");
		} else {
			const errormessage = `${data.message}: Mogelijk komt dit door het id die al bestaat.`;
			const newdata = {
				error: errormessage,
				values: newReservation,
			};

			response.render("reserveren", newdata);
		}

		console.log(JSON.stringify(data.errors))
	});

});
```

## Workshop over Progressive enhancement
> donderdag 23 maart 2023



## Code & Design-review
> vrijdag 24 maart 2023

Vandaag was de eerste code en design review van de week. Ik presenteerde vandaag mijn werk aan een aantal medestudenten wat ik tot zover heb opgezet. Ik liep vandaag tegen het feit aan dat het posten niet werkte. 

<img width="923" alt="Schermafbeelding 2023-03-30 om 23 07 26" src="https://user-images.githubusercontent.com/89298385/228964751-5088dc45-dcb3-49b9-bcba-609c894ece02.png">

