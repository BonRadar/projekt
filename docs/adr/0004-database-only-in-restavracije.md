# ADR-0004: Baza samo v storitvi restavracije

Status: predlagano
Datum: 2026-12-14

## Kontekst

Od treh storitev (ADR-0002) le `restavracije` hrani podatke, ki jih je smiselno shraniti: podatke o restavracijah iz StudentMeal, ki se redko spreminjajo. `poti` za vsak izračun potrebuje sveže podatke LPP glede na čas odhoda. `koordinator` le združuje odgovore drugih dveh storitev.

## Odločitev

- **`restavracije`** ima bazo **PostgreSQL**. Baza je predpomnilnik StudentMeal API-ja in se polni s sinhronizacijo. Shemo upravlja **Liquibase**, Hibernate jo le preveri (`validate`).
- **`koordinator`** in **`poti`** sta **brez baze in brez stanja**.

## Posledice

- \+ Storitvi brez stanja sta preprosti za zagon, skaliranje in Kubernetes (več replik brez deljenega stanja).
- \+ Iskanje restavracij po razdalji in paginacija tečeta v bazi, ne pri vsakem klicu StudentMeal.
- \+ Manj infrastrukture: en PostgreSQL namesto treh.
- − Podatki o restavracijah so lahko zastareli do naslednje sinhronizacije.
- − `poti` ob vsakem klicu kliče LPP; ob nedelovanju LPP vrne napako, ker nima predpomnilnika.

## Alternative

- **Baza v vsaki storitvi**: `poti` in `koordinator` bi hranila podatke brez prave potrebe.
