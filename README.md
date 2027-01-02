# BonRadar


## Osnovna ideja aplikacije

Študenti se pogosto srečujemo z vprašanjem, kam na kosilo med dvema predavanjema. Pri tem moramo uskladiti vozne rede javnega prevoza z odpiralnim časom restavracij, ki ponujajo študentsko prehrano na bone, hkrati pa upoštevati tudi svoje želje. Poleg tega moramo paziti, da se pravočasno vrnemo na naslednje predavanje.

**BonRadar** združuje informacije o lokaciji študenta, javnem prevozu in restavracijah, ki ponujajo študentsko prehrano na bone. Na podlagi razpoložljivega časovnega okna in uporabnikovih preferenc prikaže primerne možnosti za kosilo ter predlaga ustrezne avtobusne povezave. Tako študentom olajša načrtovanje obrokov med predavanji in jim pomaga, da se pravočasno vrnejo k študijskim obveznostim.

## Zahteve
- Java 25 ali novejša
- Maven 3.9 ali novejši
- Docker z Docker Compose

## Prenos

Mikrostoritve in spletni odjemalec so git submoduli:

```shell
git clone --recurse-submodules https://github.com/BonRadar/projekt.git
cd projekt
# če je repozitorij že prenesen
git submodule update --init
```

## Lokalni zagon celega sistema

```shell
cp .env.example .env    # v .env nastavi geslo za podatkovno bazo
docker compose up -d --build
```

| Del | Naslov |
|---|---|
| spletni odjemalec | http://localhost:4200 |
| `restavracije` | http://localhost:8081/q/swagger-ui in `/api/v1/...` |
| `poti` | http://localhost:8082/q/health |

`koordinator` še ni implementiran, zato ga nadomešča začasna storitev in iskanje kosila vrne napako. Pregled restavracij deluje, ko se baza napolni s podatki.

Ustavitev: `docker compose down` (z `-v` se izbriše tudi baza).

## Dokumentacija

- [kontekst](docs/c4/context.md) in [vsebniki](docs/c4/containers.md) sistema (C4)
- [odločitve o arhitekturi](docs/adr/)
