# Pietų Lietuvos lankytini objektai

Interaktyvus Druskininkų ir Lazdijų krašto lankytinų objektų žemėlapis.
Interactive map of attractions in southern Lithuania.

**Live:** `https://<jūsų-vardas>.github.io/<repo>/`
**Duomenys:** [Google Sheets lentelė](https://docs.google.com/spreadsheets/d/1wFzMEKsPDbCPEHqKhwgpp1BhFin_2-hHZ9L4if5GhYc/edit)

---

## Kaip atnaujinti žemėlapį

**Redaguojate lentelę → atnaujinate puslapį. Viskas.**

Puslapis kiekvieną kartą kraunasi tiesiai iš Google Sheets, todėl naujų failų į GitHub kelti nereikia. Pridėjus eilutę, pakeitus aprašymą ar koordinates, pakeitimas matomas iškart (jei ne — spauskite mygtuką **Atnaujinti** viršuje, jis apeina naršyklės podėlį).

Vienintelė išimtis aprašyta skyriuje „Koordinačių podėlis" žemiau.

---

## Kaip nustatomas smeigtuko taškas

Kiekvienai eilutei taikoma trijų pakopų logika:

| Pakopa | Sąlyga | Rezultatas | Žymėjimas |
|--------|--------|-----------|-----------|
| 1 | **E stulpelyje** yra koordinatės | Smeigtukas ten | baltas apvadas |
| 2 | E tuščias, bet **F stulpelyje** yra adresas | Ieškoma pagal adresą | mėlynas apvadas |
| 3 | E ir F tušti | Ieškoma pagal **C stulpelio** pavadinimą | **geltonas apvadas** – apytiksliai |

Koordinatės E stulpelyje visada turi pirmenybę. Jei E stulpelyje įrašyta kažkas neatpažįstamo (arba taškas ne Lietuvoje), eilutė automatiškai krenta į 2 pakopą, o iš jos – į 3.

**Norite pataisyti apytikslį tašką?** Įrašykite tikslias koordinates lentelės E stulpelyje (`54.1234, 23.5678`). Smeigtukas persikels ir taps baltas.

Dabartinė padėtis: 16 objektų su tiksliomis koordinatėmis, 7 pagal adresą, 20 pagal pavadinimą.

---

## Koordinačių podėlis

Paieška pagal adresą ar pavadinimą vykdoma per OpenStreetMap Nominatim. Kad kiekvienas lankytojas nesiųstų dešimčių užklausų, visos jau žinomos koordinatės **įrašytos pačiame `index.html`** (kintamasis `EMBEDDED_GEO`).

**Šiuo metu ten yra visi 27 objektai be koordinačių, todėl įprastai kraunant puslapį jokių paieškos užklausų nesiunčiama.**

Failas `geocode.json` yra **neprivalomas**. Jei jį įkelsite, jo reikšmės papildys įmontuotas ir turės pirmenybę — patogu norint pataisyti tašką neliečiant `index.html`. Jei failo nėra, puslapis tyliai naudoja įmontuotą podėlį.

> Ankstesnė versija be šio failo neveikė – visi 27 objektai keliaudavo į Nominatim, o tokie pavadinimai kaip „Šlavanto kraštovaizdis / regykla" ar „Pėsčiųjų pažintinis takas Prelomciškės kalvomis" OSM duomenyse neegzistuoja, todėl likdavo nerasti. Dabar tai nebeįmanoma.

Kas nutinka pridėjus naują eilutę be koordinačių ir be adreso:

1. Puslapis suranda tašką per Nominatim (po vieną užklausą per sekundę) ir parodo smeigtuką iškart.
2. Rezultatas išsaugomas tos naršyklės atmintyje, todėl jums pačiam kartojant nebeieškoma.
3. Šone atsiranda pasiūlymas **atsisiųsti atnaujintą `geocode.json`**. Įkelkite jį į GitHub vietoj senojo – tada ir kiti lankytojai gaus tašką be paieškos.

Tai vienintelis atvejis, kai reikia ką nors kelti į GitHub, ir jis nebūtinas – be jo žemėlapis vis tiek veikia, tik lėčiau užsikrauna.

Jei objekto rasti nepavyksta, jis parodomas raudoname sąraše „Nerasta koordinačių" ir smeigtuko negauna. Sprendimas – įrašyti koordinates E stulpelyje.

Koordinates `geocode.json` galima taisyti ir ranka. Raktas – normalizuotas adresas arba pavadinimas: mažosiomis raidėmis, sutraukti tarpai, diakritiniai ženklai paliekami.

---

## Failai

| Failas | Būtinas | Paskirtis |
|--------|:---:|-----------|
| `index.html` | taip | Visas žemėlapis kartu su koordinačių podėliu. Leaflet ir OSM kraunami iš CDN |
| `geocode.json` | ne | Podėlio papildymas / pataisymai (žr. aukščiau) |
| `.nojekyll` | ne | Neleidžia GitHub Pages apdoroti failų per Jekyll |

Jei lentelė kada nors taptų nepasiekiama, `index.html` viduje yra minimali atsarginė kopija – žemėlapis parodys smeigtukus ir pavadinimus, bet be aprašymų, ir įspės raudona juosta.

---

## Nustatymai `index.html` viršuje

```js
const SHEET_ID  = '1wFzMEKsPDbCPEHqKhwgpp1BhFin_2-hHZ9L4if5GhYc';
const SHEET_GID = '0';        // lapo (tab) ID
const PUB_CSV_URL = '';       // neprivaloma atsarginė nuoroda
```

`PUB_CSV_URL` naudinga, jei gviz nuoroda kada nors nustotų veikti: **Failas → Bendrinti → Paskelbti žiniatinklyje → CSV**, gautą nuorodą įklijuokite visą.

Stulpeliai atpažįstami pagal antraštės tekstą (`objekto pavadinimas`, `koordinat`, `adresas` ir t. t.), o ne pagal padėtį — stulpelius galima laisvai perstumdyti, svarbu nekeisti antraščių pavadinimų.

---

## Svarbu

**Lentelė turi likti pasiekiama be prisijungimo.** Puslapis skaito ją iš naršyklės, todėl uždarius prieigą žemėlapis nustos rodyti duomenis. Matoma tik tai, kas yra šiame lape — bet vertėtų prisiminti, kad viskas, ką įrašysite į lentelę, taps vieša.

**Kaladėlės.** OpenStreetMap viešieji serveriai skirti nedideliam srautui. Sulaukus daug lankytojų verta pereiti prie Carto, MapTiler ar Stadia Maps — pakeičiama viena `L.tileLayer(...)` eilutė. Atribucija privaloma ir jau įdėta.

**Nominatim.** Nemokama paslauga su ribojimu ~1 užklausa per sekundę. Podėlis tam ir skirtas, kad ribos nebūtų pasiektos. Nedarykite taip, kad puslapis kiekvieną kartą ieškotų dešimčių objektų — vietoj to papildykite `geocode.json` arba E stulpelį.

---

## Licencija

Kaladėlės ir geokodavimas © OpenStreetMap contributors (ODbL).
Objektų aprašymai — iš lentelės; prieš platinant patikrinkite jų autorystę ir naudojimo teises.
