# Underhållsregler för Kraftkollen

Här är de nya underhållsreglerna som ersätter de äldre reglerna i Ändringar.odt. Reglerna är anpassade för den reviderade index.html och underlättar framtida växt och förbättring.

## Regler

1. **Filens roll**: index.html är en prototyp/publicering som levereras som en enda fil. Blandning av hårdkodat och hämtad data ska undvikas. Att uppdela kod i moduler är ett framtida steg för att underlätta växt, inte ett krav idag.

2. **DATA-objektet som kontrakt**: DATA-objektets form är kontraktet. `loadData()` returnerar alltid samma form som DATA-objektet. `renderAll(data)` renderar utifrån den datan. Blanda inte hårdkodat och hämtat data i samma flöde.

3. **Cache och fallback**: Använd `sessionStorage` med konstanten `CACHE_TTL = 15 min`. Vid cache- eller nätfel fallerar data tillbaka till `DATA` med en synlig tidsstampel och statusen `'senast kända värden'`.

4. **Nätverk och fetch**: Använd `FETCH_TIMEOUT_MS = 15000`. En retry per endpoint får göras. Svaret måste valideras innan rendering. Vid fel ska `console.warn` skrivas och fallback användas — aldrig kasta fel vidare till användaren.

5. **Kalkylatorn**: Normalpriset 40–200 öre/kWh får sättas fritt, ingen klampning får ske. `Diff = max(0, pris - normal)`. Visa `'ingen merkostnad'` när `normal >= pris`.

6. **Vindkurvans markör**: Markören ritas alltid vid `y(vindProduktion(ms))`, **aldrig** `y(0)`. Markören visar aktuell produktion.

7. **Flikar och hash**: Hashar `#pris`, `#datacenter`, `#kalkyl` och `#kommun`. Tangentbordspilrader, Home och End ska navigera mellan flikarna. `aria-selected`, `aria-controls` och `hidden` ska hållas korrekta.

8. **Tillgänglighet**: `aria-live` på dynamiska statusar, `aria-busy` under laddning, skip-link, `:focus-visible`, kontrast WCAG AA i både ljust och mörkt läge. Mörkt läge aktiveras via `prefers-color-scheme` och en manuell växlare med sparat värde; `data-theme` sätts på `<html>`.

9. **Utskrift (print)**: Alla paneler ska synas, flikar och knappar döljas. Tabeller och källor ska vara läsbara i `@media print`.

10. **Data-origin**: Varje siffra ska markeras som `live`, `källbelagd` eller `uppskattad`. Ändra **aldrig** ett källbelagt värde utan att uppdatera källa/fotnot.

11. **Faktagranskning**: Misstänkt fel ska tas bort eller omformuleras, **aldrig** lämnas som påstående utan täckning.

12. **Publicering**: index.html är den enda publicerade filen. Sidan måste verifieras i Chromium före publicering.

13. **Debatt/opinion**: Debattinlägg ska vara tydligt märkta ("Debatt · Kraftkollen tycker"), hållas åtskilda från fakta/siffror och aldrig blandas in i faktadelen. Debattinlägget ligger högt upp som en rubrik och öppnas i en `<dialog>` (popup) via knappen eller `#debatt`. Footern ska skilja på fakta (oberoende) och debatt (redaktionell åsikt). Utskrift döljer debattsektionen.

14. **Nyhetsticker**: En rad högst upp under elbehovsrutan, med högst sex aktuella länkar, **riktiga nyhetsrubriker** (inte redaktionella omformuleringar) och källa i `title`. Den rullar långsamt, pausar vid hover/fokus och respekterar `prefers-reduced-motion` (då döljs dubbletterna). Uppdateras manuellt och länkar öppnas med `rel="noopener"`.

