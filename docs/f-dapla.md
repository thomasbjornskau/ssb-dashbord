# Del F – Slik bygger vi dashbord på Dapla

!!! warning "Utkast til fagkontroll"
    Tjenesten Marimo-dashboard ble lansert i desember 2026. Avsnitt merket **Til avklaring** er ikke bekreftet av Seksjon for dataplattform, og alle er samlet i en liste til slutt.

## Om veilederen

Veileder E beskriver de fem fasene i selve byggingen: datasett, figur, interaksjon, presentasjon og publisering. Den viser hvordan fasene løses i BI-verktøy, i kode og med KI-assistent. Denne veilederen er fortsettelsen for dem som skal bygge et internt dashbord i kode på Dapla.

Verktøyet er Marimo, og tjenesten er Marimo-dashboard i Dapla Lab. Veilederen er skrevet for statistikere og analytikere som kan litt Python og har tilgang til et Dapla-team. Den passer best for utforskende dashbord og overvåkingsdashbord, altså de to typene der brukerne er interne (veileder A, kapittel 3).

Veilederen gjentar ikke Dapla-manualen. Manualen beskriver tjenesten, og den oppdateres når tjenesten endres. Her står det hvordan tjenesten brukes til å lage et godt dashbord, og hvordan den passer inn i arbeidsmåten fra veileder C og D. Når de to er uenige om noe teknisk, gjelder manualen.

Rådene er merket slik som i veileder C:

- *I bruk:* slik tjenesten fungerer i dag.
- *Anbefalt:* god praksis vi bør følge.
- *Forslag:* steg som krever en beslutning før de kan innføres.

*Eksempelet: lønnsforskjeller*

Veilederen følger det interne eksempelet fra veileder E: et utforskende dashbord som viser hvor lønnsforskjellen mellom kvinner og menn er størst, og om den ligger i avtalt lønn eller i tilleggene. Eksempelet beskrives, men det finnes ikke som ferdig app.

## 1 Hva er Marimo?

Marimo er en notatbok for Python, omtrent som Jupyter, men med tre forskjeller som betyr mye for dashbord.

**Den er reaktiv.** Når du endrer en celle, kjøres alle cellene som avhenger av den, på nytt av seg selv. Velger brukeren et annet år i en nedtrekksliste, oppdateres tabellene og figurene som bruker året. Du skriver ikke koden som kobler valget til visningene. Den følger av hvilke variabler cellene bruker. Det er interaksjonen fra veileder E, kapittel 3, uten tilbakekall (callbacks).

**Den har ingen skjult tilstand.** Cellene kjøres i en fast rekkefølge bestemt av avhengighetene, ikke av rekkefølgen du kjørte dem i. Sletter du en celle, forsvinner variablene den laget. En notatbok gir derfor samme resultat hver gang. I Jupyter er det vanlig at en notatbok bare virker fordi cellene en gang ble kjørt i en bestemt rekkefølge.

**Den er en vanlig Python-fil.** Notatboken lagres som en `.py`-fil, ikke som JSON. Den kan versjonskontrolleres i Git med lesbare endringer, testes og kjøres som skript. Pakkene den trenger, kan stå øverst i filen. Det oppfyller kravet i veileder C, kapittel 4, om at et dashbord som skal leve, må ligge i versjonskontroll.

Samme fil kan åpnes på to måter: som notatbok, der du ser og endrer koden, og som app, der brukeren bare ser resultatet og valgene.

<figure class="figur" id="figur-f1" markdown="span">
  [![Reaktive celler](figurer/F1.svg){ loading=lazy }](figurer/F1.svg){ title="Åpne figuren i full størrelse" }
  <figcaption>Figur F1. Reaktive celler · <a href="figurer/F1.svg" download>Last ned SVG</a></figcaption>
</figure>

## 2 Tjenesten Marimo-dashboard i Dapla Lab

*I bruk.* Marimo-dashboard er en egen tjeneste i Dapla Lab, ved siden av Jupyter og VS Code. Før måtte en app startes fra et utviklingsmiljø. Nå kjører appen som en tjeneste i seg selv.

Tjenesten startes i én av to moduser:

- **Edit** er for den som lager dashbordet. Du skriver og endrer notatbøker, har terminal og kan bruke KI-støtte.
- **Run** er for den som skal bruke dashbordet. Tjenesten viser appene som ligger i mappen `dashboards/` i et valgt repo, og brukeren kan åpne og bytte mellom dem. Koden og Marimo-grensesnittet vises ikke.

