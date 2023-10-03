Voor deze deeltaak moeten we de layouts nabouwen die in de instructies van deze repo staan. Hier word onderscheid gemaakt tussen basic en advanced layouts. Hier zijn de basic te vinden.

## Analyseren
Voor elke layout heb ik gekeken naar de opbouw, naar welk element waar staat. 

## Ontwerpen
Daarna heb ik elke keer een schets gemaakt. Hier heb ik in geschreven wat de header, nav, main en footer zijn. (alleen niet bij de eerste 2). Daarna heb ik er een grid overheen getekent.

## Bouwen
Met de schets en de grid die daarover heen getekend is ben ik de layouts na gaan bouwen. Ik heb hier elke keer zoveel mogelijk gekeken naar hoeveel rows en columns er getekend staan. De eerste paar vond ik vrij lastig. Ik heb nog niet heel veel met grid gewerkt, en zeker niet op deze manier. Met behulp van Anne en een tweedejaars ben ik het wel vrij snel gaan begrijpen. Ook liet een tweedejaars bij een aantal van de eerste advanced layouts zijn versie van vorig jaar zien. Dit hielp ook heel erg. 

## Integreren en testen
Ik heb bijna elke keer nadat ik een layout af had, de commit gepusht in github met de naam van de layout als update message.
Ik denk dat een van de belangrijkste dingen die ik heb geleerd van deze opdracht is het belang van schetsen. Het schetsen van de grids over de layout heen heeft mij heel erg geholpen. 


***



# Basic Layouts

![IMG_3007 kopie normaal](https://github.com/lisagjh/layout-in-css/assets/131701505/124f99b1-3539-4b8b-ab65-bc2a337e3efb)
### basic layout 1
Voor deze layout heb ik 4 columns en 3 rows gebruikt. Om alles op de juiste plaats te krijgen heb ik `grid-template-areas` gebruikt. Ik denk dat ik de rows en columns ook anders had kunnen doen, maaar voor de eerste poging ben ik hier blij mee.

### basic layout 2
Bij deze layout heb ik `display: flex` gebruikt, aangezien je hier alleen over een richting controle wil hebben, is grid hier niet nodig.

![IMG_3009 kopie normaal](https://github.com/lisagjh/layout-in-css/assets/131701505/30e9a2a6-bb01-4d98-8d60-a40dff68cb1e)

### basic layout 3
Bij deze heb ik wel weer grid moeten gebruiken. Ik heb 2 columns gebruikt en weer `grid-template-areas`. 

### basic layout 4
Nogmaals gebruik gemaakt van `grid-template-areas`, met 5 columns.

### basic layout 5
Nogmaals gebruik gemaakt van `grid-template-areas`. met 2 columns.

### basic layout 6
Alweer gebruik gemaakt van `grid-template-areas`, met 3 columns.

![IMG_3010 kopie normaal](https://github.com/lisagjh/layout-in-css/assets/131701505/d44db75a-16bb-4639-a3e4-76204679c7d7)

### basic layout 7
Nogmaals gebruik gemaakt van `grid-template-areas`

### basic layout 8
Nogmaals gebruik gemaakt van `grid-template-areas`

### basic layout 9
Nogmaals gebruik gemaakt van `grid-template-areas`


***


# Advanced Layouts
![IMG_3011 normaal](https://github.com/lisagjh/layout-in-css/assets/131701505/6f20f290-b233-47d2-86af-def4098b18e5)

### advanced layout 1
Deze had ik vrij snel door. Ik kreeg als tip om `grid-column-start` en `grid-column-end` te gebruiken. 

### advanced layout 2
Deze vond ik alweer iets lastiger. Hier heb ik hulp gehad van een tweedejaars. Die vertelde dat je de nav en header als het ware op elkaar moest zetten en roteren, en dat je met behulp van `grid-template-areas` en `". . ."` lege rijen kon maken als het ware. Met deze tips is het uiteindelijk gelukt.

### advanced layout 3
Bij deze heb ik geleerd om de z-index te gebruiken. Ook heb ik hier `grid-template-columns: repeat(3, 1fr);` gebruikt in plaats van de 1fr los uit te typen.

### advanced layout 4
Deze heb ik als laatst gemaakt. Ik wist echt niet hoe ik de elementen zo schuin kon afsnijden als het ware. Ik weet het nog steeds niet. Ik heb dus maar `border-radius` gebruikt op de hoeken. Dit wil ik later nog wel aanpassen, zodra ik de juiste oplossing weet.

![IMG_3012 normaal](https://github.com/lisagjh/layout-in-css/assets/131701505/ef11218b-f39b-4414-ac5e-50d05c0a6408)

### advanced layout 5
Hier heb ik weer `grid-row` en `grid-column` gebruikt om de elementen op de juiste plek te krijgen. 

### advanced layout 6
Hier heb ik weer `grid-row` en `grid-column` en `z-index`gebruikt om de elementen op de juiste plek te krijgen. 

### advanced layout 7
Deze vond ik weer wat lastiger. Dat kwam vooral doordat bij het roteren van de elementen de dimensies er soms weer heel anders uitzagen dan de bedoeling was.

### advanced layout 8
Dit is geloof ik de eerste dat ik geen `grid-template-areas` meer heb gebruikt, maar echt alleen `grid-column` en `grid-row` ben gaan gebruiken. Ik weet eigenlijk ook niet of het veel zin heeft ze allebei te gebruiken, maar ik denk het eigenlijk niet. Ik had hier wel weer hetzelfde probleem met het roteren, dat de dimensies dan niet juist leken. 

![IMG_3013 normaal](https://github.com/lisagjh/layout-in-css/assets/131701505/25b8b8a0-6148-441f-95d3-603e05a772c3)

### advanced layout 9
Deze kwam naar mijn idee vrij veel over een met nummer 8, heb alleen wat posities verandert en een `border-radius` van 50% toegevoegd.