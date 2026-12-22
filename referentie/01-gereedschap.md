# Stap 1: het gereedschap klaarzetten

Vindbaar van Jens Kemna, praktijkwerkbank.nl, CC BY 4.0.

Drie gratis dingen. Samen kosten ze een uur, één keer.

| Wat | Waarvoor | Kosten |
|---|---|---|
| Google Search Console | Zien op welke zoekwoorden je site getoond wordt, en Google vertellen welke pagina's er zijn | Gratis |
| Een sitemap | De lijst met al je pagina's, voor zoekmachines | Zit al in je site |
| Bing Webmaster Tools | Hetzelfde voor Bing. ChatGPT zoekt voor een deel via Bing | Gratis |

Heb je een browser, laat de praktijkhouder dan `search.google.com/search-console` daarin openen en inloggen, en doe de stappen zelf (zie "Eerst dit" in `SKILL.md`). De schermen van Google en Bing veranderen: lees wat er staat. Zonder browser beschrijf je wat iemand zoekt en vraag je om een schermafbeelding als het anders is.

## Uitleg in gewone taal

**Search Console** is het loket van Google voor eigenaren van een website. Google laat er zien wat het van je site weet: welke pagina's het kent, op welke zoekwoorden je getoond wordt en hoe vaak mensen klikken. Het is geen advertentieprogramma en het kost niets.

**Een sitemap** is een inhoudsopgave van je site voor zoekmachines: een lijstje met het adres van elke pagina. Je hoeft hem niet te maken. Bijna elke site maakt hem zelf. Je hoeft hem alleen één keer aan te wijzen.

## A. Search Console aanzetten

1. Ga naar `search.google.com/search-console` en log in met een Google-account van de praktijk. Liever niet het privé-account: wie later iemand toegang wil geven, wil dat het bij de praktijk hoort.
2. Kies **Property toevoegen**. Er zijn twee soorten:
   - **Domein** (`jouwpraktijk.nl`): telt alles mee, met en zonder www. Vraagt een regel in de DNS van het domein.
   - **URL-voorvoegsel** (`https://www.jouwpraktijk.nl/`): telt alleen dat ene adres. Makkelijker te bevestigen.
   Kies Domein als de praktijkhouder bij de instellingen van het domein kan, anders URL-voorvoegsel. Het werkt allebei.
3. **Bewijzen dat de site van jou is.** Google geeft een code. Waar die naartoe moet hangt af van de site:
   - **Domein-property:** een TXT-regel bij de partij waar het domein geregistreerd staat (bijvoorbeeld Hostinger, TransIP, Strato of Cloudflare). Daar heet het "DNS" of "DNS-records". Type TXT, naam leeg of `@`, waarde de code van Google. Het kan een paar minuten tot een paar uur duren voor Google het ziet.
   - **WordPress:** de code in de SEO-plugin (Yoast, Rank Math of een andere) bij de instellingen voor webmasterhulpprogramma's, of het HTML-bestand van Google in de hoofdmap van de site.
   - **Wix, Squarespace, Jimdo:** deze bouwers hebben een eigen plek voor de code of een eigen koppeling met Google. Zoek in de instellingen van de bouwer naar "SEO" of "Google Search Console". Weet je niet waar: vraag om een schermafbeelding van het SEO-menu.
4. Klik in Search Console op **Verifiëren**.

De cijfers komen niet meteen. Reken op een paar dagen voor de eerste gegevens.

## B. De sitemap vinden en indienen

1. **Vinden.** Typ het adres van de site in de browser met een van deze erachter, tot er een lijst met adressen verschijnt:
   - `/sitemap.xml`
   - `/sitemap_index.xml`
   - `/wp-sitemap.xml` (WordPress zonder SEO-plugin)
   Claude kan dit zelf proberen als het de site kan lezen.