Ved oppstart velger du team og tilgangsgruppe, slik som i Jupyter. Valget styrer hvilke data tjenesten kan lese. Du kan også oppgi et dashbord-repo: et GitHub-repo med mappen `dashboards/`. I edit-modus er repoet valgfritt. I run-modus må det finnes notatbøker i `dashboards/`.

Arbeidsdelingen er enkel. Koden ligger i GitHub, dataene i teamets bøtter, og tjenesten i Dapla Lab kobler de to sammen for den som har tilgang.

<figure class="figur" id="figur-f2" markdown="span">
  [![Tjenesten og omgivelsene](figurer/F2.svg){ loading=lazy }](figurer/F2.svg){ title="Åpne figuren i full størrelse" }
  <figcaption>Figur F2. Tjenesten og omgivelsene · <a href="figurer/F2.svg" download>Last ned SVG</a></figcaption>
</figure>

## 3 Før du starter

**Det som må være på plass** *(I bruk)*

1. Git og GitHub er satt opp under «Min konto» i Dapla Lab.
2. Du er med i teamet som eier dataene, og vet hvilken tilgangsgruppe du skal bruke.
3. Repoet finnes, med mappen `dashboards/`.
4. Avklaringssiden fra veileder D er godkjent av eieren: brukeroppgave, brukerhistorie, type, eier og datakilder.

Punkt 4 er det viktigste. Marimo gjør det raskt å bygge, og da er det fristende å begynne før man vet hva som skal bygges.

**Én app er én fil** *(I bruk)*

Hver app er én selvstendig `.py`-fil i `dashboards/`, med alle pakkene den trenger listet øverst i filen. Avhengighetene styres med uv, ikke Poetry. Da blir prosjektets egen pakkeliste ikke fylt opp av pakker som bare ett dashbord bruker, og hver app kan kjøres for seg.

Toppen av filen ser omtrent slik ut:

```python
# /// script
# requires-python = ">=3.12"
# dependencies = [
#     "marimo",
#     "polars",
#     "altair",
# ]
# ///
```

Pakker kan legges til fra sidemenyen i notatboken, med versjon om nødvendig. Filen kan også kjøres med `uv run`.

**Navn og struktur** *(Anbefalt)*

- Gi filen et navn som sier hva dashbordet viser: `lonnsforskjeller.py`, ikke `dashboard1.py`.
- Ha én app per brukeroppgave. To dashbord som deler data, kan dele en hjelpemodul, men ikke være samme fil.
- Legg en README i `dashboards/` med én linje per app: hva den viser, hvem som eier den, og hvilke data den leser. Det er starten på dashbordkortet (veileder C, kapittel 5).

## 4 De fem fasene i Marimo

Fasene er de samme som i veileder E. Her er det som er spesielt for Marimo i hver av dem.

<figure class="figur" id="figur-f3" markdown="span">
  [![Byggeprosessen i Marimo](figurer/F3.svg){ loading=lazy }](figurer/F3.svg){ title="Åpne figuren i full størrelse" }
  <figcaption>Figur F3. Byggeprosessen i Marimo · <a href="figurer/F3.svg" download>Last ned SVG</a></figcaption>
</figure>

**Fast cellestruktur** *(Anbefalt)*

Marimo bryr seg ikke om rekkefølgen cellene står i, men leseren gjør det. Bruk samme rekkefølge i alle apper, så blir de lettere å vedlikeholde og å ta over:

1. Tittel, ingress og kilde, som tekst
2. Innlesing av data
3. Valgene
4. Beregninger som avhenger av valgene
5. Nøkkeltall og visninger
6. Forklaringer og forbehold

### 4.1 Datasett

*I bruk.* Tjenesten ser bøttene til teamet den er åpnet med, under `/buckets/`. Marimo har ikke noe eget grensesnitt for å åpne datafiler. Data leses med kode, typisk Parquet-filer med Polars. Dapla-manualen har eksempler med `fsspec` og med filvelgeren `mo.ui.file_browser`.

*Anbefalt.*

- **Les data én gang, øverst.** Hold innlesingen i en egen celle som ikke avhenger av noen valg. Da leses ikke filene på nytt hver gang brukeren klikker.
- **Bruk en fast sti i dashbord som skal brukes av andre.** Filvelgeren er nyttig mens du utforsker, men brukeren av et dashbord skal ikke måtte finne riktig fil selv.
- **Bruk SQL-celler når det er naturlig.** Marimo har SQL-celler som kan spørre direkte mot datarammer med DuckDB. Det kan være enklere å lese for statistikere som er vant til SQL. Bruk enten Polars eller SQL i én app, ikke begge om hverandre.
- **Kontrollene fra veileder E gjelder fortsatt:** skill totaler fra detaljer, behold prikkede og manglende verdier som manglende, og tell i stedet for å anslå.

