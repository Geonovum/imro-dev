# Logische regels validatie Wro instrumenten overgangsrecht inclusief tijdelijke alternatieve maatregelen (TAM)
MVS 15 decembert 2026

Samenvatting wijziging:
Ten opzichte van de vorige versie (18 september 2025) zijn de logische regels gewijzigd voor: 

- **structuurvisie**: per 1-1-2027 blokkeren voor Gemeenten.

Per 1 januari 2027 moet elke gemeente beschikken over een omgevingsvisie. Dat is wettelijk verplicht op grond van het overgangsrecht van de Omgevingswet. De omgevingsvisie moet inhoudelijk voldoen aan de eisen van de wet. Daarnaast moet de visie technisch zijn opgesteld conform de STOP/TPOD-standaard.

LEES HIERONDER bij de kop STRUCTUURVISIE de volledige beschrijving voor de nieuwe regels vanaf 1 januari 2027. 

## Uitgangspunten

Validatieregels overgangsrecht inclusief TAM's zijn aanvullend op de huidige
validaties van IMRO, STRI etc., versies 2012, 2008 etc. om herlaad acties in
Ruimtelijkeplannen.nl te blijven ondersteunen na inwerkingtreden  van
de Omgevingswet op 1 januari 2024 en de wijziging van het Besluit elektronische publicaties (Bep) per 1 januari 2025. 

## Overgangsrecht Wro, inclusief TAM's, sinds inwerkingtreden Omgevingswet

Alle Wro instrumenten op alfabetische volgorde, inclusief het gebruik van TAM's.

### aanwijzingsbesluit

Onderdeel van het overgangsrecht: afmaken bestemmingsplan procedure na inwerkingtreden 
Omgevingswet. Dit plantype wordt ook door TAM gebruikt voor het Omgevingswet
instrument instructie. Validatieregels aangepast per 1-1-2025 aangepast ivm wijziging Bep 
TAM-instructie kan niet meer worden gebruikt voor het Rijk. Per 1-1-2026 geldt dit ook voor de provincies.

- nieuwe upload blokkeren voor zowel Rijk als Provincie per 1-1-2026.

### amvb

- nieuwe upload blokkeren per 1-1-2024.

### beheersverordening

- nieuwe upload blokkeren per 1-1-2024;
- tenzij vanaf 1-1-2024 plannaam= 'Chw bestemmingsplan [spatie][plannaam]' dan
    behandelen als plantype bestemmingsplan, namelijk: vanaf 1-1-2024 doorlaten
    als planstatus= 'vastgesteld' of 'geconsolideerd', anders upload blokkeren.

### bestemmingsplan

Onderdeel van overgangsrecht: afmaken bestemmingsplan procedure na inwerkingtreden 
Omgevingswet. Dit plantype wordt door TAM gebruikt voor het Omgevingswet
instrument omgevingsplan. Dit plantype als TAM-omgevingsplan kan al voor
inwerkingtreden Omgevingswet bekend gemaakt en beschikbaar gesteld via
Ruimtelijkeplannen.nl. Echter pas bij inwerkingtreding Omgevingswet kan de
vastgestelde versie van het TAM omgevingsplan worden beschikbaar gesteld via
Ruimtelijkeplannen.nl. Na 1 januari 2026 kan geen nieuw omtwerp TAM-omgevingsplan 
in procedure worden gebracht. Vaststellen en consolideren van een TAM-omgevingsplan 
is wel mogelijk na 01-01-2026.

- vanaf 1-1-2024 doorlaten als planstatus= 'vastgesteld' of 'geconsolideerd',anders upload blokkeren;
- tenzij vanaf 1-1-2024 plannaam= 'TAM-omgevingsplan[spatie][plannaam]';
- als plannaam= 'TAM-omgevingsplan[spatie][plannaam]' en planstatus ‘ontwerp’ blokkeren per 1-1-2026
 
### exploitatieplan

Onderdeel van overgangsrecht: afmaken bestemmingsplan procedure na inwerkingtreden 
Omgevingswet.

-   vanaf 1-1-2024 doorlaten als planstatus= 'vastgesteld' of 'geconsolideerd',
    anders upload blokkeren.

### gerechtelijke uitspraak

