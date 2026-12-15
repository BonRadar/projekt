# C4 – Kontekst sistema BonRadar

## Namen sistema

BonRadar je aplikacija, namenjena študentom, ki želijo med predavanji najti primerno restavracijo s študentsko prehrano na bone. Študent poda izhodišče (in po želji drugačen cilj, npr. drugo fakulteto), čas odhoda in koliko časa ima. BonRadar vrne najbližje odprte restavracije, do katerih pride z javnim prevozom in se pravočasno vrne, skupaj s predlogom poti.

## Udeleženci in zunanji sistemi

- **Študent:** prek spletnega odjemalca išče primerne restavracije in pot do njih.
- **BonRadar:** sistem, ki združi podatke o restavracijah in javnem prevozu ter predlaga restavracije in poti. Sestavljen je iz spletnega odjemalca in treh storitev (glej [vsebnike](containers.md)).
- **StudentMeal (zunanji sistem):** podatki o restavracijah s študentsko prehrano (lokacija, odpiralni čas, ponudba).
- **LPP (zunanji sistem):** vozni redi in povezave mestnega javnega prevoza v Ljubljani.

## Diagram konteksta

```mermaid
flowchart TD
    S["Študent<br/>[oseba]"]
    B["BonRadar<br/>[programski sistem]<br/>spletni odjemalec + storitve"]
    SM["StudentMeal<br/>[zunanji sistem]"]
    LPP["LPP<br/>[zunanji sistem]"]

    S -->|"išče kosilo: lokacija, čas, razpoložljive minute"| B
    B -->|"predlog restavracij in poti"| S
    B -->|"bere podatke o restavracijah<br/>HTTPS/JSON"| SM
    B -->|"bere vozne rede in poti<br/>HTTPS/JSON"| LPP
```

## Meje sistema

StudentMeal in LPP nista del BonRadarja. Sta zunanja vira podatkov, na katera sistem nima vpliva. Zato mora BonRadar ob njuni nedosegljivosti vrniti jasno napako.