*Lønnsforskjeller.* Appen leser to Parquet-filer fra teamets bøtte, laget fra tabell 11421 og 11419 i et eget produksjonsløp. Dashbordet henter ikke selv fra Statistikkbanken. Næringsseksjon og næringsgruppe ligger i hver sin kolonne, så hovedvisningen ikke blander nivåene.

> **Til avklaring:** Anbefales `fsspec` med `DirFileSystem` mot `/buckets`, eller direkte lesing med Polars fra stien? Hvilket eksempel bør veilederen vise?

### 4.2 Figur

Marimo viser figurer fra de vanlige figurbibliotekene, for eksempel Altair, Plotly og matplotlib. Altair og Plotly gir interaktive figurer med verktøytips. Marimo kan også gjøre en figur til et valg: brukeren markerer punkter eller stolper, og resten av appen kan reagere på det.

*Anbefalt.*

- Følg diagramstandarden og veileder B. Verktøyet endrer ikke reglene: stolper starter på null, kategorier sorteres etter verdi, og farge betyr noe.
- Velg ett figurbibliotek per app og helst i hele teamet. Ulike bibliotek gir ulikt utseende og ulike verktøytips.
- Lag en liten hjelpefunksjon for teamets standardoppsett, med farger, skrift og kildelinje, og bruk den i alle figurer.

> **Til avklaring:** Finnes det et anbefalt figurbibliotek eller et ferdig SSB-tema for figurer i Marimo på Dapla?

### 4.3 Interaksjon

Valgene lages med elementene i `mo.ui`: nedtrekkslister, avkrysningsbokser, glidere, radioknapper, søkbare tabeller og valgbare figurer. Når et valg endres, kjøres cellene som bruker verdien på nytt.

```python
aar = mo.ui.dropdown(options=["2023", "2024", "2025"], value="2025", label="År")
```

En celle som bruker `aar.value`, oppdateres når brukeren velger et annet år.

*Anbefalt.*

- **Standardvisningen er verdien valgene starter med.** Den er det viktigste valget i dashbordet (veileder B, kapittel 1). Sett den bevisst, og skriv den i dashbordkortet.
- **Få valg.** Reaktiviteten gjør det lett å legge til et valg til. Hvert valg dobler antallet kombinasjoner som må virke og sjekkes (veileder E, kapittel 3).
- **Tunge beregninger bak en knapp.** Er en beregning treg, kan den vente til brukeren trykker «Oppdater», i stedet for å kjøres ved hvert klikk.
- **Vis hva som er valgt.** Skriv valgene inn i figurtitlene, så det er tydelig hva figuren viser.

*Lønnsforskjeller.* Sju valg: år, sektor, arbeidstid, måltall, næring, yrkesgruppe og lønnskomponent. Standardvisningen er siste år, alle sektorer, heltidsansatte, median og samlet månedslønn. Når statistikeren klikker på en næringsseksjon i hovedvisningen, filtreres støttevisningene til den.

### 4.4 Presentasjon

Tekst skrives som markdown i egne celler med `mo.md`, og kan blande inn tall som oppdateres med valgene. Oppsettet styres med rader, kolonner, faner og sammenleggbare felt. I run-modus ser brukeren bare dette, ikke koden.

*Anbefalt.*

- Følg grunnmalen fra veileder B: tittel og ingress, valg, nøkkeltall, hovedvisning, støttevisninger, og kilde og kontakt nederst.
- La tekstene følge tallene. En ingress som sier «Kvinner tjener 88 prosent av det menn tjener i 2025», skal skifte år og tall når valgene endres.
- Legg forbeholdene der de trengs, ikke bare nederst.

> **Til avklaring:** Gjelder SSB-temaet fra Marimo-studio også appene i run-modus, eller bare HTML-visningene (kapittel 6)?

### 4.5 Publisering

For interne dashbord på Dapla er publisering det samme som å legge appen i `dashboards/` i repoet og la brukerne åpne den i run-modus. Kapittel 6 beskriver hvordan det gjøres.

## 5 KI-støtte

*I bruk, i testmiljøet.* I edit-modus kan du bruke KI-agenten opencode fra terminalen, som åpnes med Ctrl/Cmd + J. Gjennom marimo pair kan agenten lese og endre den kjørende notatboken, og den spør før den kjører kommandoer.

**Forberedelser** *(I bruk)*

