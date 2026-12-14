# ADR-0003: Korenski repozitorij in storitve kot git submoduli

Status: sprejeto
Datum: 2026-12-14

## Kontekst

Vsaka storitev (ADR-0002) ima svojo kodo, CI, `Dockerfile` in pogodbo. Ekipa potrebuje tudi skupno mesto za dokumentacijo, ki zadeva celoten sistem (ADR-ji, diagrami C4, sekvenčni diagram in tabela vseh endpointov), in za zagon celotnega sistema.

## Odločitev

- Vsaka storitev (`koordinator`, `restavracije`, `poti`) ima **svoj repozitorij** s svojim `main`, CI in pravili za PR.
- **Korenski repozitorij `projekt`** hrani skupno dokumentacijo (`docs/adr/`, `docs/c4/`, `docs/api.md`) in skupni `compose.yaml`. Storitve vključuje kot **git submodule**.
- Koda se spreminja samo v repozitoriju storitve. Koren se spreminja le za dokumentacijo, skupni compose in premik kazalca submodula. Kazalec se premakne z ločenim PR `chore(submodules): bump <storitev>`, da koren vedno kaže na zelen `main` storitve.

## Posledice

- \+ Vsaka storitev ima neodvisen CI, zgodovino in pravila za PR; spremembe ene storitve ne sprožijo gradnje drugih.
- \+ Celoten sistem se klonira z enim ukazom (`git clone --recurse-submodules`) in zažene s skupnim compose.
- \+ Skupne odločitve so na enem mestu.
- − Submoduli zahtevajo disciplino: delo na veji in ločen PR za premik kazalca.
- − Sprememba, ki zadeva več storitev, je več PR-jev v več repozitorijih.

## Alternative

- **Monorepo** (vse storitve v enem repozitoriju): preprostejše usklajevanje, a skupen CI in skupna pravila za vse storitve.
- **Ločeni repozitoriji brez korena**: ni skupnega mesta za dokumentacijo in zagon celotnega sistema.
