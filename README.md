# Pietų Lietuvos lankytini objektai

Interaktyvus Druskininkų ir Lazdijų krašto lankytinų objektų žemėlapis (43 objektai).
Interactive map of 43 attractions in southern Lithuania.

**Live:** `https://<jūsų-vardas>.github.io/<repo>/` *(atnaujinkite paskelbę)*

---

## Kaip paskelbti / How to publish

1. Susikurkite GitHub paskyrą (jei dar neturite) — github.com
2. **New repository** → pavadinimas, pvz. `pietu-lietuvos-zemelapis` → **Public** → Create
3. **Add file → Upload files** → įkelkite `index.html`, `.nojekyll` ir šį `README.md` → Commit
4. **Settings → Pages** → *Source:* **Deploy from a branch** → *Branch:* `main`, folder `/ (root)` → Save
5. Po 1–2 min adresas bus `https://<vardas>.github.io/<repo>/`

Failo redagavimas: repozitorijoje spustelėkite `index.html` → pieštuko ikoną → Commit. Puslapis persikraus per minutę.

> Jei įkeliant `.nojekyll` nematote (paslėptas failas), galite jo ir nepridėti — šiam puslapiui jis nebūtinas, tik apsidraudžia nuo Jekyll apdorojimo.

---

## Kas viduje / What's in the file

Vienas savarankiškas HTML failas. Priklausomybės kraunamos iš CDN:

- **Leaflet 1.9.4** (unpkg) — žemėlapio biblioteka
- **OpenStreetMap** kaladėlės (tiles)

Reikalingas interneto ryšys. Duomenys (`PLACES` masyvas) yra tame pačiame faile, apie 60 % failo — juos galima redaguoti tiesiog tekstiniame redaktoriuje.

**Žemėlapio vaizdai:** bendras, Druskininkų centras, Druskininkų kraštas, Veisiejų regioninis parkas, Metelių regioninis parkas, Rudamina–Aštrioji Kirsna.

---

## ⚠️ Koordinačių tikslumas / Coordinate accuracy

Iš 43 objektų **16 turi koordinates iš originalios lentelės** (tikslios), o **27 buvo geokoduoti pagal pavadinimą ir adresą** — jie žemėlapyje pažymėti geltonu apvadu ir ženkleliu „koordinatės apytikslės".

Prieš skelbiant plačiajai auditorijai verta patikslinti bent šiuos, kur lentelėje nebuvo jokios nuorodos į konkrečią vietą:

| Nr. | Objektas | Kodėl abejotina |
|-----|----------|-----------------|
| 17 | Metelių RP aukštapelkė | Nenurodyta, kuri iš parko pelkių / kur takas |
| 30 | Metelių RP lankytojų centras | Aprašyme „prie Dusios", bet direkcija Metelių k. |
| 43 | Papėčių piliakalnis | Tik bendra nuoroda į parką |
| 44 | Giraitės piliakalnis | Tik bendra nuoroda į parką |

Likusieji 23 apytiksliai taškai yra kelių šimtų metrų tikslumo — tinka orientuotis, bet ne navigacijai „iki durų".

Koordinates keisti: faile raskite objekto eilutę pagal `name:` ir pataisykite `lat:` / `lng:`. Pataisę pakeiskite `src:"approx"` į `src:"sheet"`, kad dingtų įspėjimas.

---

## Kaladėlių naudojimas / Tile usage

OpenStreetMap viešieji serveriai skirti nedideliam srautui. Jei puslapis sulauks daug lankytojų, pereikite prie **Carto**, **MapTiler** ar **Stadia Maps** (nemokami planai) — pakeiskite vieną `L.tileLayer(...)` eilutę faile.

Atribucija („© OpenStreetMap contributors") privaloma ir jau įdėta — jos nešalinkite.

---

## Licencija / Licence

Žemėlapio kaladėlės © OpenStreetMap contributors (ODbL).
Objektų aprašymai — iš originalios lentelės; prieš platinant patikrinkite jų autorystę ir naudojimo teises.