1. Lagre notatboken i `dashboards/`.
2. Commit dine egne endringer først, så du kan se og angre det agenten gjør.
3. Installer pakkene notatboken trenger.
4. Kjør `ssb-marimo docs`, som gir agenten dokumentasjonen den trenger.
5. Start `opencode` i terminalen.

**Regler** *(I bruk og Anbefalt)*

Reglene fra veileder C, kapittel 3, gjelder, og manualen gjør dem strengere:

- **Bare testdata når agenten er i bruk.** Notatboken kan ha tilgang til teamets bøtter. Åpne tjenesten med testdata eller syntetiske data når du arbeider med agenten.
- **Du går gjennom koden og pusher selv.** Agenten skal ikke pushe til GitHub.
- **Hvert tall sjekkes mot kilden,** slik som i veileder D, fase 3. Agenten kan velge feil kolonne, feil enhet eller feil nivå.
- **Valg av visning, standardvisning og tolkning er dine.** Agenten lager utkast.

Agenten er god til det som tar tid uten å kreve faglige valg: innlesing, omforming, figurkode, oppsett og å foreslå varianter. Den er dårlig til å vite hva tallene betyr.

<figure class="figur" id="figur-f4" markdown="span">
  [![Arbeidsløkken med KI](figurer/F4.svg){ loading=lazy }](figurer/F4.svg){ title="Åpne figuren i full størrelse" }
  <figcaption>Figur F4. Arbeidsløkken med KI · <a href="figurer/F4.svg" download>Last ned SVG</a></figcaption>
</figure>

> **Til avklaring:** Er KI-støtten bare i testmiljøet, og når kommer den eventuelt i produksjon? Hvilke data får agenten se når notatboken leser fra bøttene?

## 6 Kjøre og dele

**Run-modus** *(I bruk)*

Brukerne starter Marimo-dashboard i run-modus med repoet som dashbord-repo, og velger appen de vil åpne. De ser dashbordet, ikke koden.

Det viktigste å forstå er tilgangsgrensen: en app viser bare data for teamet tjenesten er åpnet med. Et dashbord på Dapla kan derfor brukes av dem som er med i teamet og har riktig tilgangsgruppe, og ikke av andre. For de fleste utforskende dashbord er det riktig. Dataene er ofte upubliserte, og brukerne er statistikerne selv.

> **Til avklaring:** Kan en app deles med noen utenfor teamet, for eksempel ledere eller kommunikasjonsavdelingen, uten at de får tilgang til alle teamets data?

**HTML-visninger med SSB-tema** *(I bruk)*

Marimo-studio kan lage HTML-visninger med tema fra SSBs designsystem, med kommandoen `ssb-marimo html` eller fra menyen. Filene, særlig `index.html`, sjekkes inn i GitHub.

> **Til avklaring:** Er HTML-visningen et statisk øyeblikksbilde med tallene inne i filen, eller kjører den mot dataene? Hvis tallene ligger i filen, havner de i GitHub, og da må de være publisert. Det avgjør hva visningene kan brukes til.

**Hva Dapla ikke er for** *(Anbefalt)*

Marimo-dashboard er for interne brukere. Formidlingsdashbord for allmennheten følger veileder E og publiseres på ssb.no.

<figure class="figur" id="figur-f5" markdown="span">
  [![Hvem ser hva](figurer/F5.svg){ loading=lazy }](figurer/F5.svg){ title="Åpne figuren i full størrelse" }
  <figcaption>Figur F5. Hvem ser hva · <a href="figurer/F5.svg" download>Last ned SVG</a></figcaption>
</figure>

## 7 Drift og vedlikehold

**Hvor ting ligger** *(I bruk)*

- Koden ligger i GitHub.
- Dataene ligger i bøtter.
- Arbeidsfiler i tjenesten må ligge under `$HOME/work`. Alt annet slettes når tjenesten pauses.
- Når tjenesten slettes, forsvinner filsystemet og pakkene som er installert lokalt. Det som ikke er pushet, er borte.
- Bruk av ressurser følges under «Mine tjenester» i Dapla Lab.

**To livsløp** *(Anbefalt)*

En tjeneste i Dapla Lab startes, pauses og slettes, ofte samme uke. Et dashbord lanseres, gjennomgås og avvikles over år. De to må ikke blandes sammen. Dashbordet lever i repoet og i dashbordkortet, ikke i tjenesten.

<figure class="figur" id="figur-f6" markdown="span">
  [![To livsløp](figurer/F6.svg){ loading=lazy }](figurer/F6.svg){ title="Åpne figuren i full størrelse" }
  <figcaption>Figur F6. To livsløp · <a href="figurer/F6.svg" download>Last ned SVG</a></figcaption>