2. **Geen van drie werkt?** Kijk in `/robots.txt`: daar staat de sitemap vaak in een regel die met `Sitemap:` begint. Staat hij er niet, dan staat hij uit in de instellingen van de site of de SEO-plugin. Bij een site die met de hand gemaakt is kan Claude er een schrijven.
3. **Nalopen.** Staan de belangrijke pagina's erin? Staan er pagina's in die er niet horen (een bedanktpagina, een testpagina, een oud concept)? Noteer dat, het is een klusje voor later.
4. **Indienen.** In Search Console in het menu links **Sitemaps**. Vul het laatste stuk van het adres in (bijvoorbeeld `sitemap.xml`) en klik **Verzenden**. De status hoort na een tijdje "Geslaagd" te zijn.

Eén keer indienen is genoeg. De sitemap werkt zichzelf bij als er een pagina bij komt.

## C. Een nieuwe of gewijzigde pagina melden

Bovenin Search Console staat een zoekbalk: **URL inspecteren**. Plak het adres van de pagina en klik **Indexering aanvragen**. Doe dit bij elke nieuwe pagina en na een grote wijziging. Het is een verzoek, geen garantie, en het kan dagen duren.

## D. Bing erbij

1. Ga naar `bing.com/webmasters` en log in (een Microsoft-, Google- of Facebook-account).
2. Kies **Importeren vanuit Google Search Console**. Bing neemt de site en de sitemap dan over. Dat is één klik als Search Console al werkt.
3. Controleer onder **Sitemaps** dat de sitemap erin staat.

Weinig mensen zoeken met Bing, maar ChatGPT gebruikt de zoekresultaten van Bing voor een deel van zijn antwoorden. Daarom hoort het erbij.

## E. Drie controles die een site onzichtbaar kunnen maken

Doe ze meteen, ze kosten vijf minuten.

1. **Staat de site niet per ongeluk dicht?** In WordPress staat bij Instellingen, Lezen een vinkje "Zoekmachines ontmoedigen deze site te indexeren". Dat hoort uit te staan. Bij bouwers heet het "verbergen voor zoekmachines". Na een nieuwe site of een verhuizing blijft dit vinkje vaak per ongeluk aan staan.
2. **Mogen AI-assistenten erbij?** Open `/robots.txt` en kijk of er `Disallow: /` staat onder een van deze namen. Het zijn twee verschillende dingen, en de praktijkhouder kan ze los van elkaar kiezen:
   - **Zoeken:** `OAI-SearchBot` (ChatGPT), `Claude-SearchBot` en `Claude-User` (Claude) en `PerplexityBot` (Perplexity). Staan die dicht, dan kan zo'n assistent de site niet of minder goed gebruiken in zijn antwoorden. Wil de praktijk genoemd worden, dan horen deze open te staan.
   - **Trainen:** `GPTBot` (OpenAI) en `ClaudeBot` (Anthropic). Die halen tekst op om nieuwe AI-modellen mee te trainen. Dicht zetten mag, en de site blijft dan gewoon vindbaar via de lezers hierboven.
   - **`Google-Extended`** is geen eigen lezer maar een schakelaar. Hij bepaalt of Google de tekst mag gebruiken om AI-modellen te trainen en als bron in zijn AI-producten buiten de zoekmachine. Op de plek in Google zelf heeft hij geen invloed.
   Sommige hosts en beveiligingsdiensten zetten alles in één keer dicht. Leg het verschil uit, laat de praktijkhouder kiezen en verander alleen wat hij kiest.
3. **Eén adres.** Typ de site in met en zonder `www`, en met `http://` in plaats van `https://`. Alle varianten horen op hetzelfde adres uit te komen, met een slotje.

## Klaar als

- Search Console de site kent en "Eigendom geverifieerd" meldt.
- De sitemap de status "Geslaagd" heeft.
- Bing de site heeft overgenomen.
- De drie controles zijn gedaan.

Schrijf de datum op in het logboek. Over een week staat er genoeg in Search Console voor stap 2.
