# 📚 Groep 7 toetsen – de Harlekijn

Oefentoetsen voor groep 7:

- 🧭 **TopoToets**: https://niels9001.github.io/groep7-toetsen/
- 🇬🇧 **English Words**: https://niels9001.github.io/groep7-toetsen/engels.html

## 🧭 TopoToets

Een topo-quiz met dezelfde kaart-en-antwoordenindeling. Tik op een gekleurd land, een stip voor een stad of eiland, of de lijn van de Po en kies rechts de juiste naam. Met de zoomknoppen kun je de kleine landen en dicht bij elkaar liggende steden beter bekijken.

### Wat leer je?

**Landen:** Zwitserland, Oostenrijk, Italië, Roemenië, Turkije, Irak en Iran

**Steden:** Genève, Bern, Wenen, Milaan, Boekarest, Istanbul, Ankara, Bagdad en Teheran
**Overig / wateren:** Po en Sicilië

## 🇬🇧 English Words

Een woordjestoets Engels ↔ Nederlands (`engels.html`) met leskiezer:

- **Lessen:**
  - **Song 2 – Azizam** *(Ed Sheeran | Lesson 2, standaard actief)*: Words to know (eten & smaken), Phrases en Grammatica (*It is / They are*, inclusief korte vormen zoals *It's* en *They're*).
  - **Song 1 – Les 1**: Words to know, Phrases en Voorzetsels van tijd.
- **Modus:** Woorden, Zinnen (phrases), Grammatica / Voorzetsels van tijd of Alles door elkaar.
- **Richting:** Door elkaar (standaard), Engels → Nederlands of Nederlands → Engels.
- Bij **grammatica / voorzetsels van tijd** zie je de hele zin en vertaal je alleen het gemarkeerde deel.
- Kleine spelfoutjes worden goed gerekend, met een tip voor de juiste spelling. Foute woorden komen later nog een keer terug.

## Lokaal starten

Start in deze map een eenvoudige webserver, bijvoorbeeld met `python -m http.server 8000`, en open `http://localhost:8000/`. De quiz heeft geen buildstap of kaart-API-sleutel nodig. Kaartgrenzen en quizlocaties staan lokaal in `basemap.js` en `geography.js`; alleen Leaflet wordt via een CDN geladen.

De land- en riviercontouren zijn afkomstig uit de [publiek-domeindata van Natural Earth](https://www.naturalearthdata.com/about/terms-of-use/) (110m-landen en 50m-rivieren).

## GitHub Pages

Publiceer de branch met deze bestanden via **Settings → Pages → Deploy from a branch → / (root)**.
