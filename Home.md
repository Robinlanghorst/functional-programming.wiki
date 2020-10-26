Welcome to the functional-programming wiki!


# 19-10-2020

Vandaag begon de Kick off van de Tech Track, Hier hebben we van de opdrachtgever de Volkskrant het thema '**de auto in de stad**' gekregen om te onderzoeken. Het doel van de opdracht is om interessante correlaties te vinden en die uiteindelijk interactief te visualiseren.
Maar voordat ik kan beginnen met het onderzoek moet ik eerst oefenen met data op te schonen. M'n Javascript skills zijn momenteel erg beperkt dus ga ik op freecodecamp de basis even opfrissen.

# 20-10-2020

### Gewerkt aan de Herkansing van Datavisualisatie 2

#  21-10-2020

### Gewerkt aan de Herkansing van Datavisualisatie 2
Daarnaast heb ik de college's terug gekeken van de afgelopen 2 dagen om bij te blijven. Echter viel het mij op dat het niveau erg hoog lag om bij te benen dus ben ik doorgegaan met de freecodecamp om het niveau te behalen.

#  22-10-2020

Deze dag ben ik begonnen met het kiezen van categorieën op te schonen. Eerst ben ik begonnen met de oogkleur en daarna heb ik voor de 'watWilJeWorden' categorie gekozen. Zoals verwacht liep ik vast op de oogkleuren hoe ik de woorden en rgb codes om kan zetten naar hexcodes. Vervolgens heb ik Sergio gebeld hoe hij dit heeft gedaan en dat was als volgt:

`// Source: https://stackoverflow.com/questions/5623838/rgb-to-hex-and-hex-to-rgb`
`/* function componentToHex (c) {`
    `let hex = c.toString(16);`
    `return hex.length == 1 ? "0" + hex : hex;`
`}`

`function rgbToHex(r, g, b) {`
    `return componentToHex(r) + componentToHex(g) + componentToHex(b);`
`} */`

Verder heb ik gekeken naar verschillende manieren om de woorden te veranderen naar hexcodes en dat heb ik gedaan door een replace all met de hexcodes van de woorden op te zoeken en die in een variabele te stoppen.

`var hexBlue = "0087fe"
.replace("BLAUW", hexBlue)`


#  23-10-2020
Als eerst probeerde ik een local host te starten via de terminal. Na enkele foutmeldingen was het probleem dat ik dacht python geinstalleerd de hebben in visual studio code. Echter moest ik dit op m'n desktop installeren om hem aan de praat te krijgen.
Hier ben ik begonnen met de watWilJeWorden categorie. Het eerste idee was om de input te veranderen zoals de oogkleuren maar ik kwam er snel achter dat dit erg onhandig is en dat ik naar een andere oplossing moet zoeken.

_Dit was het eerste concept_
`let surveyAnswers = data`

`var columnName = "watWilJeWorden"` </br>
`var frontendDev = "Frontend Developer"`
 


`var replaceAll = surveyAnswers.map(answer => answer[columnName]`
    `.toUpperCase()`
    `.replace("FRONTENDDEVELOPER", frontendDev)`
    `.replace("FRONT-ENDDEVELOPER*", frontendDev)`
   `.replace("FRONTEND/WEBDEVELOPER", frontendDev)`
`);`
 


`console.log(replaceAll)`

Online vond ik snel de term reguliere expressies maar hier werd ik niet veel wijzer uit. Daarom heb ik het aan de support groep gevraagd hoe ik dit probleem het beste kon oplossen. Marco heeft me verwezen naar een functie die controleert of een gegeven woord in een vastgestelde array zit. Alle mogelijke spelfouten in die array zetten en dan controleren of je dat woord ergens in de input zit en dat veranderen naar frontendDev.

_functie waar ik momenteel aan werk_
`function spelling(input) {`
    `let frontGrammar = ["FRONTEND", "FRONTENDER", "FRONT-END"]`

    if (input === "FRONTENDDEVELOPER")
    return input

}
`else if (input !== "FRONTENDDEVELOPER"){`
    `return input.replace(input, "FRONTENDDEVELOPER")  //testen of die überhaupt de tekst aanpast`
`}`
`spelling(input);`
`console.log(replaceAll)`


# 26-10-2020

Vandaag zijn we begonnen met het brainstormen over een interessant concept op basis van de datasheets die we hebben verkregen via het RDW. In de ochtend hebben we een uitleg gekregen over promises, fetch, Async en API's. 
Een van de interessante thema's met betrekking tot parkeren zijn
1. Elektrisch parkeren, zijn er genoeg laadpalen in Amsterdam voor de hoeveelheid elektrische auto's en hoe groot is het percentage van de auto's die in Amsterdam geparkeerd zijn elektrisch? (Amsterdam moet binnen de bebouwde kom vanaf 2030 volledig elektrisch zijn. Hoe staat het er nu voor?)
2.