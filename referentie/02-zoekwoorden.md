# Stap 2: waar zoeken mensen op

Vindbaar van Jens Kemna, praktijkwerkbank.nl, CC BY 4.0.

## De kernvraag

In welke woorden zoekt iemand die deze praktijk nodig heeft? Niet in de woorden van het vak, in de woorden van de cliënt.

## Vier bronnen, allemaal gratis

1. **Wat cliënten zelf zeggen.** Vraag de praktijkhouder naar de zinnen uit intakes, mails en eerste gesprekken. Letterlijk, met de woorden die de cliënt gebruikte, maar **zonder naam en zonder details waaraan iemand te herkennen is**. Nooit een hele mail of een dossier plakken: "ik lig elke nacht om vier uur wakker" is genoeg. In een kleine niche is dit de beste bron.
2. **De suggesties van Google.** Wat Google aanvult als je begint te typen is wat mensen echt intypen. Het script haalt ze op (zie hieronder), of je doet het met de hand.
3. **Search Console.** Onder **Prestaties** staan de zoekwoorden waarop de site al getoond wordt. Laat de praktijkhouder de lijst exporteren (knop Exporteren, csv) en aan Claude geven. Vaak staan er verrassingen in: woorden waar de site op plek 8 of 12 staat zonder dat er een pagina voor is.
4. **De Zoekwoordplanner.** Geeft erbij hoe vaak iets gezocht wordt. Dat is stap 3 en het mag later.

**Vraag is niet hetzelfde als zoekvolume.** In een kleine Nederlandse niche geeft een tool vaak "geen gegevens". Dat betekent niet dat niemand zoekt. Bewijs van vraag is ook: veel varianten in de suggesties, dezelfde vraag in drie intakes, een concurrent die er een pagina voor heeft.

## Zaadwoorden kiezen

Begin met twee tot vijf woorden om mee te zoeken. Neem er altijd van elke soort één:

| Soort | Voorbeeld | Waarom |
|---|---|---|
| Beroep met plaats | fysiotherapeut Zeist | Mensen die al kiezen |
| Probleem met beroep | coach burn-out | Mensen die hulp zoeken |
| Probleem zonder beroep | slecht slapen na scheiding | Mensen die nog niet weten dat er hulp is |
| Kosten en vergoeding | relatietherapie kosten | Mensen die bijna beslissen |

Laat de naam van de methode weg, tenzij cliënten er zelf om vragen. Wie "lichaamsgerichte therapie" zoekt is vaak een vakgenoot of een student.

**Begin onderaan.** Eerst de woorden van mensen die al kiezen (beroep met plaats, ervaringen, kosten), dan het probleem met het beroep, en pas daarna de brede vragen. De brede vragen hebben de meeste zoekers en leveren de minste cliënten op.

## Het script

```bash
python3 scripts/zoekwoorden.py "relatietherapeut" "relatietherapie kosten" --plaats "Den Haag" --uit zoekwoorden.md
python3 scripts/zoekwoorden.py --seeds zaadwoorden.txt --land be --uit zoekwoorden.md
```

- `--plaats` voegt de lokale varianten toe. `--land be` voor België.
- Het script vraagt elke suggestie los op en wacht ertussen. Twee tot vijf zaadwoorden duren een paar minuten.
- De uitslag heeft acht groepen: vragen, kosten, vergelijkingen, plaatsen, online, algemeen, vak en anders.

**Met de hand** (als Claude geen code kan uitvoeren): typ het zaadwoord in Google en schrijf op wat eronder verschijnt. Doe het opnieuw met "hoe", "wat kost" en "ervaringen" ervoor, en met de plaatsnaam erachter. Kijk ook naar het blok "Mensen vragen ook" en naar de verwante zoekopdrachten onderaan de pagina. Plak alles in het gesprek, Claude sorteert het.

## Sorteren: wat hoort waar

| Groep | Wat je ermee doet |
|---|---|
| Beroep en plaats | De homepage of de pagina per plaats |
| Probleem met beroep | Een eigen pagina per probleem of dienst |
| Kosten en vergoeding | De tarievenpagina. Antwoord eerlijk en met bedragen |
| Vergelijkingen en ervaringen | Een pagina met ervaringen, of een eerlijke vergelijking |
| Vragen (hoe, wat, waarom, hoe lang) | Een blog of een vraag-en-antwoordblok op de pagina van de dienst |
| Vak en opleiding | Negeren, dat zijn vakgenoten |

Houd per pagina één hoofdwoord aan en zet de varianten erbij. "Relatietherapie Den Haag", "relatietherapeut Den Haag" en "relatietherapie in Den Haag" zijn één pagina, niet drie.

## Kijken wie er al staat

Zoek de drie belangrijkste woorden in Google (in een privévenster, zodat eerdere zoekopdrachten niet meetellen) en noteer per woord:

- Wie staat in de top 5: praktijken zoals deze, grote platforms, een ziekenhuis, een verzekeraar?
- Staat er een kaart met praktijken? Dan is het bedrijfsprofiel belangrijker dan de pagina (stap 5).
- Staat er een AI-antwoord boven de resultaten? Dan krijgen de pagina's eronder minder klikken, ook als ze goed staan.
- Wat voor pagina's staan er: een dienstpagina, een blog, een lijst? Maak hetzelfde soort pagina.

Staan er alleen grote landelijke sites, kies dan een smaller woord: met de plaats erbij, of met de groep erbij ("burn-out coach voor leraren"). Een kleine praktijk wint op smal, niet op breed.

## Kiezen

Geef elk woord drie cijfers van 1 tot 3 en tel ze op:

- **Levert het cliënten op?** 3 als iemand die dit zoekt direct cliënt kan worden.
- **Is er vraag?** 3 als het in de suggesties, in intakes en in Search Console terugkomt.
- **Is het haalbaar?** 3 als er praktijken van vergelijkbare grootte in de top 5 staan.

De woorden met de hoogste score komen eerst. Leg de lijst voor aan de praktijkhouder en laat hem schrappen wat niet bij de praktijk past: hij weet wie hij wil helpen.

## Wat je oplevert

Een tabel met per groep het hoofdwoord, de varianten en de pagina die erbij hoort: bestaat al, moet beter, of moet nog komen. Dat is de invoer voor stap 4.
