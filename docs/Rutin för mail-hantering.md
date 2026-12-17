# Rutin för mail-hantering — Kraftkollen

*Status: förslag, gäller efter att Jan bekräftat reglerna. Uppdaterad 7 december 2026.*

## Roll och konto

- Avsändare: **Jan Doverborn, Kraftkollen** — ideell, politiskt obunden elprissida.
- Konto: **fika-vibe@proton.me** (publik kontakt). Utskick sker tills vidare via det SMTP-konto som finns i `smtp.env`; byt till Proton när SMTP-uppgifter finns.
- Inloggning sker **endast** med app-lösenord. Kontolösenordet används aldrig och
  lagras aldrig. 2FA ska vara påslaget på kontot.
- App-lösenordet sparas i `~/.config/kraftkollen/smtp.env` (rättigheter 600), aldrig i
  repot eller i chatten. Det återkallas i Google-kontot när uppdraget är slut.

## Daglig genomgång

1. Kontrollera inkorgen **minst en gång per dag** när tillfälle ges, samt när Jan ber om det.
2. Läs nya mejl och sammanfatta dem kort för Jan: avsändare, ärende, vad som begärs.
3. Sortera i fyra högar:
   - **Svara** — vanliga frågor, tips, samarbetsförslag.
   - **Fråga Jan** — allt som är oklart.
   - **Skräppost** — uppenbar spam/reklam.
   - **Rädda** — legitima mejl som hamnat i skräpposten.
4. Rapportera kort efter varje genomgång.

## Svar

- Föreslå alltid svar. **Skicka bara det Jan godkänt**; allt annat sparas som utkast.
- Standardinledning:
  > Hej,
  > Tack att du kontaktar Kraftkollen. Den oberoende redaktionen för en rättvis elmarknad.
- Svara på frågor när svaret är känt och sakligt. Vet vi inte: svara
  "Jag får be att återkomma om detta" och vidaresänd frågan till
  **jan.doverborn@gmail.com**.
- Ton: saklig, ideell, politiskt obunden. Inga partipolitiska ställningstaganden.
- Signera alltid: **Jan Doverborn, Kraftkollen**.
- Sedvanliga artighetsfraser; kort hellre än långt.

## Skräppost och vitlista

- Flytta **uppenbart** spam till skräppost.
- Vitlista och rädda: GitHub, Google, lokalpress, bagerier, sponsorer/kontakter vi känner.
- Kontrollera skräpposten vid varje genomgång så att legitima mejl inte blir liggande.
- Radera aldrig mejl utan att fråga, utom ren spam.

## Fråga alltid Jan först vid

- osäkerhet om vad som ska svars,
- hot, juridiska krav eller nedtagningskrav,
- pengar, fakturor eller sponsring,
- något som rör namngivna personer eller känsliga uppgifter.

## Bilagor och dokument

- Öppna inte bilagor eller känsliga dokument utan att fråga Jan först.
- Klicka inte på länkar i okända mejl.

## Utskick till företag (kalla mejl)

- Kalla utskick skickas **aldrig** utan att Jan godkänt dem.
- Arbetsflöde:
  1. Skapa utkast: `python3 tools/utskick.py --drafts --limit 12`
  2. Jan granskar utkasten i Gmail.
  3. Skicka det Jan godkänt: `python3 tools/utskick.py --send --yes --limit 12`
- Högst ca **12 mejl per dag**, ett personligt mejl per företag.
- Ett påminnelsemejl efter ca två veckor, sedan ingen mer kontakt.
- Alla utskick loggas i `docs/utskick-logg.csv`; adresser som redan fått mejl hoppas
  över automatiskt.
- Den som säger "ta bort mig" stryks direkt och får inga fler mejl.

## Slut på uppdraget

- Återkalla app-lösenordet i Google-kontot (Säkerhet → App-lösenord).
- Ta bort `~/.config/kraftkollen/smtp.env`.
