# Functionele specificatie bodemhoogtegrid

Datum: 4 november 2026. Status: uitvoerbaar; het ontwerp is bevestigd in Q15.
Dit document en [technisch.md](technisch.md) vormen samen één plan voor
`deltares_bodemhoogtegrid`, op basis van revisie
`0e484b1dfcbc395d90eb4af8286bacb22dc3fd2d`.
De herschrijving verandert de bevestigde besluiten en criterium-IDs niet.

## Doel en toepassingsgebied

Bepaal het verloop van de bodemhoogte langs watergangassen uit bekende
profielbodemhoogten en maak daarvan een bodemhoogteraster. De resultaten moeten
later ook binnen waterlagen bruikbaar zijn. Het raster beschrijft de hoogte
langs de as; het vult niet de bodem over de gehele waterbreedte in.

Versie 1 gebruikt vooraf opgeschoonde profielen met al afgeleide bodemhoogten.
Het selecteren van plausibele profielen en het afleiden van die hoogten worden
later afzonderlijk uitgewerkt. De berekening kiest dus niet zelf het laagste
gemeten profielpunt of een andere profielstatistiek.

## Benodigde gegevens en resultaten

De invoer bestaat uit:

- Watergangassen met een uniek watergangkenmerk, hun vastgelegde aansluitingen
  en het attribuut dat de gebruiker als watergangcategorie kiest, bijvoorbeeld
  een categoriecode of naam.
- Profielraaien met een uniek profielkenmerk, de bijbehorende watergang en één
  voorbereide bodemhoogte per profiel. De raai moet de bedoelde watergang op
  één eenduidige locatie kruisen.
- De ligging en grootte van de gewenste rastercellen en een expliciete keuze
  voor gemiddelde of minimum als celwaarde.

De gegevens liggen in hetzelfde kaartstelsel, met afstanden in meters.
Alle hoogten zijn in meters ten opzichte van hetzelfde opgegeven referentievlak,
bijvoorbeeld NAP. De gebruiker levert eventuele omzettingen vooraf aan.

De uitvoer bestaat uit bodemhoogten langs de watergangen, een raster op de
opgegeven cellen en een overzicht van overgeslagen watergangen of profielen
met hun kenmerken en redenen. De herkomst van een berekende hoogte blijft
herleidbaar tot de oorspronkelijke watergang.

## Hoogten tussen profielen en bij aansluitingen

Bekende profielhoogten blijven vast. De standaardberekening geeft op een
onvertakte watergang een lineair verloop tussen profielen. Een watergang van
100 meter met een hoogte van 2 meter op afstand 20 meter en 8 meter op afstand
80 meter krijgt op afstand 50 meter een hoogte van 5 meter. Aan de vrije
uiteinden blijven de hoogten respectievelijk 2 en 8 meter. Hiervoor komt geen
afzonderlijke melding. Eén profiel van 3 meter op een geïsoleerde watergang
levert overal een hoogte van 3 meter.

Bodemhoogten worden tussen aangesloten watergangen alleen uitgewisseld wanneer
ze dezelfde ingevulde categorie hebben. Bij verschillende categorieën worden
de hoogten afzonderlijk bepaald. Een ontbrekende categorie geeft evenmin
uitwisseling met een andere watergang; binnen de eigen watergang blijft het
hoogteverloop aaneengesloten. Alleen witte tekens gelden ook als ontbrekend.
Categorieën moeten vooraf op dezelfde schrijfwijze en codes zijn gebracht.

Bij twee aansluitende watergangen liggen de dichtstbijzijnde profielen elk
20 meter van de aansluiting, op 8 en 12 meter hoogte. Als er geen andere
invloeden zijn, geeft dezelfde categorie op de aansluiting 10 meter. Bij
verschillende categorieën loopt de ene kant door op 8 meter en de andere op
12 meter. Dat zijn dan afzonderlijke hoogten op dezelfde kaartlocatie.

Bij een vertakking binnen dezelfde categorie wordt de aansluitingshoogte bepaald
door de bekende hoogten en de afstanden langs de toegestane verbindingen.
Kortere verbindingen wegen zwaarder: de bijdrage is omgekeerd evenredig met de
lengte. Voor drie takken zonder verdere vertakkingen, met profielen op 10, 20
en 20 meter van de aansluiting en hoogten 0, 10 en 20 meter, wordt de hoogte
(0/10 + 10/20 + 20/20) / (1/10 + 1/20 + 1/20) = 7,5 meter.
Er wordt geen voorkeur gegeven aan de route met de laagste bodem.

Als alternatief kan de hoogte van het dichtstbijzijnde profiel langs de
toegestane watergangverbindingen worden gebruikt. Voor het raster verloopt de
hoogte vervolgens lineair tussen opeenvolgende berekende posities langs de as.
Dit alternatief kan andere uitkomsten geven dan de standaardberekening.

De aangeleverde aansluitpunten bepalen welke watergangen verbonden zijn.
Watergangen die elkaar alleen op de kaart kruisen wisselen geen hoogte uit.
De berekening voegt geen verbindingen toe en dicht geen gaten. Samenvallende
aangeleverde aansluitpunten gelden als één aansluiting; fysiek gescheiden
watergangen met zo'n identiek aansluitpunt moeten afzonderlijk worden aangeboden.
Bij een gesloten lus geldt dezelfde afweging langs de toegestane verbindingen;
een geheel geïsoleerd samenhangend geheel met één profiel blijft constant.

## Van watergangas naar raster

Alleen een asdeel met een positieve lengte binnen de cel draagt bij. Een cel
zonder zo'n asdeel krijgt geen waarde. Uitsluitend een hoek raken is dus
onvoldoende. Een lijn die precies langs de gedeelde celrand loopt mag aan beide
aangrenzende cellen bijdragen.

