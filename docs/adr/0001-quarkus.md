# ADR-0001: Java 25 in Quarkus kot ogrodje storitev

Status: sprejeto
Datum: 2026-10-24

## Kontekst

BonRadar je sestavljen iz več strežniških storitev (REST API), ki jih razvija majhna študentska ekipa (2) pri predmetu PRPO. Potrebujemo enoten jezik, ogrodje in orodje za gradnjo, da so storitve zgrajene enako. Tako lahko vsak član dela na svoji storitvi, gradnja pa se lokalno in v CI obnaša enako.

## Odločitev

Vse storitve uporabljajo:

- **Java 25 LTS** (Eclipse Temurin), enako lokalno, v CI in v sliki vsebnika;
- **Quarkus 3.40 LTS** (Quarkus REST, ArC/CDI, SmallRye) v načinu JVM;
- standarde **Jakarta EE 11** (`jakarta.*`, predvsem Jakarta REST, CDI, Bean Validation) in **MicroProfile** (Config, OpenAPI, REST Client, Health);
- **Maven** (3.9 ali novejši) prek Maven Wrapper (`./mvnw`) za gradnjo in upravljanje odvisnosti.

## Posledice

- \+ Vse storitve imajo enako strukturo in orodja; prehod med storitvami je preprost.
- \+ Quarkus ima hiter zagon, majhno porabo pomnilnika in Dev Services (npr. PostgreSQL v testih brez ročne nastavitve), kar pomaga pri vsebnikih in Kubernetesu.
- \+ Koda temelji na standardih (Jakarta EE, MicroProfile), zato znanje in koda nista vezana le na eno ogrodje.
- − Quarkus zahteva indeks razredov (Jandex) v knjižničnih modulih; brez njega CDI ne najde zrn.
- − Ekipa mora slediti verzijam Quarkus LTS in Jave 25; vsi morajo imeti nameščen JDK 25.
