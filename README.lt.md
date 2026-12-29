# Redmi Note 6 Pro kaip „Home Assistant“ serveris

**Peržiūrai skirtas eksperimentinis projekto juodraštis.** [English – pagrindinė instrukcija](README.md)

Nepanaudotas „Redmi Note 6 Pro“ (kodinis pavadinimas **tulip**) gali tapti nedideliu ARM64 Linux serveriu. Projekte naudota „Nura“ (anksčiau postmarketOS), Docker, Home Assistant Container, USB „Sonoff“ Zigbee koordinatorius ir telefone palikta baterija.

## Ką reikia žinoti

- **Nesupainioti modelio.** Tai „Redmi Note 6 Pro“, ne bet kuris „Redmi Note 6“. Fastboot turi rodyti `product: tulip`.
- **Atrakinimas ir diegimas į vidinę atmintį ištrina duomenis.** Pirmiausia kopijos ir atkūrimo planas. Bandomasis paleidimas iš SD kortelės yra grįžtamesnis.
- **Nereikia pradėti nuo elektronikos.** Pirmiausia paleiskite HA per Wi-Fi su įprastu įkrovikliu. USB host + išorinis maitinimas yra pažengusiųjų eksperimentas, ne būtina dalis.
- **Neforsuokite baterijos krovimo.** Programinis VBUS išjungimas nėra aparatinė izoliacija visais gedimų režimais. Neatidarinėkite ir nekeiskite baterijos, nekelkite maitinimo įtampos ir neapeikite apsaugų.
- Į viešą projekto failų kopiją neįtraukti svetimų boot/initramfs atvaizdai, privačios HA/ZHA kopijos, slaptažodžiai, tinklo identifikatoriai ar raktai. Atvaizdus reikia pasidaryti savo telefonui.

## Nuosekli eiga

### 1. Paruošimas ir laikinas paleidimas