Geen Wro instrument. Wel IMRO2012: Uitspraken van de Raad van State en
gerechtelijke uitspraken met betrekking tot beschikbaar gestelde ruimtelijke
instrumenten worden door de bronhouder niet verwerkt in de ruimtelijke
instrumenten zelf, maar worden door de bronhouder van het instrument beschikbaar
gesteld naast het instrument. De Raad van State en de rechtbanken zijn zelf geen
bronhouder. Onderdeel van overgangsrecht: afmaken bestemmingsplan procedure na
inwerkingtreden  Omgevingswet

-   geen aanpassing validatieregels.

### inpassingsplan

Wro inpassingsplan is een bestemmingsplan dat alleen door het Rijk en provincie
kan worden gepubliceerd tot inwerkingtreden  Omgevingswet. De procedure moet worden kunnen
afgemaakt onder Wro na inwerkingtreding. Dit plantype wordt door TAM gebruikt
voor het Omgevingswet instrument projectbesluit. Door wijziging van het Bep per 1-1-2025 kan 
TAM niet meer worden gebruikt door het Rijk en de provincies per 1-1-2026.

- planstatus 'ontwerp' blokkeren per 1-1-2024
- per 1-1-2024 doorlaten als planstatus= 'vastgesteld', anders blokkeren';
- tenzij vanaf 1-1-2024 plannaam= 'TAM-projectbesluit[spatie][plannaam]';
- voor Rijk als plannaam= 'TAM-projectbesluit[spatie][plannaam]' en planstatus ‘ontwerp’ blokkeren per 1-1-2025.
- voor Provincie als plannaam= 'TAM-projectbesluit[spatie][plannaam]' en planstatus ‘ontwerp’ blokkeren per 1-1-2026. 

In de context van inpassingsplan tbv wijziging Bep en de TAM-projectbesluit:
Check of aan 1 van de volgende eisen is voldaan:
- Datum < ‘2024-01-01’
- Datum >= ‘2024-01-01’ en plannaam niet ‘TAM-projectbesluit ’ en planstatus = ‘vastgesteld’
- Datum tussen >= ‘2024-01-01' en 2025-01-01  en plannaam= 'TAM-projectbesluit’  
- Datum > ‘2025-01-01’ en plannaam= 'TAM-projectbesluit’ en verantwoordelijke is niet rijk.
- Datum > ‘2025-01-01’ en plannaam= 'TAM-projectbesluit’ en verantwoordelijke is Rijk en planstatus <> ontwerp.
- Datum > ‘2026-01-01’ en plannaam= 'TAM-projectbesluit’ en verantwoordelijke is Provincie en planstatus <> ontwerp.

### omgevingsvergunning

Wabo instrument. Opvolger in Ow: omgevingsvergunning voor een buitenplanse
omgevingsplanactiviteit (BOPA). Als gevolg van de complexiteit van het overgangsrecht is het niet mogelijk via validatie vast te stellen of een omgevingvsvergunning moet worden tegen gehouden of niet. 

-   geen aanpassing validatieregels.

### projectbesluit

Dit is een voormalig Wro instrument voor gemeenten, provincies en het Rijk; met inwerkingtreden van de Wabo per 1 okt 2012 is dit instrument in de Wro vervallen: wel in IMRO2008, vervallen in IMRO2012. Zie ook PRGB2008.

- nieuwe upload blokkeren per 1-1-2024.

### provinciale verordening

Dit plantype wordt door TAM gebruikt voor het Omgevingswet instrument omgevingsverordening.

- nieuwe upload blokkeren per 1-1-2024;
- tenzij vanaf 1-1-2024 plannaam= 'TAM-omgevingsverordening[spatie][plannaam]';
- als plannaam= 'TAM-omgevingsverordening[spatie][plannaam] en planstatus ‘ontwerp’ nieuwe upload blokkeren per 1-1-2026.

### reactieve aanwijzing

Dit plantype wordt door TAM gebruikt voor het Omgevingswet instrument reactieve interventie.

- nieuwe upload blokkeren per 1-1-2024;
- tenzij vanaf 1-1-2024 plannaam= 'TAM-reactieve interventie[spatie][plannaam]'.
- als plannaam= 'TAM-reactieve interventie[spatie][plannaam]' en planstatus ‘ontwerp’ nieuwe upload blokkeren per 1-1-2026.

### regeling

Dit is het Wro instrument voluit ministeriele regeling; in IMRO2012 geduid als
regeling.

-   nieuwe upload blokkeren per 1-1-2024.

