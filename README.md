# Vågor – Fysik 2

Pluggapp inför kapitelprovet i Fysik 2 (vågor): genomgångar med simuleringar, 48 uppgifter lösta steg för steg, formelblad, begreppsquiz, räknare och pluggtimer.

Allt ligger i `index.html`. Det behövs ingen server eller byggsteg. Framsteg sparas i webbläsarens localStorage, alltså per enhet.

## Uppdatera utan att tappa framsteg

Ladda bara upp en ny `index.html` över den gamla i samma repo. Framstegen ligger i webbläsaren, inte i filerna, och finns kvar så länge adressen är densamma. Byt alltså inte namn på repot. Vill du vara extra säker: ⚙️ → *Spara säkerhetskopia som fil* innan du uppdaterar.

## Publicera på GitHub Pages

1. Skapa ett nytt repo på github.com, t.ex. `vagor-fysik2`.
2. Välj **Add file → Upload files** och dra in allt innehåll i den här mappen (inte själva mappen). Tryck **Commit changes**.
3. Gå till **Settings → Pages**. Under *Build and deployment* väljer du **Deploy from a branch**, branch `main` och mappen `/ (root)`. Spara.
4. Efter någon minut finns sidan på `https://<ditt-användarnamn>.github.io/vagor-fysik2/`.

## Som app på mobilen

Öppna länken i Safari (iPhone) eller Chrome (Android) och välj **Lägg till på hemskärmen**. Då öppnas den i helskärm med egen ikon.

## Filer

| Fil | Vad |
|---|---|
| `index.html` | Hela appen |
| `manifest.webmanifest` | Gör att sidan kan läggas till som app |
| `icon.svg`, `icon-*.png` | Ikoner |
| `.nojekyll` | Säger åt GitHub Pages att servera filerna som de är |

## Material

Uppgifterna bygger på skolans repetitionshäfte ”Mer om krafter” (© KM), omskrivna och med omritade figurer. Häftet får inte spridas utan tillstånd, så håll repot privat eller dela länken bara med klassen.
