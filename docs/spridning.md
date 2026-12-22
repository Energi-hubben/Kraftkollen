# Spridningspaket för Kraftkollen

Uppdaterad 22 december 2026. Publik adress: https://energi-hubben.github.io/Kraftkollen/

## 1. Det som redan är på plats i sidan

- **Canonical + Open Graph + Twitter-kort** mot den publika adressen.
- **OG-bild** `og.png` (1200×630) som visas när länken delas på Facebook, X, LinkedIn och i meddelandeappar.
- **Dela-knappar** i sidfoten: Facebook, X, LinkedIn, e-post, "Kopiera länk" och "Dela…" (mobilens inbyggda delning).
- **JSON-LD** (schema.org WebSite/WebPage) för sökmotorer.
- **`sitemap.xml`** och **`robots.txt`** i repots rot.
- **README** med live-URL och kontakt.

## 1b. Logotyp och motto

- Mottot är **"En svensk tiger inte!!!"** — använd det gärna som avslutning i inlägg och mejl.
- `tiger-wide.png` (sidhuvud), `tiger-square.png` (favicon) och `logotyp.jpeg` (full logotyp med ordmärke) ligger i repot.
- När du gör egna bilder: använd tigerlogotypen mot mörk bakgrund och orange rubrik, samma stil som `og.png`.

## 2. Färdiga texter att klistra in

### Facebook / Instagram (2–3 rader)
> Varför kostar elen i södra Sverige mer än i norr, ibland flera tusen procent mer för samma pizza? Kraftkollen visar livepriserna, vinden i Tyskland och Danmark, och vad datacenter och utlandskablar betyder för din elnota. Ideell och gjord för mobilen: https://energi-hubben.github.io/Kraftkollen/

### X (kort)
> Elen i SE4 kan kosta tusentals procent mer än i SE1, för samma pizza. Kraftkollen visar varför, live. Ideell: https://energi-hubben.github.io/Kraftkollen/

### LinkedIn (företagsvinkel)
> När elpriset i SE4 är många gånger högre än i SE1 slår det mot bagerier, pizzerior och småföretag som har ugnar och kylar igång varje dag. Kraftkollen är ett ideellt verktyg som visar livepriser, vind och vad utlandskablar och datacenter betyder för elnotan i södra Sverige. Dela gärna: https://energi-hubben.github.io/Kraftkollen/

### Mejlmall till bageri/pizzeria
> **Ämne:** Verktyg som förklarar elpriserna för era kunder
>
> Hej [Namn]!
>
> Jag har byggt den kostnadsfria informationssidan Kraftkollen (https://energi-hubben.github.io/Kraftkollen/) som visar sambanden bakom de höga elpriserna i södra Sverige: livepriser, vind och vad datacenter och utlandskablar betyder.
>
> Tanken är att ni som har ugnar och utrustning igång varje dag ska kunna dela länken med era kunder så att fler förstår varför priserna pressas upp. Sidan är ideell och gjord för mobilen.
>
> Dela den gärna vidare om ni tycker att den är bra!
>
> Vänliga hälsningar,
> [Namn]

### Tips till lokalpress
Skicka kort till Sydsvenskan, Helsingborgs Dagblad, Skånska Dagbladet och P4 Malmöhus/Kristianstad när elpriset spikar:
> **Tips:** Kraftkollen är en ideell sida som visar livepriser på el och vind och förklarar varför SE4 ofta ligger långt över SE1. Just nu skiljer det X öre/kWh (Y %). Sidan har även en kalkylator för bagerier och pizzerior och en funktion som kopierar en färdig fråga till lokalpolitiker. Länk: https://energi-hubben.github.io/Kraftkollen/

## 3. Kanaler att börja med

1. **Lokala bagerier och pizzerior i SE4** – mejla 10–20 stycken med mallen ovan; be dem dela på sina sidor.
2. **Lokala Facebook-grupper** för villaägare/företagare i Skåne, Halland, Blekinge, Kronoberg och Kalmar.
3. **LinkedIn** – företagsvinkeln (ugnar, kylar, marginaler).
4. **Lokalpressen** – tipsmejl när priset spikar, inte som reklam utan som nyhetstips.
5. **Politiker** – använd sidans "Kopiera fråga till lokalpolitiker" och skicka till kommunfullmäktigegrupper.
6. **Reddit/Flashback** – endast som saklig fråga/diskussion, inte egenreklam; respektera varje forums regler.

## 4. Google Search Console (kräver ditt Google-konto)

1. Gå till https://search.google.com/search-console → **Add property** → **URL prefix** → `https://energi-hubben.github.io/Kraftkollen/`
2. Välj **HTML tag** – du får en meta-tagg `google-site-verification=...`
3. Skicka koden hit, så lägger jag in den i `<head>` och publicerar om.
4. När den är verifierad: skicka in `sitemap.xml` under **Sitemaps**.
5. Bing Webmaster Tools kan importera från Search Console.

## 5. Mätning (GoatCounter, cookiefri)

- Sidan använder GoatCounter för cookiefri besöksmätning. Sidan sätter inga cookies.
- Dashboard: https://kraftkollen.goatcounter.com
- Framtida mejl ska använda UTM-parametrar via mejlverktyget, så att besök som kommer från utskicken kan särskiljas i GoatCounter.

## 6. Checklista före varje spridningsinsats

- [ ] Länken pekar på `https://energi-hubben.github.io/Kraftkollen/`
- [ ] OG-bilden syns när länken klistras in (testa i Facebooks delningsförhandsgranskning eller X-kortvalideraren)
- [ ] Priserna på sidan är dagens (status "priser och vind hämtas live")
- [ ] Debattinlägget och nyheterna är fortfarande aktuella
- [ ] Gamla `jandoverborn-source`-adressen är borttagen när nya sidan är stabil
