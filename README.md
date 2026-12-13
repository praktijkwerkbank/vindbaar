# Vindbaar

**In English:** a Dutch-language skill for Claude that helps a small practice (coaches, therapists, physiotherapists, dietitians) get found in Google, on Google Maps and in AI answers. It sets up the free tools (Search Console, sitemap, Bing Webmaster Tools, Google Keyword Planner), does keyword research, turns it into a plan per page and keeps a monthly log. No paid SEO tools. Text is licensed CC BY 4.0, the script MIT.

Een skill voor Claude die een praktijk helpt gevonden te worden: in Google, op de kaart en in de antwoorden van AI-assistenten als ChatGPT. Voor coaches, therapeuten, fysiotherapeuten, diëtisten en andere praktijken in Nederland en België.

Gemaakt door **Jens Kemna**, coach met een eigen praktijk en maker van **Praktijkwerkbank** (praktijkwerkbank.nl).

## Wat de skill doet

| Stap | Wat | Kost het iets |
|---|---|---|
| 1 | Search Console aanzetten, de sitemap indienen, Bing erbij | Nee |
| 2 | Uitzoeken waar mensen op zoeken, in hun eigen woorden | Nee |
| 3 | De Zoekwoordplanner van Google: hoe vaak wordt het gezocht | Nee, wel betaalgegevens nodig (zie hieronder) |
| 4 | Een plan per pagina: adres, titel, kop, vragen | Nee |
| 5 | Lokaal: het Google-bedrijfsprofiel, reviews en vermeldingen | Nee |
| 6 | Genoemd worden door AI, met vaste vragen om te meten | Nee |
| 7 | Elke maand een half uur: meten en bijwerken, met een logboek | Nee |

Claude loopt er stap voor stap mee door, in gewone taal. Je hoeft geen marketeer te zijn.

## Wat je nodig hebt

- Claude met skills. Voor het script: een versie die code kan uitvoeren (Claude Pro met code uitvoeren aan, de Claude-app op je computer of Claude Code). Zonder kan het ook, dan doe je een paar dingen met de hand.
- Een website van je praktijk. Het maakt niet uit waar: WordPress, Wix, Squarespace, Jimdo of iets anders.
- Een Google-account voor je praktijk.

Geen betaalde SEO-tool.

## Laat Claude het klikwerk doen

In de Claude-app op je computer heeft Claude een eigen browser, een venster naast het gesprek. Open daar de site (bijvoorbeeld `ads.google.com` of `search.google.com/search-console`), log zelf in en zeg "Ik ben ingelogd". Daarna doet Claude de stappen en kijk jij mee. Inloggen, betaalgegevens en ja zeggen voor iets definitiefs doe je altijd zelf. Heb je geen browser in Claude, dan werkt het met schermafbeeldingen.

## Eerlijk over de Zoekwoordplanner

De Zoekwoordplanner zit in Google Ads, het advertentieprogramma van Google. Je hoeft niet te adverteren, maar Google vraagt wel betaalgegevens voor je erin mag. Zolang er geen advertentie loopt betaal je niets. Er kan een kleine tijdelijke reservering op je kaart komen. Soms laat Google je niet verder zonder eerste advertentie: dan maak je er een en zet je hem meteen op pauze. De skill loopt daar stap voor stap met je doorheen en kijkt mee of de pauze echt aan staat.

Het is een extra. De rest van de skill werkt zonder.

## Zo begin je

1. Zet de zip in Claude (uitleg: https://praktijkwerkbank.nl/skills/).
2. Typ: "Maak mijn praktijk vindbaar" met je webadres erbij.
3. Claude vraagt vijf dingen en begint bij het gereedschap.

Andere manieren om te beginnen: "Doe zoekwoordonderzoek voor mijn praktijk", "Help me met Search Console", "Help me een Google Ads-account maken voor de Zoekwoordplanner", "Word ik genoemd door ChatGPT?".

## Wat het niet doet

Geen advertenties opzetten, geen verkooptekst schrijven en geen oordeel over je aanbod of prijs. Daarvoor is de Praktijkscan. En het belooft geen plek in Google: gevonden worden kost maanden, geen dagen.

## Wat erin zit

- `SKILL.md`: de werkwijze.
- `referentie/`: zeven bestanden, één per stap.
- `scripts/zoekwoorden.py`: haalt op wat mensen in Google intypen. Alleen Python 3, geen account.

## Bronnen en licentie

De skill komt zoals hij is, zonder garantie of helpdesk. Wat dit is en wie waarvoor verantwoordelijk is, staat in `BOUWPAKKET.md`.

In eigen woorden opgebouwd uit wat Jens Kemna zelf gebruikt en uit het openbaar bekende werk van Nathan Gotch, Ahrefs en Matt Diggity, vertaald naar een kleine praktijk. Geen product van hen, geen tekst uit hun video's of cursussen. De uitleg over het Google Ads-account en de Zoekwoordplanner volgt de hulppagina's van Google zoals ze er in december 2026 stonden. De stappen voor Search Console, Bing en het bedrijfsprofiel zijn uit eigen gebruik beschreven. Schermen veranderen: de skill vraagt daarom om een schermafbeelding als iets er anders uitziet.

Teksten CC BY 4.0, het script MIT. Zie `LICENSE`.
