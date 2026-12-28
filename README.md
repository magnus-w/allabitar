# Alla Bitar

Poddsajt för Alla Bitar. Statisk sajt på GitHub Pages med en lokal editor för innehållsredigering.

## Redigera innehåll

### Krav
- Chrome eller Edge (editorn använder File System Access API för direktsparning)
- Git installerat

### Arbetsflöde

**1. Synka lokalt repo med GitHub**
```bash
git pull
```

**2. Öppna editorn**

Öppna `editor.html` direkt i Chrome från Finder — ingen server behövs för redigering.

**3. Ladda innehållsfilen**

Klicka **Öppna data.json** och navigera till repomappen. Välj `data.json`.

**4. Redigera**

Editorn har tre flikar:
- **Programinfo** — poddnamn, tagline och hero-beskrivningen
- **Senaste** — det senaste avsnittet (visas större överst)
- **Avsnitt** — tidigare avsnitt

När ett nytt avsnitt kommer: klicka **+ Nytt senaste avsnitt** på fliken Senaste. Det nuvarande avsnittet flyttas överst bland tidigare avsnitt, och fälten töms för det nya.

Ändringar sparas automatiskt tillbaka till `data.json` efter 500 ms. `⌘S` sparar manuellt.

**5. Publicera**
```bash
git add data.json images
git commit -m "Nytt avsnitt: Avsnitt 43 – Gästnamn"
git push
```

GitHub Pages uppdateras inom ~30 sekunder.

---

## Lägga till bilder

Varje avsnitt har ett kvadratiskt omslag, samma bild som i poddapparna: gästens porträtt i svartvitt med namnet och Alla Bitar-logotypen nederst.

- **Till sajten:** 1200 × 1200 px, JPG. Döp filen till `avsnitt-NN-fornamn-efternamn.jpg`.
- **Till poddplattformarna:** 3000 × 3000 px, JPG. Den versionen behöver inte ligga i repot.

Bilden visas som den är. Bilder som inte är kvadratiska beskärs.

1. Öppna `data.json` i editorn och gå till avsnittet.
2. Klicka **Anslut repomappen för att välja bild** och välj repomappen (en gång per session).
3. Klicka **Välj bild**. Ligger bilden redan i `images/` används den som den är. Annars skalar editorn ner den och sparar en kopia där. Sökvägen fylls i automatiskt.

Det går också att skriva en sökväg (`images/filnamn.jpg`) eller en extern URL (https://…) direkt i fältet.

Bilden måste publiceras tillsammans med `data.json`:

```bash
git add data.json images
git commit -m "Lägg till bild för avsnitt 43"
git push
```

---

## Lyssna-länkar och spelare

Varje avsnitt har tre fält i editorn. Ett tomt fält döljer spelaren eller knappen på sajten.

- **Acast-spelare:** klistra in avsnittets länk (`https://shows.acast.com/alla-bitar/episodes/…`) eller inbäddningskoden från Acast. Färgerna läggs på automatiskt.
- **Spotify-länk** och **Apple Podcasts-länk:** länken till avsnittet i respektive tjänst.

---

## Dela länken

- **`allabitar.se`** visar en kvadratisk bild i förhandsvisningen (`images/delningsbild.jpg`). Använd den i iMessage och liknande.
- **`allabitar.se/lyssna`** visar en liggande bild (`images/delningsbild-liggande.jpg`) och skickar besökaren vidare till startsidan. Använd den på LinkedIn.

Texten i förhandsvisningen ligger i `<head>` i `index.html` och `lyssna/index.html`, inte i `data.json`. Ändra den där om taglinen ändras.

---

## Förhandsgranskning med live preview

Om du vill se en live-preview av sajten medan du redigerar behöver du starta en lokal server:

```bash
python3 start-server.py
```

Öppna sedan editorn på `http://localhost:8000/editor.html` istället för direkt från Finder. Sparning och allt annat fungerar på samma sätt.

---

## Filstruktur

```
allabitar/
  index.html        Sajten (läses av GitHub Pages)
  editor.html       Innehållseditor (används lokalt)
  data.json         Allt textinnehåll
  images/           Bilder för avsnittskort och hero
  start-server.py   Lokal server för live-preview
```