</figure>

**Dashbordkortet for en Marimo-app** *(Anbefalt)*

Dashbordkortet fra veileder C, kapittel 5, fylles ut slik:

| Felt | For en Marimo-app |
|---|---|
| Verktøy | Marimo-dashboard i Dapla Lab. Repo og filnavn i `dashboards/` |
| Datakilder | Sti i teamets bøtte, og hvilket produksjonsløp som lager filene |
| Oppdatering | Når produksjonsløpet skriver nye filer. Appen leser det som ligger der |
| Tilgang | Team og tilgangsgruppe |
| Forvalter | Den som kan endre koden og har tilgang til teamet |

**Endringer** *(Anbefalt)*

Endringer gjøres i en gren og flettes inn etter gjennomgang, slik som annen kode i statistikkproduksjonen. Da kan noen andre enn utvikleren se hva som er endret, og det er lett å gå tilbake.

## 8 Når Marimo ikke er riktig valg

- **Koden er skrevet i R.** Marimo støtter Python og SQL, ikke R. R-miljøer bør se på andre løsninger, som Shiny (veileder C, kapittel 4).
- **Brukerne er utenfor teamet,** for eksempel allmennheten eller hele SSB. Se kapittel 6 og veileder E.
- **Dashbordet er en fast rapport som skal sendes til ledere.** Da passer ofte et BI-verktøy bedre (veileder C, kapittel 4).
- **Ett godt diagram svarer på spørsmålet.** Da trengs ikke en app.

## Vedlegg F1 Mal for en app-fil

```python
# /// script
# requires-python = ">=3.12"
# dependencies = ["marimo", "polars", "altair"]
# ///

import marimo

app = marimo.App(width="medium")


@app.cell
def _():
    import marimo as mo
    import polars as pl
    import altair as alt
    return alt, mo, pl


@app.cell
def _(mo):
    mo.md("""
    # Tittel som sier hva dashbordet viser

    Ingress: hva tallene er, og hvor ferske de er.
    """)
    return


@app.cell
def _(pl):
    # Innlesing: én gang, fra fast sti i teamets bøtte
    data = pl.read_parquet("/buckets/<team>/<sti>/<fil>.parquet")
    return (data,)


@app.cell
def _(mo):
    # Valgene, med standardvisningen som startverdi
    aar = mo.ui.dropdown(options=["2024", "2025"], value="2025", label="År")
    aar
    return (aar,)


@app.cell
def _(aar, data, pl):
    # Beregninger som avhenger av valgene
    utvalg = data.filter(pl.col("aar") == aar.value)
    return (utvalg,)


@app.cell
def _(alt, utvalg):
    # Visningen
    alt.Chart(utvalg.to_pandas()).mark_bar().encode(x="verdi", y="kategori")
    return


@app.cell
def _(mo):
    mo.md("Kilde: SSB, tabell XXXXX. Sist oppdatert: dd.mm.åååå. Kontakt: …")
    return


if __name__ == "__main__":
    app.run()
```

> **Til avklaring:** Sti-formatet mot `/buckets` i malen må kontrolleres mot Dapla-manualen.

## Vedlegg F2 Kommandoer

| Kommando | Hva den gjør |
|---|---|
| Ctrl/Cmd + J | Åpner utviklerpanelet med terminal i edit-modus |
| `git` | Versjonskontroll fra terminalen |
| `ssb-marimo docs` | Gjør dokumentasjonen klar for KI-agenten |
| `opencode` | Starter KI-agenten |
| `ssb-marimo html` | Lager HTML-visning med SSB-tema |
| `uv run <fil>.py` | Kjører appen med pakkene som er listet i filen |

## Til avklaring med Seksjon for dataplattform

1. Hvordan bør data leses fra `/buckets`: med `fsspec` og `DirFileSystem`, eller direkte med Polars? Er stien i vedlegg F1 riktig?
2. Finnes det et anbefalt figurbibliotek eller et SSB-tema for figurer?
3. Gjelder SSB-temaet også appene i run-modus?
4. Er KI-støtten bare i testmiljøet, og hvilke data kan agenten se?
5. Kan en app deles med noen utenfor teamet?
6. Er HTML-visningene statiske, med tallene inne i filen, og hva kan de da brukes til?
7. Er tjenesten i produksjon, eller fortsatt i test?
8. Hva viser de tre eksempelappene i ssb-marimo-dashboards, og bør veilederen vise til dem?