### structuurvisie

Dit plantype vervalt per inwerkingtreden  Omgevingswet; onder de Omgevingswet is dit het
instrument omgevingsvisie. Er is geen overgangsrecht van toepassing voor
provincies en het Rijk. Er is wel overgangsrecht voor de gemeentelijke
structuurvisies: lopende Wro procedures afmaken na inwerkingtreden Omgevingswet. 
Wijziging van het Bep zorgt dat gemeenten per 1-1-2025 geen omgevingsvisie met de RO Standaarden kunnen uploaden via Ruimtelijkeplannen.nl.

- nieuwe upload blokkeren per 1-1-2024 plantype structuurvisie van provincies (_P) en het Rijk (_R);
- vanaf 1-1-2024 plantype structuurvisie van gemeente (_G) doorlaten als 
    planstatus= 'vastgesteld' of planstatus =’ontwerp’, anders upload blokkeren.
- vanaf 1-1-2025 plantype structuurvisie van gemeente (_G) doorlaten als
    planstatus= 'vastgesteld', anders upload blokkeren.
- vanaf 1-1-2027 kan plantype structuurvisie van gemeente (_G) alleen worden geladen als de (besluit)datum uiterlijk 31 december 2026 is met de planstatus= 'vastgesteld'. Anders upload blokkeren.
	Toelichting: 
	Per 1 januari 2027 moet elke gemeente beschikken over een omgevingsvisie. Dat is wettelijk verplicht op grond van het overgangsrecht van de Omgevingswet. De omgevingsvisie moet inhoudelijk voldoen aan de eisen van de wet. Daarnaast moet de visie technisch zijn opgesteld conform de STOP/TPOD-standaard.

In de context van imro:Structuurvisieplangebied_G imro:typePlan = 'structuurvisie'
Controleer of aan 1 van de volgende eisen is voldaan:

- Datum < ‘2024-01-01’.
- Datum tussen ‘2024-01-01’ en ‘2025-01-01’ en planstatus is ontwerp of vastgesteld.
- Datum tussen ‘2025-01-01’ en '2027-01-01' en planstatus = vastgesteld.


### tijdelijke ontheffing buitenplans

Dit is een voormalig Wro instrument; met iwt Wabo omgevingsvergunning geworden.
Dus tijdelijk ontheffing buitenplans wel in IMRO2008, niet IMRO2012. In IMRO2012
daarvoor in de plaats de omgevingsvergunning.

- nieuwe upload blokkeren per 1-1-2024.

### uitwerkingsplan

Onderdeel van overgangsrecht: afmaken bestemmingsplan procedure na iwt
Omgevingswet.
- vanaf 1-1-2024 doorlaten als planstatus= 'vastgesteld', anders upload
    blokkeren.

### voorbereidingsbesluit

Dit plantype wordt door TAM gebruikt voor het Omgevingswet instrument
voorbereidingsbesluit. Wijziging van het Bep zorgt dat alleen gemeenten per 1-1-2025 not 
TAM-voorbereidingsbesluit kunnen gebruiken. Met ingang van 1-1-2026 mogen ook de gemeenten 
geen gebruik meer maken van het TAM-voorbereidingsbesluit wat inhoud dat alle voorbereidingsbesluiten 
vanaf 1-1-2026 moeten worden tegengehouden.  

- nieuwe upload blokkeren per 1-1-2025 plantype voorbereidingsbesluit van provincies
    (_P) en het Rijk (_R).
- nieuwe upload blokkeren per 1-1-2026 plantype voorbereidingsbesluit van gemeenten
    (_G). 

### wijzigingsplan

Onderdeel van overgangsrecht: afmaken bestemmingsplan procedure na iwt
Omgevingswet.

- vanaf 1-1-2024 doorlaten als planstatus= 'vastgesteld', anders upload blokkeren.

### plancontour en pdf

De facultatieve standaard Plancontour en PDF is voor het beschikbaar stellen van
oude ruimtelijke plannen, visies en besluiten die tussen 1 juli 2008 en 1
januari 2010 overeenkomstig de Wro analoog in procedure zijn geweest, alsook
voor bestemmingsplannen van de oude WRO (voor 1 juli 2008) digitaal beschikbaar
te stellen. Er is geen overgangsrecht van toepassing.

- nieuwe upload blokkeren per 1-1-2024.
