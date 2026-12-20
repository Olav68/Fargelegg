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
