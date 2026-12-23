# ADR-0005: Vozni red LPP v `poti` iz datoteke GTFS, v pomnilniku

Status: predlagano
Datum: 2026-12-23

## Kontekst

`poti` mora izračunati pot A → B za čas odhoda, ki ga poda odjemalec (ADR-0002). LPP podatke ponuja na dva načina (https://data.lpp.si/doc/):

- **klici REST** za postaje, proge, vozne rede in prihode. Vozni red postaje je podan le relativno glede na trenutni čas in ne pove, kateri odhod pripada kateri vožnji;
- **datoteka GTFS** (`/api/gtfs/feed.zip`) s postajami, progami in časom na vsaki postaji za vsako vožnjo, za približno mesec dni vnaprej.

Koordinator kliče `poti` dvakrat za vsako restavracijo, zato število klicev na LPP na en zahtevek vpliva na odzivni čas.

## Odločitev

- `poti` vir podatkov je **datoteka GTFS**. Prenese jo ob zagonu in jo nato periodično osvežuje.
- Vozni red hrani **v pomnilniku**. Baze nima.
- Izračun poti med zahtevkom ne kliče LPP.

Ta ADR nadomešča posledico iz ADR-0004, da `poti` ob vsakem klicu kliče LPP in nima predpomnilnika. Odločitev ADR-0004, da je `poti` brez baze, ostane v veljavi.

## Posledice

- \+ Časi odhodov in prihodov so točni za vsak `departAt` v obdobju, ki ga pokriva datoteka.
- \+ Izračun ni odvisen od trenutne odzivnosti LPP. Ob neuspešni osvežitvi storitev uporablja zadnje prenesene podatke.
- − Večja poraba pomnilnika (`stop_times.txt` ima nerazpakiran približno 260 MB). Vsaka replika hrani svojo kopijo.
- − Zagon je daljši. Storitev ni pripravljena (readiness), dokler podatki niso naloženi.
- − Vozni red ne vsebuje zamud.
- − Za `departAt` zunaj obdobja datoteke storitev poti z avtobusom ne more izračunati.

## Alternative

- **Klici REST ob vsakem zahtevku**: majhna poraba pomnilnika, a več klicev na zahtevek, trajanje vožnje le ocenjeno in `departAt` omejen na bližino trenutnega časa.
- **GTFS v bazi**: za podatke, ki se le berejo in zamenjajo v celoti, doda PostgreSQL in migracije, iskanje poti pa je v SQL zahtevnejše.