De gebruiker kiest voor elke rasterberekening:

- **Gemiddelde:** de bodemhoogte langs de asdelen, gewogen met hun lengte binnen
  de cel. Tien meter as op −1 meter en dertig meter op −3 meter geven −2,5 meter.
- **Minimum:** de laagste berekende hoogte langs de asdelen binnen die cel.
  Als een asdeel in één cel lineair van −3 naar −1 meter loopt, is het gemiddelde
  −2 meter en het minimum −3 meter.

De opgegeven celgrenzen, oriëntatie en het kaartstelsel blijven behouden.
Eventuele bestaande waarden in een aangeleverd raster sluiten geen cellen uit.
Het apart berekenen van rastertegels uit hetzelfde vastgestelde hoogteverloop
moet dezelfde waarden en dezelfde cellen zonder waarde opleveren als één raster.

## Ontbrekende gegevens, fouten en beperkingen

Een profiel zonder bruikbare hoogte of zonder kruising met zijn watergang
levert geen bekende hoogte op en wordt met reden gemeld. Minimaal één bruikbaar
profiel per watergang volstaat. Zonder zo'n profiel wordt de watergang gemeld
en overgeslagen, zowel voor het raster als voor het doorgeven van hoogten aan
andere watergangen. Als alles wordt overgeslagen, blijft het gehele raster
zonder waarde.

De berekening stopt met een concrete melding bij tegenstrijdige hoogten op
dezelfde toegestane aansluiting, dubbele kenmerken, een onduidelijke kruising
met de bedoelde watergang of ongeldige geometrie of eenheden. Hoogteverschillen
aan weerszijden van een categoriegrens zijn wel toegestaan. Ook een berekening
die geen betrouwbare uitkomst bereikt, levert een fout in plaats van een
geslaagd resultaat.

Het product bepaalt geen stromingsrichting, hydraulisch gedrag of bodemvorm
over de waterbreedte. Automatische profielopschoning, bodemhoogteafleiding en
routekeuze op basis van de laagste bodem vallen buiten versie 1. De juistheid
van de aangeleverde bodemhoogten blijft bepalend voor de bruikbaarheid van de
uitkomst. Verwerking voor heel Nederland vraagt later nog prestatieonderzoek.

## Functionele acceptatiecriteria

De oorspronkelijke IDs blijven behouden. De aanvullende ontwikkelcriteria
AC13, AC15 en AC16 staan in [het technische plan](technisch.md#ontwikkelcriteria).

| ID | Controleerbaar resultaat |
| --- | --- |
| AC01 | Alleen asdelen met positieve lengte in een cel leveren een rasterwaarde; daarbuiten ontbreken waarden. Er wordt geen volledige waterbreedte gevuld. |
| AC02 | De aangeleverde profielbodemhoogten zijn leidend. Andere ruwe profielmetingen veranderen de uitkomst niet; deze berekening leidt zelf geen profielstatistiek af. |
| AC03 | Eén geldig profiel is voldoende. Een watergang zonder geldig profiel wordt met kenmerk en reden gemeld en levert noch rasterwaarden, noch een verbinding voor hoogte-uitwisseling. |
| AC04 | Bij de standaardberekening geeft de geïsoleerde watergang van 100 meter met hoogten 2 meter op afstand 20 meter en 8 meter op afstand 80 meter: 2 meter aan het begin, 5 meter halverwege en 8 meter aan het einde. Constante uitlopen leveren geen melding op. |
| AC05 | Eén profiel op 3 meter geeft op een geïsoleerde watergang overal 3 meter. Bekende profielhoogten blijven altijd vast. |
| AC06 | Twee aangesloten watergangen met hoogten 8 en 12 meter, elk 20 meter van de aansluiting, krijgen zonder verdere invloeden bij gelijke categorie op de aansluiting 10 meter. Bij verschillende categorieën blijven beide kanten op respectievelijk 8 en 12 meter. |
| AC07 | Ontbrekende categorieën geven geen uitwisseling tussen verschillende watergangen. Aangeleverde verbindingen en de herleidbaarheid tot de bronwatergang blijven behouden als de berekening de as in kleinere stukken verdeelt. |
| AC08 | Geometrisch kruisende maar niet aangesloten watergangen beïnvloeden elkaar niet. Ook extra berekenposities op zo'n kruising maken geen nieuwe verbinding. |
| AC09 | Dezelfde invoer in een andere volgorde levert dezelfde juiste profielkoppelingen en herkomst op. Dit geldt ook voor profielen op bestaande aansluitingen, dezelfde kruising via meerdere raaistukken en gebogen profielraaien. |
| AC10 | Tien meter as op −1 meter en dertig meter op −3 meter geven als lengtegewogen gemiddelde −2,5 meter. Een lineair asdeel van −3 naar −1 binnen één cel geeft gemiddelde −2 en minimum −3 meter. |
| AC11 | De gebruiker kiest uitdrukkelijk gemiddelde of minimum. De opgegeven rastervorm, celgrenzen, oriëntatie en het kaartstelsel blijven gelijk; bestaande rasterwaarden sluiten geen cellen uit. |
| AC12 | Een heel raster en afzonderlijke tegels uit hetzelfde berekende watergangnetwerk hebben gelijke waarden en ontbrekende waarden, ook bij lijnen op celranden en aanrakingen op celhoeken. |
| AC14 | Ongeldige gegevens en een berekening die geen betrouwbare uitkomst bereikt leveren concrete fouten. De berekening repareert gegevens of eenheden niet ongemerkt. |
