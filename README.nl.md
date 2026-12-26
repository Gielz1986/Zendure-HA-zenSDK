#  Zendure Home Assistant Integratie

![Preview](Images/NL-Dashboard-290526.gif) <br>
<a href="https://github.com/Gielz1986/Zendure-HA-zenSDK/wiki/NL-%E2%80%90-Beschikbare-entiteiten">
Ga naar de uitleg over alle entiteiten en het dashboard
</a>

<br>

**Om in slechts 2️⃣ simpele stappen je batterij volledig lokaal werkend te krijgen in Home Assistant.**

Gebaseerd op de zenSDK RESTful API voor Home Assistant. Deze package maakt lokaal verbinding met één **Zendure Solarflow 2400 (AC, AC+ of AC Pro) / Zendure Solarflow 1600 AC+ / Zendure Solarflow 800 (Pro(2) of Plus) / Zendure Solarflow 3000 Mix AC+ / Zendure Solarflow 4000 Mix (AC+ of Pro)**. Perfect voor iedereen die zijn batterij **100% lokaal** en volledig onder eigen controle wil draaien in Home Assistant. Inmiddels zijn er **11 voorgeprogrammeerde modussen**  — van heerlijk NOMen op basis van de grote vuurbal tot energieboer spelen met dynamisch handelen voor een paar stuivers.