15. **Spridning/SEO**: `canonical`, `og:url`, `og:image` (1200×630), `twitter:summary_large_image`, JSON-LD, `sitemap.xml` och `robots.txt` ska peka på aktuell publika adress. När adressen ändras: uppdatera canonical/og:url/og:image, sitemap, robots, `SHARE_URL` i JavaScript samt README. OG-bilden (`og.png`) får inte innehålla dynamiska siffror som snabbt blir fel, använd stabila fakta (t.ex. rekordpriset).

16. **Logotyp/motto**: `tiger-wide.png` används i sidhuvudet och i debattpanelens vänsterkolumn, med mottot "En svensk tiger inte!!!" under logotypen. `tiger-square.png` är favicon och `logotyp.jpeg` är full logotyp för press/spridning. Ändra inte färger eller motiv utan att uppdatera alla tre filerna; håll motivet mot mörk bakgrund.

17. **Pizzaugnsschablon**: Antagandet är 6 kW i 10 timmar per dygn i 30 dagar = 1 800 kWh/månad. Kostnaden räknas från livepriserna och visas per elområde i två kort (SE1–SE2 och SE3–SE4) samt i den redaktionella slutsatsen. Ändra inte antagandet utan att uppdatera alla ställen.

18. **Sponsring**: Sidan är ideell men inte "reklambefriad"; framtida sponsorstöd får förekomma. Sektionen "Vill du bli sponsor?" är tillfälligt borttagen och kan återinföras. Håll sponsorinnehåll tydligt markerat och åtskilt från fakta.

19. **Vindflaggan**: När vindproduktionen är 0 % ska utropstecknet vara rött (nära RAL 3026) och blinkande, placerat vid höger kant i vindrutan. Blinkningen stängs av vid `prefers-reduced-motion` och i utskrift.

20. **Om och kontakt**: Sidan ska ha en "Om Kraftkollen"-sektion som anger att redaktionen drivs ideellt av Energi-hubben, samt kontaktadressen `svensson.fika@gmail.com`. Kontaktuppgifterna ska vara klickbara (`mailto:`) och hållas uppdaterade.

21. **Energifattigdom**: Begreppet förklaras kort i faktarutan med definition enligt Wikimedia/Wikipedia. Används det i debatttexten ska det finnas täckning och länk.

22. **Prognosrader**: 3-dagars prisöverblick visar dygnsmedel per elområde (SE4, SE3, SE2, SE1) för i dag och i morgon. Dag 3 visar vindprognos och att priset fastställs senare. Rubriken för staplarna är "Spotpris per elområde just nu".

---

## Ändringar mot gamla regler

De gamla reglerna i Ändringar.odt innehöll redan många av de funktioner som finns kvar: sessionStorage med 15 min TTL, fallback till DATA, markören vid y(vindProduktion(ms)), envägsklampning (som var avsiktlig), data-origin-markering, aria/fokus, print och enkel fil. Här visas de faktiska ändringarna i de nya reglerna:

- **Klampning**: gammal regel krävde envägsklampning av normalpriset neråt; ny regel tar bort all klampning och visar `'ingen merkostnad'` när normalpris >= dagens pris (`Diff = max(0, pris - normal)`).
- **Nätverk**: ny konstant `FETCH_TIMEOUT_MS = 15000`, ett retry per endpoint och svarsvalidering innan rendering — saknades tidigare.
- **Laddning/återhämtning**: ny loading-state med `aria-busy` och en `'Uppdatera'-knapp` för manuell laddning — tidigare var automatisk refresh den enda vägen.
- **Mörkt läge**: nytt med `prefers-color-scheme` och manuell växlare med sparat val; `data-theme` sätts på `<html>` — tidigare fanns ingen formell mörkt-lägesstöd.
- **Data-origin**: förtydligad märkning av varje siffra som `live`, `källbelagd` eller `uppskattad` — tidigare markersades inte siffrorna var för sig.
- **En fil**: kvarstår som avsiktligt designval; uppdelning i moduler är ett framtida steg för att underlätta växt, inte ett krav idag.
- **Övriga gamla regler** (DATA-form, vindmarkör, hash-flikar, print, tillgänglighet) gäller fortfarande som tidigare.