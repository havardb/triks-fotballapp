# CLAUDE.md

Veiledning for Claude Code (claude.ai/code) i dette repoet.

## Hva dette er

Triks er en klikkbar mobilprototype av en fotballapp for ungdom. Brukeren gjør en øvelse på ordentlig, registrerer resultatet selv og får samlekort i bronse, sølv og gull, pluss XP, badges og et ukesmål.

Appen ligger i `index.html` (HTML, CSS og vanilla JS) og `img/` (tolv spillerfoto). `manifest.webmanifest` og `ikon/` gjør at den kan lagres på hjemskjermen. PNG-ene er laget fra `ikon/ikon.svg` og må lages på nytt hvis den endres. Det er ingen service worker, så appen er ikke laget for bruk uten nett. Det finnes ingen byggesteg, avhengigheter, backend, linter eller tester. Eneste eksterne ressurs er Google Fonts (Anybody og Onest).

## Kjøre og teste

```sh
python3 -m http.server 8000   # åpne http://localhost:8000
```

- Test i mobilbredde. Fra 560px og opp vises appen i en telefonramme.
- «Testmeny» nederst på velkomstskjermen og profilen kan fylle inn eksempeldata eller nullstille. Eksempeldata erstatter lagret framgang.

Appen publiseres med GitHub Pages fra `main`, på https://havardb.github.io/triks-fotballapp/. Alle stier må være relative, siden den ligger i en undermappe.

## Arkitektur

Skriptet i `index.html` er delt med kommentarbannere: INNHOLD, FIGURER, STRAFFESPARK, SKJERMER, KORTFILM, NAVIGASJON og START.

**Innhold og regler:** `DATA` har øvelser, grenser, XP og badges. `krav` er `[bronse, sølv, gull]`, og `sek` gir øvelsen nedtelling.

**Tilstand:** `S` (`navn, ava, best, xp, logg, bdg, ekstra, niv`) lagres i `localStorage` under `triks-v1`. Kortnivå lagres i `S.niv` og leses med `tier()`. Man kan ta maks ett nytt nivå per øvelse per dag, og hvert nivå krever et nytt resultat over grensen, så `best` kan være høyere enn kortnivået tilsier. `venter()` sier om neste nivå først åpner i morgen. `lastInn()` gir eldre data uten `niv` nivå ut fra `best`. Endrer du `krav`, beholder brukeren kortene sine. Nye felter i `S` må få standardverdi i `fresh()`, som flettes med lagrede data ved oppstart.

**Registrering:** `register()` er eneste sted som deler ut XP og rekorder. Badges deles ut av `nyeBadges()`, både her og ved straffemål. Den legger et øyeblikksbilde av `S` i resultatet `R`, som brukes av «Angre» og av kortoppgraderingen.

**Straffespark:** To trykk: først låses retningen (pilen), så kraften (måleren). `startFase()` flytter dem med `requestAnimationFrame` til `fase` endres eller skjermen byttes. Trykk leses på `pointerdown`, og `pekt` hindrer at klikket etterpå teller dobbelt. `utfall()` trekker resultatet før animasjonen starter: utenfor stolpen eller for mye kraft er alltid bom, ellers øker sjansen mot stolpen og med kraften, opp til 70 %. Tall for sjanse og fart ligger i `DATA.straffe`. `minne` (skudd på rad til samme side) senker sjansen, og `rekke` (mål på rad) øker farten. Ingen av dem lagres. Mål gir et kort fra `DATA.ekstra`, først de brukeren mangler, deretter dubletter. Antallet lagres i `S.ekstra`. Ekstrakort gir ikke XP og teller ikke med i de 12 øvelseskortene. `nyttKort()` nullstiller `R`, ellers kunne «Angre» slettet kortet.

**Skjermer:** `V` har én funksjon per skjerm som returnerer en HTML-streng. `show()` bytter ut hele `#main`, og `go()` oppdaterer også URL-hashen. Ruter er `skjerm` eller `skjerm-øvelseId`:

| Rute | Skjerm |
|---|---|
| `start` | Velkomst, vises alltid når navn mangler |
| `hjem`, `ovelser`, `samling`, `profil` | Fanene i menyen |
| `o-<id>` | Øvelsesdetaljer |
| `r-<id>` | Registrering |
| `res` | Resultat, krever `R` |
| `straffe` | Straffespark |
| `vunnet` | Åpne vunnet ekstrakort, krever `W` |

**Hendelser:** Klikk håndteres samlet på `#app` via data-attributter på `<button>`: `data-go` (naviger), `data-do` (handling i `DO`), `data-add`, `data-f` (filter) og `data-ava`. Ikke legg lyttere på elementer inne i skjermene, siden de forsvinner ved neste rendring.

**Grafikk:** `art()` tegner kortene som SVG. Hver øvelse har en figur i `FIG`, der `p` er leddposisjoner i rekkefølgen gitt i kommentaren over. Øvelser i `FOTO` (nå alle tolv) viser foto på kortet i stedet, mens den tegnede figuren fortsatt brukes ved «Slik gjør du».

**Kortfilm:** Når et kort åpnes, legger `film()` en animasjon over skjermen (ca. 3 sekunder, lengst for gull). Resultatskjermen er allerede åpnet under. Trykk hopper over, `show()` rydder opp, og ved `prefers-reduced-motion` vises kortet med en gang.

`window.claude?.hot` i START bevarer tilstanden når siden lastes på nytt som Claude-artefakt. Koden må også virke uten den.

## Når du endrer noe

- **Ny øvelse:** legg den i `DATA.ovelser` og lag en figur med samme `id` i `FIG`, ellers krasjer tegningen. `id` kan ikke inneholde bindestrek, fordi ruten splittes på `-`. Ikke endre eksisterende `id`-er, siden lagrede data bruker dem.
- **Nytt ekstrakort:** legg det i `DATA.ekstra` og gi det utseende med samme `id` i listen under `POS`. `id`-en må ikke være lik en øvelses-`id`.
- **Ny badge:** tre steder må med: `DATA.badges` (med `maal` og `type`), en funksjon i `BV` som gir tallet som sammenlignes med `maal`, og ikonet i `BI`.
- **Hardkodede tall:** `maal` og `krav`-teksten på badgene følger ikke `DATA.ukesmal`, antall øvelser eller antall ekstrakort. Endres de, må badgene oppdateres.
- **Brukerinput:** kjør den gjennom `esc()` før den settes inn i HTML.

## Konvensjoner

- Tekst i grensesnittet er på bokmål: kort, direkte og oppmuntrende. Appen straffer ikke hviledager.
- Koden er kompakt, med korte navn og ofte norske identifikatorer. Følg stilen, og ikke reformater hele filen.
- Bruk fargevariablene i `:root` (`--ink`, `--or`, `--pink`, `--lime`) framfor nye farger.
- Behold tilgjengeligheten: `aria-*`, synlig fokus, trykkflater på minst 44px og støtte for `prefers-reduced-motion`.

## Bilder og lisenser

Nye spillerfoto må ha fri lisens. Fyll ut `foto`, `lisens`, `lisensUrl` og `kilde` i `FOTO`, som vises under «Om bildene».

**Kjent mangel:** `foto` er tomt for Messi, Haaland, Mbappé og Ødegaard. Ikke finn på disse opplysningene.
