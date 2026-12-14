# C4 – Vsebniki sistema BonRadar

Drugi nivo C4: iz katerih vsebnikov (aplikacij in baz) je sestavljen BonRadar in kako komunicirajo. Kontekst sistema je v [context.md](context.md).

## Vsebniki

| Vsebnik | Tehnologija | Odgovornost |
|---|---|---|
| **Spletni odjemalec** | Angular (mejnik M5) | uporabniški vmesnik za iskanje in prikaz restavracij in poti |
| **koordinator** | Java 25, Quarkus | edina vstopna točka za iskanje; kliče `restavracije` in `poti`, preveri časovno okno in odprtost ob prihodu; brez stanja |
| **restavracije** | Java 25, Quarkus | podatki o restavracijah, sinhronizacija s StudentMeal, seznam po zračni razdalji s paginacijo |
| **PostgreSQL** | PostgreSQL 18, shema z Liquibase | predpomnilnik podatkov StudentMeal; uporablja ga samo `restavracije` |
| **poti** | Java 25, Quarkus | izračun ene poti A → B z LPP; brez stanja |

Razrez na storitve je utemeljen v [ADR-0002](../adr/0002-service-split.md), baza samo v `restavracije` pa v [ADR-0004](../adr/0004-database-only-in-restavracije.md).

## Diagram vsebnikov

```mermaid
flowchart TD
    S["Študent<br/>[oseba]"]

    subgraph BR["BonRadar"]
        FE["Spletni odjemalec<br/>[Angular]"]
        K["koordinator<br/>[Quarkus]"]
        R["restavracije<br/>[Quarkus]"]
        DB[("PostgreSQL<br/>[baza]")]
        P["poti<br/>[Quarkus]"]
    end

    SM["StudentMeal<br/>[zunanji sistem]"]
    LPP["LPP<br/>[zunanji sistem]"]

    S -->|"uporablja<br/>HTTPS"| FE
    FE -->|"iskanje restavracij<br/>REST/JSON"| K
    FE -->|"podrobnosti restavracije<br/>GET /v1/restaurants/{id}"| R
    K -->|"najbližje restavracije, po straneh<br/>GET /v1/restaurants"| R
    K -->|"pot tja in nazaj (2 klica na restavracijo)<br/>GET /v1/routes"| P
    R -->|"bere in piše<br/>JDBC"| DB
    R -->|"sinhronizacija (ročna in periodična)<br/>HTTPS/JSON"| SM
    P -->|"vozni redi in povezave<br/>HTTPS/JSON"| LPP
```

## Opombe

- Vse storitve so v svojem repozitoriju in vključene v korenski repozitorij kot git submoduli ([ADR-0003](../adr/0003-root-repository-with-submodules.md)).
- Vsi endpointi storitev so pod `/v1`. Natančne pogodbe so v `openapi.yaml` posamezne storitve.
- `koordinator` in `poti` sta brez stanja, zato ju je mogoče poljubno replicirati.