Turėkite veikiantį telefoną su sveika baterija, įprastą USB duomenų laidą, 16 GB ar didesnę microSD (jos turinys bus perrašytas), kompiuterį su Linux arba tinkamai veikiančiu WSL2. Perskaitykite [oficialią Xiaomi atrakinimo procedūrą](https://www.mi.com/global/unlock/) ir [Nura tulip wiki](https://wiki.nura.eco/wiki/Xiaomi_Redmi_Note_6_Pro_%28xiaomi-tulip%29).

Sukurkite Nura atvaizdą pagal [tikslų diegimo skyrių](docs/installation.md#1-prepare-nura). Bandyta pmbootstrap 3.13.1, systemd-edge, `xiaomi-tulip`, ARM64, console, systemd. Atvaizdą įrašykite į PATIKRINTĄ SD kortelę („Rufus“ raw/DD). Fastboot režime patikrinkite:

```sh
fastboot devices
fastboot getvar product
fastboot getvar unlocked
fastboot getvar partition-size:boot
```

Vienas pasirinktas įrenginys, tulip, unlocked, patvirtinta atvaizdo kontrolinė suma. Tik tada atlikite laikiną `fastboot boot boot.img` savo atvaizdu. Android boot skaidinio dar neperrašykite.

### 2. Ryšys, SSH, vidinė atmintis

Pagal [SSH ir Wi-Fi instrukcijas](docs/installation.md#2-establish-ssh-and-wi-fi) nustatykite USB tinklą, SSH raktą, patikrinkite tikrą root skaidinį ir prisijunkite prie savo namų Wi-Fi. Slaptažodį suveskite į terminalo `--ask` laukelį, o ne į pokalbį. Išsaugokite DHCP rezervaciją savo maršrutizatoriuje.

Kai laikina sistema įrodyta, [eMMC diegimas](docs/installation.md#3-internal-emmc-installation-optional-destructive) yra atskiras, duomenis naikinantis žingsnis. Būtina patikrinti jūsų pačių telefoną, skaidinių dydžius ir tris tarpusavyje suderintus atvaizdus. Nepainiokite SD ir eMMC. Svarbu, kad diegimo/boot atvaizdai priklausytų tam pačiam jūsų build. Sustokite po bet kurios Fastboot klaidos.

### 3. Home Assistant

[Docker ir HA diegimo skyriuje](docs/installation.md#4-home-assistant-container-ordinary-charger) rasite tikslias komandas, imidžo digest, vietinio tinklo ir ugniasienės aptarimą. Šiame projekte bandyta 2026.12.3 ARM64 versija. Nenaudokite nepatikrintų arba neprižiūrimų internetui atvertų senų paketų. Per naršyklę atidarykite `http://<TELEFONO_LAN_IP>:8123`, prisijunkite ir patikrinkite, ar serveris veikia be kompiuterio. Pasidarykite aktualią privačią HA atsarginę kopiją.

**Šiame etape galima sustoti:** jau turite veikiantį paprastą HA serverį.

### 4. Pažengusiesiems: USB host ir Zigbee

Perskaitykite [branduolio ir maitinimo vadovą](docs/kernel-and-power.md). Pateikta Linux 7.2.15-sdm660 sink-only šaltinio pataisa, konfigūracija ir reikalingų modulių kompiliavimo eiga. Viešo juodraščio pataisa su abiem VBUS mazgais disabled dar turi būti naujai sukompiliuota ir išbandyta. Tik savo boot atvaizdas, atitinkami moduliai, initramfs ir root identifikatoriai. Pirmenybė laikinam paleidimui, ne Flash.

Tik po kvalifikuotos fizinės maitinimo patikros galima svarstyti bendrą USB duomenų/maitinimo variantą. Pradinėje prototipo versijoje naudotas SR240. 2026-12-28 savininkas pašalino šį papildomą diodą ir stebėjo geresnį įkrovimo balansą, nekeisdamas sink-only branduolio. Tai vieno įrenginio eksperimentinis rezultatas, ne rekomendacija pašalinti atgalinės srovės apsaugą. Paleidimo (iki Linux), gedimo ir atgalinės srovės režimai dar fiziškai nepatikrinti. Žr. [atnaujintą maitinimo aprašą](docs/kernel-and-power.md#2026-12-28-update-reference-cable-without-sr240). Prieš bet kokį telefono ar branduolio atnaujinimą savadarbį Y laidą atjungti. Nekelti 5 V maitinimo ir neversti krauti didesne srove.

[Zigbee ir paleidimo automatika](docs/operations.md) pateikia neutralius sistemos tarnybų pavyzdžius, konfigūruojamą coordinator by-id kelią ir komandų patikras. Tiksliame prototipe po perkrovimo buvo grąžintas host režimas ir startavo HA. Po trumpo Sonoff ir Wi-Fi pertrūkio valdymas grįžo savaime. Parametrizuoti vieši scenarijai dar nediegti originale; patikrinkite savo konfigūraciją prieš įdiegdami.

## Patikros ir saugumas

Vadovaukitės [bandymų rezultatais ir ribomis](docs/validation.md). Vien HTTP 200 ar aktyvi `systemd` tarnyba neįrodo Zigbee ryšio. Patikrinkite fizinį ne kritinio įrenginio atsaką, temperatūrą, ilgalaikį baterijos balansą. Neskubėkite iš naujo poruoti visų įrenginių.

Išsaugokite boot atvaizdą, suderintus modulius, DTB, initramfs, šaltinius, paleidimo failus ir SHA-256 manifestą privačiai už telefono ribų. Naujausios HA ir ZHA tinklo kopijos yra atskira užduotis; atkūrimo raktus saugokite atskirai.

Jei naudojate AI pagalbininką, perduokite jam [AGENTS.md](AGENTS.md) ir atitinkamą vadovo skyrių. Net ir dirbant su AI, patvirtinimas prieš duomenų ištrynimą, fizinės patikros ir realus rezultato verifikavimas būtini. Lietuviška santrauka veda į detalius angliškus skyrius, kad abi versijos nesiskirtų techniniais faktais.
