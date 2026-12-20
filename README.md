# Ola’s tegnebok

Fargeleggingsapp for små barn med anleggsmaskiner. Forsiden er et bibliotek med alle tegningene; hjem-knappen på tegneflaten går tilbake dit. Tre verktøy: fyll, fargestift og magisk tusj (holder seg innenfor delen der streken starter).

## Publisering med GitHub Pages
1. Legg filene i roten av repoet og push til `main`.
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)`.
3. Appen blir tilgjengelig på `https://<brukernavn>.github.io/<repo>/`.

## Installere på iPad
Åpne adressen i Safari → Del → **Legg til på Hjem-skjerm**.

## Oppdatere
Endre filene, push, og øk versjonsnummeret i `sw.js` (`fargelegg-v1` → `fargelegg-v2`).
Appen henter da ny versjon neste gang den åpnes med nett.

## Egne tegninger (voksenmeny)
Trykk hengelåsen øverst til høyre i biblioteket (vises bare på github.io-adressen).

Første gang på en enhet:
1. Lag en GitHub-nøkkel: github.com → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token.
   - Repository access: *Only select repositories* → **Fargelegg**
   - Repository permissions: **Contents: Read and write**
2. Velg PIN (4–8 sifre) og lim inn nøkkelen. Nøkkelen lagres kryptert med PIN-en, bare på den enheten.

Opplastede bilder gjøres om til rene svarte streker og lagres i `tegninger/` sammen med `tegninger/index.json`.
De blir synlige for alle etter at GitHub Pages har bygget siden på nytt (vanligvis 1–2 minutter, opptil ca. 10 minutter med mellomlagring).

Merk: PIN-en stopper barnet og andre på samme enhet. Den virkelige sikkerheten er at nøkkelen aldri ligger i koden.