Voor deze integratie zijn diverse uitbreidingen beschikbaar, waaronder ondersteuning voor meerdere omvormers en oudere modellen zoals de SolarFlow Hyper 2000. Zie [Integratie add-ons](#-optioneel-integratie-add-ons) voor een volledig overzicht.

De standaardinstallatie gebruikt REST. Voor een SolarFlow 1600 AC+ met één batterijpakket is er een [experimentele MQTT + REST-installatie](#optionele-mqtt--rest-installatie).

Vind je dit project nuttig en wil je verdere ontwikkeling supporten? <br>
Trakteer mij op een kopje koffie ☕️ en volg deze GitHub repository ⭐⭐⭐.

<a href="https://www.buymeacoffee.com/gielz" target="_blank">
  <img src="https://github.com/Gielz1986/Zendure-zenSDK-HA/blob/main/Images/bmc.png?raw=true" width="120" alt="Buy Me a Coffee">
</a><br><br>


## 1️⃣ Entiteiten beschikbaar maken

#### ℹ️ Benodigde hardware

- Homewizard P1 (of een andere P1/CT-meter die data per seconden levert (+watt afname / -watt teruglevering).
- één Solarflow 2400 (AC, AC+ of AC Pro) / Solarflow 1600 AC+ / Solarflow 800 (Pro(2) of Plus) / Solarflow 3000 Mix AC+ / Solarflow 4000 Mix (AC+ of Pro).
- Of meerdere dezelfde omvormers in combinatie met de [Node-RED proxy van Gast777](https://github.com/gast777/Zendure-zenSDK-proxy)

---

### #️⃣ Configuratie en herstart

1. Zorg ervoor dat **HEMS is uitgeschakeld** in de Zendure-app.
2. Plaats [Zendure_gielz1986_nl.yaml](./Dutch%20(NL)%20Integration/packages/zendure_gielz1986_nl.yaml) uit de map packages van GitHub in de map packages van Home Assistant. Mocht de map packages niet bestaan maak deze dan aan. Gebruik je een HomeWizard P1, plaats dan ook [homewizard_p1_rest_nl.yaml](./Dutch%20(NL)%20Integration/optional/homewizard_p1_rest_nl.yaml) uit de map optional. Anders sla je dit bestand over.
3. Maak nu een **backup** van je `configuration.yaml`.
4. Pas daarna je `configuration.yaml` aan door de onderstaande regel toe te voegen.

```
homeassistant:
  packages: !include_dir_named packages
```

| ![Preview](Images/packages2.png) |
|-----------------------------------|

5. Herstart Home Assistant.
6. Optioneel kun je nu het plug-n-play dashboard aanmaken [Ga naar Plug-N-Play Dashboard](#-optioneel-plug-n-play-dashboard). Of vul nu bij de onderstaande entiteiten in Home Assistant de juiste gegevens in en herstart Home Assistant nogmaals.
7. Ga naar [deel 2](#2️⃣-zendure-zensdk-gielz-automatisering) zodat je niet alleen data kunt uitlezen maar ook de batterij kunt aansturen met een enkele automatisering.

### Optionele MQTT + REST-installatie

MQTT levert de live batterijwaarden. De aangepaste automatisering leest `/properties/report` bij het opstarten van Home Assistant en daarna elke 30 seconden zolang ze is ingeschakeld. Zo leest ze onder meer de SOC-limiet en PV-status, die we niet via MQTT hebben gezien. De bestaande vijfsecondenregeling en REST-schrijfopdrachten blijven behouden. De waarden uit REST kunnen ongeveer 30 seconden achterlopen. De aansturing wacht als er 30 seconden geen update op een vereist MQTT-topic komt of als er geen geldig REST-rapport is. Schakel je de automatisering uit, dan stopt deze met REST-leesverzoeken naar de batterij. De HomeWizard P1-metingen staan in een apart optioneel package en worden onafhankelijk bijgewerkt als het is geïnstalleerd; de GitHub-versiecontrole blijft ongewijzigd.

**Wat is getest:** De overstap van REST, live MQTT-metingen, de REST-verversing om de 30 seconden en handmatig ontladen zijn getest op één SolarFlow 1600 AC+ met één batterijpakket. We hebben ook gecontroleerd dat de omvormer van de ontlaadstand terugschakelde naar de oplaadstand toen het handmatige vermogen van `-30 W` naar `+30 W` ging. Andere modellen, meerdere pakketten en proxy's zijn niet getest.

1. Configureer [MQTT in Home Assistant](https://www.home-assistant.io/integrations/mqtt/) met dezelfde broker als je Zendure en zet de batterij aan. Ga in Home Assistant naar **Instellingen → Apparaten & diensten → MQTT → Configureren**. Vul bij **Luisteren naar een topic** `Zendure/#` in en start het luisteren. Wacht op berichten zoals deze (de ID's zijn voorbeelden):
   - `Zendure/sensor/HEAD123/electricLevel` → `HEAD_ID` is `HEAD123`, het deel tussen `sensor/` en `/electricLevel`.
   - `Zendure/sensor/PACK456/PACK456_socLevel` → `PACK_ID` is `PACK456`, het deel na `sensor/`. Het staat ook direct vóór `_socLevel`; kopieer de ID maar één keer.

   Kopieer de ID's uit het **topic**, niet uit de berichtinhoud. Neem hoofdletters en kleine letters precies over. Zie je geen berichten, controleer dan of de batterij aanstaat en berichten naar dezelfde broker stuurt.
2. Maak buiten de map `packages` een reservekopie van je package en automatisering. Schakel de batterijautomatisering uit.
3. **Stap je over van REST?** Maak vóór de installatie van het MQTT-package een back-up van Home Assistant. Verplaats het oude REST-package uit de map `packages`, controleer de configuratie en herstart Home Assistant. Ga naar **Instellingen → Apparaten & diensten → Entiteiten**, selecteer alleen de oude Zendure REST-batterijsensoren die niet meer worden geleverd en verwijder de selectie (**Delete selected** in de Engelse interface). Laat HomeWizard en andere REST-sensoren ongemoeid. Zo komen de oorspronkelijke entiteits-ID's vrij voordat MQTT wordt geladen en blijven bestaande dashboards en automatiseringen werken met dezelfde ID's. Sla deze stap over bij een nieuwe installatie.
4. Download [mqtt_package_nl.yaml](./Dutch%20(NL)%20Integration/optional/mqtt_package_nl.yaml). Vervang alle vermeldingen van `HEAD_ID` en `PACK_ID` **alleen in het package**. Plaats het MQTT-package **in plaats van** het standaard REST-package in de map `packages` van Home Assistant. Laad niet beide packages. Gebruik je een HomeWizard P1, installeer dan ook [homewizard_p1_rest_nl.yaml](./Dutch%20(NL)%20Integration/optional/homewizard_p1_rest_nl.yaml); anders sla je dit bestand over. Python of een generator is niet nodig.
5. Controleer de configuratie en herstart Home Assistant. Vul het lokale IP-adres van de omvormer in bij **Zendure 2400 AC IP-adres** (`input_text.zendure_2400_ac_ip_adres`), of controleer het als het al is ingevuld. MQTT kan zonder dit adres waarden tonen, maar de REST-verversing en de aansturing hebben het wel nodig. Controleer of de batterijsensoren de verwachte entiteits-ID's gebruiken voordat je de aansturing inschakelt.
6. Plak [mqtt_automation_nl.yaml](./Dutch%20(NL)%20Integration/optional/mqtt_automation_nl.yaml) ongewijzigd in je bestaande batterijautomatisering, of maak bij een nieuwe installatie een automatisering aan. De automatisering leest de apparaat-ID's uit het package. Schakel **Zendure zenSDK (Gielz) MQTT** pas in na de controles hierboven. De aansturing wacht op een geldig REST-rapport en geldige MQTT-waarden. Schakel niet beide automatiseringen in.

**Zie je al ID's met `_2`?** Laat de batterijautomatisering uitgeschakeld, maak een back-up en verwijder de oude REST-sensoren in één keer zoals hierboven beschreven. Selecteer de vervangers met `_2` onder **Entiteiten** en kies de optie om hun entiteits-ID's opnieuw aan te maken (**Recreate entity IDs of selected** in de Engelse interface). Bevestig alleen als het voorbeeld precies de oorspronkelijke ID's toont. Wordt een ander ID voorgesteld, stel dan zelf het oorspronkelijke ID van die sensor in voordat je de aansturing inschakelt.

De MQTT-sensoren van de omvormer en het batterijpakket staan onder één apparaat: **Zendure SolarFlow 1600 AC+**. De apparaat-ID en het serienummer zijn gebaseerd op `HEAD_ID`. Het dashboard blijft de bestaande entiteits-ID's gebruiken. Met één batterijpakket blijven de ongebruikte batterijposities niet beschikbaar en verborgen op het dashboard. Het totale laadpercentage wordt bijgewerkt zodra de omvormer `electricLevel` publiceert, ook zonder REST-rapport of ingeschakelde automatisering.

**Terug naar REST:**

1. Schakel de batterijautomatisering uit en maak een back-up van Home Assistant. Verplaats het MQTT-package uit de map `packages` en zet het oorspronkelijke REST-package en de YAML van de automatisering terug. Controleer de configuratie en herstart Home Assistant terwijl de automatisering uitgeschakeld blijft.
2. Kijk bij **Instellingen → Apparaten & diensten → Entiteiten** of de herstelde REST-batterijsensoren ID's met `_2` hebben. Controleer per sensor of het oorspronkelijke ID bezet is door een oude **Template**-sensor uit het MQTT-package die niet meer wordt geleverd (**Not provided** in de Engelse interface). Selecteer en verwijder alleen die Template-sensoren die een oorspronkelijk ID bezet houden. Laat actieve sensoren, ruwe MQTT-sensoren en HomeWizard ongemoeid.
3. Selecteer de herstelde REST-sensoren met `_2` en kies de optie om hun entiteits-ID's opnieuw aan te maken (**Recreate entity IDs of selected** in de Engelse interface). Bevestig alleen als het voorbeeld precies de oorspronkelijke ID's toont die je dashboard en automatiseringen gebruiken. Annuleer anders en stel de juiste entiteits-ID's handmatig in. Controleer de oorspronkelijke ID's en de waarden op het dashboard voordat je de REST-automatisering inschakelt.

Neem bestanden met je echte apparaat-ID's niet op in Git.


---


<img  alt="image" src="https://github.com/user-attachments/assets/c395c122-3bc4-4969-99f1-28dbabf89a77" />
*plug-n-play dashboard

<br>
<br>

| Uitleg per configuratie item | |  
|-|-|
| **Configuratie (Basis)** | **Informatie**|  
| `zendure_2400_ac_ip_adres`       | **bijvoorbeeld 192.168.0.172** – In de Zendure app onder device Information. |  
| `homewizard_p1_ip_adres`    | **(Instellingsadvies: gebruik een Homewizard P1) bijvoorbeeld 192.168.0.192** – In de Homewizard app (lokale API aanzetten).  |  
| `zendure_2400_ac_standby_vertraging` | **(Instellingsadvies: 15 minuten) 5-30 minuten** – Geef hier aan hoe snel de omvormer 100% in standby gaat bij 0 activiteit. Dit voorkomt sluipverbruik van +/- 19 watt. | 
| `zendure_2400_ac_advies_instellingen_overnemen` | Zodra de batterij draait kun je met deze knop de onderstaande instellingsadviezen direct overnemen. | 
| **Configuratie (Opladen)** |**Informatie**|  
| `zendure_2400_ac_max_oplaadvermogen`    | **400 t/m 2400 watt** – Geef hier aan met hoeveel vermogen hij maximaal mag laden. Bij meerdere omvormers via Node-RED kan dit tot 7200 watt.  |  
| `zendure_2400_ac_opladen_starten_bij` | **(Instellingsadvies: -300 watt) -1000 t/m -80 watt** – hier geef je aan wanneer de batterij exact begint met opladen. Daarna balanceert de batterij naar 0 - de extra oplaadmarge.  | 
| `zendure_2400_ac_oplaadmarge` | **(Instellingsadvies: 50 watt) 0 t/m 250 watt** – Geef hier aan hoeveel minder je wilt meenemen tijdens opladen. Als je wat minder wilt opladen, in de zomer met voldoende opwek zou je dit zelfs op 200 kunnen zetten om import overdag 100% te voorkomen. (Zendure zelf hanteert hier 50 watt in HEMS).  | 
| **Configuratie (Ontladen)** |**Informatie**|  
| `zendure_2400_ac_max_ontlaadvermogen`    | **400 t/m 2400 watt** – Geef hier aan met hoeveel vermogen hij maximaal mag ontladen. Bij meerdere omvormers via Node-RED kan dit tot 7200 watt. |  
| `zendure_2400_ac_ontladen_starten_bij` | **(Instellingsadvies: 100 watt) 80 t/m 500 watt** – hier geef je aan wanneer de batterij exact begint met ontladen. Daarna balanceert de batterij naar 0 - de extra ontlaadmarge. | 
| `zendure_2400_ac_ontlaadmarge` | **(Instellingsadvies: 5 watt) 0 t/m 250 watt** – Geef hier aan hoeveel je extra wilt meenemen tijdens ontladen. Als je wat meer wilt ontladen dan noodzakelijk is. |
| **Configuratie (Laadpercentage)** |**Informatie**|  
| `zendure_2400_ac_soc_bescherming_uitgeschakeld`    | Vink dit aan om de dubbele SOC bescherming uit te schakelen. Wanneer de batterij onder het minimaal toegestaan laadpercentage zakt zal er niet meer automatisch bijgeladen worden. Er word gewacht tot de BMS (batterij management systeem) zelf actie onderneemt. |  
| `zendure_2400_ac_minimaal_toegestaan_laadpercentage` | **(Instellingsadvies: 10%) 5% t/m 50%** – Geef hier het minimaal toegestaan laadpercentage aan. | 
| `zendure_2400_ac_maximaal_toegestaan_laadpercentage` | **(Instellingsadvies: 100%) 70% t/m 100%** – Geef hier het maximaal toegestaan laadpercentage aan. Bij 100% vind er een SOC kalibratie plaats om het laadpercentage goed te kunnen inschatten. | 
| **Configuratie (PV)** |**Informatie**|  
| `zendure_2400_ac_pv_export_uitgeschakeld` | Vink dit aan om PV export uit te schakelen. Als de batterij vol is zal er niet langer energie geexporteerd worden van de verbonden zonnepanelen. | 
| **Configuratie (Optioneel)** |**Informatie**|  
| `afwijkende_p1_sensor` | **bijvoorbeeld `sensor.eigen_P1`** – je eigen afwijkende P1 sensor toevoegen waarbij +watt afname is en -watt teruglevering (vul je hier je eigen sensor in dan is deze altijd leidend). [Ga naar WIKI](https://github.com/Gielz1986/Zendure-HA-zenSDK/wiki/Global-and-NL-%E2%80%90-P1-CT-meters-(API's))) voor afwijkende P1/CT API's. |  
| `zendure_2400_ac_batterij_volgorde` | **bijvoorbeeld 1;5;3;4;2** – hiermee bepaal je zelf een afwijkende volgorde van de batterijen. De juiste volgorde bepaal je mede aan de hand van `sensor.zendure_2400_ac_batterij_serienummers` en de sticker op de batterij(en). Op deze manier zullen de batterijtemperaturen en het laadpercentage de juiste volgorde hebben zoals die van de batterij(en) in de stapel. | 
| **Configuratie (Dynamisch)** |**Informatie**|  
| `dynamisch_nordpool_sensor` | **bijvoorbeeld `sensor.nordpool_kwh_nl_eur_3_09_0`** – je eigen sensor van Nordpool (HACS) toevoegen. Wanneer je het Dynamisch Nordpool gedeelte in gebruik gaat nemen moet je voor dat je deze in gebruik neemt bij `dynamisch_handmatige_periode` en `dynamisch_handmatige_periode_morgen` even **unknown** weghalen. Hierna zal het dynamisch gedeelte werken. Alles wat in de forecast (morgen) gezet word zal overgenomen worden om 00:00 via de automatisering en verschijnen in vandaag. |  
| `dynamisch_export_correctie` | Stel het aantal cent in dat tijdens het exporteren wordt afgetrokken. Deze waarde wordt gebruikt in de spreadberekening. |
| `dynamisch_minimale_spread` | **bijvoorbeeld 25%** - Hiermee geef je aan vanaf hoeveel spread de batterij dynamisch gaat laden en opladen op hoog vermogen.  |  
| `dynamisch_15_minuten` | Vink dit aan wanneer je gebruik wilt maken van 15 minuten periodes.  |  
| **Configuratie (Dashboard)** |**Informatie**|  
| `help_tonen_op_dashboard` | Vink dit aan om de helpteksten te tonen bij de meest relevante onderdelen.  | 
| `pv_tonen_op_dashboard` | Vink dit aan om de verbonden (offgrid/mppt) PV te tonen op het dashboard.  |  
| `dynamisch_tonen_op_dashboard` | Vink dit aan om de dynamische sturing te tonen op het dashboard.  |  

---

## 2️⃣ Zendure zenSDK (Gielz) automatisering
De motor van alles: hij laadt slim op, ontlaadt slim, en zorgt dat alles samenwerkt. Kies uit 11 verschillende modi om hem precies zo te laten werken als jij wilt. Heb je bij het bovenstaande geen namen aangepast dan is het een kwestie van deze nieuwe automatisering aanmaken.

1. Maak een nieuwe automatisering aan.
2. Klik rechtsboven op **Bewerken in YAML**.
3. Plak de YAML-code uit het [Automation_nl.yaml](./Dutch%20(NL)%20Integration/automation_nl.yaml) bestand van deze GitHub.   
4. Sla op, en start de automatisering.

In de modus **Handmatig** betekent een positief vermogen opladen en een negatief vermogen ontladen. Dit geldt voor zowel de REST- als de MQTT-automatisering. Bij een wissel van `+50 W` naar `-50 W` of andersom verandert de richting ook als beide vermogenslimieten al op 50 W staan.

![Preview](Images/Automation1.gif)   
![Preview](Images/Automation2.gif) 

---

## ✅ Batterij mag aan de slag
Het moment is aangebroken: de batterij mag nu bewijzen dat hij meer is dan alleen een dure decoratie met kabels.

1. Open het plug-n-play dashboard of voeg de entiteit **Zendure 2400 AC Modus Selecteren** toe aan je eigen dashboard.
3. De modus zal op **Standby** staan.
4. Kies hier je gewenste modus om de **Zendure zenSDK (Gielz) automatisering** te activeren.
5. De batterij zal nu aan de slag gaan.

![Preview](Images/Modus-16022026.gif)  
<a href="https://github.com/Gielz1986/Zendure-HA-zenSDK/wiki/NL-%E2%80%90-Modussen">
Ga naar de uitleg over alle verschillende modussen
</a>


---

## 🔃 (Optioneel) Plug-N-Play Dashboard
Vanaf nu is het ook mogelijk om direct een volledig plug-n-play dashboard in gebruik te nemen.

1. Voor dit dashboard is [Apexcharts HACS](https://github.com/RomRider/apexcharts-card) vereist. En (optioneel) [Graphite HACS](https://github.com/TilmanGriesel/graphite).
2. Maak een nieuw leeg dashboard aan via links onderin op ⚙️ te klikken en ga dan naar **Dashboards**.
3. Klik vervolgens op **Dashboard toevoegen** en kies voor **leeg nieuw dashboard**.
4. Open het nieuwe dashboard.
5. Klik rechtsboven op de 3 puntjes en kies **Dashboard bewerken**
6. Klik rechtsboven op de 3 puntjes en kies **Ruwe configuratie-editor**.
7. Plak de YAML-code uit het [Dashboard_nl.yaml](./Dutch%20(NL)%20Integration/dashboard_nl.yaml) bestand van deze GitHub.
8. Sla op en het dashboard is volledig bruikbaar.
9. [Ga naar de WIKI](https://github.com/Gielz1986/Zendure-HA-zenSDK/wiki/NL-%E2%80%90-Beschikbare-entiteiten) om uitleg te krijgen over alle entiteiten.

![Preview](Images/Plug-N-Play-Dashboard.gif) 

---

## 🔃 (Optioneel) Integratie add-ons

Diverse gebruikers hebben aanvullende code ontwikkeld die direct met deze integratie werkt. Hieronder staan deze vermeld.

| Extra Add-ons | Use case |Informatie |
|-|-|-|
| [Node-RED proxy](https://github.com/gast777/Zendure-zenSDK-proxy) van [@gast777](https://github.com/gast777) | Meerdere omvormers in gebruik | Dan kun je dit uitbreiden met deze Node-RED proxy. Deze proxy zorgt ervoor dat alles binnen deze automatisering naadloos samenwerkt, waardoor meerdere identieke omvormers slim worden aangestuurd met een optimale vermogensverdeling.  |
| [Node-RED proxy (Hyper 2000)](https://github.com/twoenter/Zendure-zenSDK-Hyper-proxy) van [@twoenter](https://github.com/twoenter) | SolarFlow Hyper 2000 gebruiker | Dan kun je deze add-on gebruiken om Zendure Home Assistant (MQTT/Cloud) via een Node-RED-proxy te koppelen en gebruik te maken van alle functies van deze integratie. |
