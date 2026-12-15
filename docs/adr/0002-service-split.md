# ADR-0002: Razrez sistema na tri storitve

Status: sprejeto
Datum: 2026-12-14

## Kontekst

BonRadar za iskanje kosila združi dva zunanja vira: restavracije s študentsko prehrano (StudentMeal) in javni prevoz (LPP). Uporabnik poda izhodišče (in po želji drugačen cilj), čas odhoda in koliko časa ima. Sistem vrne najbližje odprte restavracije, do katerih pride in se vrne pravočasno. Predmet zahteva mikrostoritveno arhitekturo, pri kateri lahko vsak član ekipe razvija svojo storitev.

## Odločitev

Sistem razdelimo na tri storitve, vsako z eno odgovornostjo:

- **`koordinator`**: edina vstopna točka frontenda za iskanje. Pokliče `restavracije` za kandidate in `poti` za pot tja in nazaj. Preveri časovno okno in odprtost ob prihodu. Če je zadetkov premalo, zahteva naslednjo stran restavracij.
- **`restavracije`**: hrani podatke o restavracijah iz StudentMeal, jih sinhronizira ročno in periodično ter vrača seznam po zračni razdalji. `GET /api/v1/restaurants/{id}` kliče frontend neposredno.
- **`poti`**: izračuna eno pot A → B z LPP. Koordinator jo kliče dvakrat na restavracijo (tja in nazaj); batch endpointa ni.

## Posledice

- \+ Vsaka storitev ima jasno odgovornost in svojo pogodbo (OpenAPI); člani lahko delajo vzporedno.
- \+ Odvisnost od posameznega zunanjega API-ja je zaprta v eni storitvi.
- \+ Storitve se lahko nameščajo in skalirajo neodvisno.
- − Iskanje zahteva več omrežnih klicev (do dva klica `poti` na restavracijo). Zato koordinator klice izvaja vzporedno.
- − Spremembe pogodbe med storitvami zahtevajo usklajen vrstni red PR-jev (najprej ponudnik, nato odjemalec).

## Alternative

- **Ena storitev (monolit)**: preprostejša, a ne izpolnjuje zahteve predmeta in ne omogoča ločenega razvoja.
- **Dve storitvi (logika iskanja v `restavracije`)**: manj klicev, a `restavracije` bi bila odvisna od LPP in bi imela dve odgovornosti.
