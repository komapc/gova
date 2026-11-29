# Gova — Testoj

## Kiel ruli la testojn

```bash
npm test
```

`npm test` rulas `tests/node-runner.cjs` en Node.js. CI rulas ĝin ĉe ĉiu puŝo kaj tirpeto, post `npm run lint`.

La rulilo:
- unue testas sin mem: se nesukcesa nesinkrona testo ne fiaskigus la ruladon, la rulado tuj fiaskas;
- donas al la testdosieroj `test(nomo, fn)` kaj `beforeEach(fn)`, rulas la testojn unu post la alia kaj atendas (`await`) ĉiun;
- fine kontrolas, ke la generitaj lingvaj paĝoj (`/`, `/ru/`, `/eo/`) kongruas kun `index.html` kaj `js/i18n.js` (se ne: `npm run build:lang`);
- eliras kun kodo 1 ĉe ajna eraro, ankaŭ se testaro registras neniun teston.

## Testaroj

| Testaro | Dosiero | Modulo | Kion ĝi kontrolas |
|---|---|---|---|
| Units | `units.test.js` | `js/units.js` | metroj → futoj, formatado de alteco kaj precizeco, +/− prefiksoj, null-valoroj |
| Storage | `storage.test.js` | `js/storage.js` | unuo, lasta alteco kaj precizeco, baza alteco, nevalidaj valoroj |
| History | `history.test.js` | `js/history.js` | registroj, rondigo, ignorado de tujaj duobligoj, statistikoj, CSV-eksporto, maldensigo |
| SavedPoints | `saved-points.test.js` | `js/saved-points.js` | konservi, renomi kaj forigi punktojn, la limo de 20, hodiaŭaj maksimumo kaj minimumo |
| Coords | `coords.test.js` | `js/coords.js` | konverto al ITM (EPSG:2039) |
| GPS | `gps.test.js` | `js/gps.js` | premo ↔ alteco, barometra kalibrado, GPS-eraraj ŝlosiloj kaj iliaj tradukoj |
| Geoid | `geoid.test.js` | `js/geoid.js` | EGM96-geoida undulacio N; la GROUND-cimo apud Goteborg |

## Aldoni testaron

La listo de testaroj estas fiksa. Novan `tests/*.test.js` aldonu al la tabelo `SUITES` en `tests/node-runner.cjs`, alie ĝi ne ruliĝas.

## Retumila rulilo

`tests/run-tests.html` enhavas proprajn, malnovajn kopiojn de nur la testoj de Units kaj Storage, kaj ne ŝargas la dosierojn `tests/*.test.js`. Ĝi do ne montras tion, kion `npm test` kontrolas. Fidu `npm test`.
