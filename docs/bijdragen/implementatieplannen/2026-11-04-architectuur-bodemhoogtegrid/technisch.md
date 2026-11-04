# Technisch implementatieplan bodemhoogtegrid

Datum: 4 november 2026. Status: uitvoerbaar; ontwerp bevestigd in Q15.
Dit document en [functioneel.md](functioneel.md) vormen samen één geselecteerd plan.
Repository: deltares_bodemhoogtegrid; bronrevisie
`0e484b1dfcbc395d90eb4af8286bacb22dc3fd2d`.

Dit is uitsluitend een presentatieherschrijving. De keuzes uit Q1–Q15 en
AC01–AC16 zijn behouden; er is geen nieuw interview of nieuw architectuurbesluit.
Bij aanvang bestonden een gewijzigde LICENSE en niet-getrackte AGENTS.md en docs/.
Deze gebruikerswijzigingen blijven behouden. De plannen blijven lokale,
niet-getrackte werkdocumenten; geen publicatie of commit is geautoriseerd.

## Doel, scope en technische contracten

Implementeer de [functionele specificatie](functioneel.md), met
[AC01–AC12 en AC14](functioneel.md#functionele-acceptatiecriteria), en de
[ontwikkelcriteria hieronder](#ontwikkelcriteria). De technische beschrijving
concretiseert die criteria; zij voegt geen profielopschoning, bodemhoogteafleiding
of laagste-routekeuze toe.

De package wordt zelfstandig en MIT-gelicentieerd ontwikkeld voor overdracht
aan Deltares; de functionele kern blijft rechtstreeks bruikbaar binnen waterlagen.

| Invoer | Technisch contract |
| --- | --- |
| objects | GeoDataFrame; unieke hydroobject_id, LineString en expliciet gekozen categorieattribuut; optionele bronnaam behouden. |
| profiles | GeoDataFrame; unieke line_id, expliciete hydroobject_id, LineString-raai, vooraf afgeleide elevation. Eén unieke kruising met het aangewezen hydroobject. |
| Ruimtelijke eenheden | Gelijk expliciet geprojecteerd CRS met meters; elevation in meters binnen verplicht vertical_datum. Geen impliciete reprojection, cm→m-omzetting, CRS-aanname of geometrische Z-fallback. |
| Categorie | Exact dezelfde ingevulde scalaire waarde; geen fuzzy/case-insensitive vergelijking. Null, lege string of uitsluitend witruimte is ontbrekend. Ontbrekend krijgt intern een hydroobjectspecifieke sleutel. |
| Bestandsinvoer | Aanroeper gebruikt GeoPandas en expliciete kolomnamen/rename. Geen algemene ruwe-HyDAMO-reader of HYDROLIB-dependency. |
| Ontbrekend anker | Niet-eindige/ontbrekende bruikbare hoogte of geen kruising: diagnose, geen anker; zonder geldig anker hele hydroobject verwijderen, ook als netwerkverbinding. Alle invoer overgeslagen: network=None en volledig NaN-target. |
| Contractfout | Ongeldig CRS, dubbele identiteit, tegenstrijdige waarden op dezelfde interpolatienode, nul-lengte-edge, exacte dubbele bronedges of meerduidige kruising: fout met IDs. Gescheiden categorienodes op dezelfde XY mogen verschillende hoogten hebben. |
| Numerieke fout | Specifieke niet-convergentiewaarschuwing wordt fout; geen benadering als succesvolle uitkomst presenteren. Bewaar het oorspronkelijke foutbericht. Geen algemene waarschuwingen onderdrukken. |

Het functionele woord 'ontbrekend' wordt in de rasteruitvoer NaN; numerieke
sentinels zoals −9999 zijn geen automatisch herkende ontbrekende waarde. De
aanroeper zet die bewust om. Zuivere puntcontacten leveren geen rasterbijdrage;
positieve overlap langs een celrand kan aan beide aangrenzende faces bijdragen.
Overlappende bronlijnen kunnen de gewichten dubbel laten meetellen; exacte
dubbele bronedges blijven een technische invoerfout. Dit bestaande invoerrisico
wordt niet door de rasterreductie opgelost.

## Ontwikkelcriteria

Deze criteria stonden al in het gecombineerde plan. Hun betekenis en IDs blijven
behouden; zij horen vanwege hun technische doelgroep hier.

| ID | Bestaand criterium |
| --- | --- |
| AC13 | Exacte aansluiting op publieke xugrid-resultaten waar de algoritmen gelijk zijn; doelbewuste afwijkingen hebben eigen analytische regressies en een compatibiliteitsvermelding. |
| AC15 | Rechtstreeks gebruik door waterlagen mogelijk zonder import van waterlagen, adapter, productiepad of configuratiebestand. |
| AC16 | Herkenbare hoofdworkflow, compacte modules en functionele comments; volledige tests zonder downloads van externe datasets. |


## Onderzochte situatie en bewijs

Vóór dit plan bevatte de doelrepository uitsluitend [LICENSE](../../../../LICENSE), [AGENTS.md](../../../../AGENTS.md) en .gitignore. Er is nog geen package, testconfiguratie of eigen API om te behouden. De gebruikerswijziging in LICENSE blijft onaangeraakt.

Upstream: xugrid `735a560997272b95ca3fce8067ceba2ddfd6f7bd`, versietekst 0.15.3. Deze commit is de onderzochte bronbasis, geen claim dat de lokale runtime die versie heeft uitgevoerd.
Waterlagen onderzocht op `a1ed8b300aa65d56ccefc405216103b4cfd22fe4`.

| Bronniveau | Relevante onderdelen | Gebruik |
| --- | --- | --- |
| Publieke API | Ugrid1d-constructor, from_shapely/from_geodataframe, intersect_edges, refine_by_vertices, UgridDataArray/UgridDataset, interpolate_na, laplace_interpolate, to_edge, Ugrid2d.intersect_edges, NetworkGridder | Bouwstenen en vergelijkingsreferentie. |
| Voorbeeldworkflow | hydamo_network.py en network_gridder.py | Volgorde en domeinmotivatie; geen formele HyDAMO-kernfunctie. |
| Intern | conversion.linestrings_to_edges, connectivity-gewichten, Laplace-solver, regrid-reducties/CSR | Alleen gelezen voor gedrag en risico's; geen imports uit private modules. |

## Relevante bronbevindingen

- Het HyDAMO-voorbeeld beschrijft minimumhoogten maar gebruikt `groupby("line_id")["elevation"].mean()`. Dit is geen betrouwbare specificatie voor bodemhoogteafleiding. Die afleiding valt nu buiten de kern.
- `xu.data.hydamo_network()` leest drie vooraf vormgegeven CSV/WKT-tabellen. Dat is geen algemene HyDAMO-parser.
- Voorbeeld-`reshape((-1,2,2))` van profielgeometrie veronderstelt precies twee vertices. De kern moet een profielraai per segment kruisen en de profielidentiteit behouden.
- `refine_by_vertices(return_index=True)` retourneert nieuwe node-indices in edge-/afstandvolgorde; bestaande nodes ontbreken. De indices zijn geen invoerprofielvolgorde en geen parent-edge-mapping.
- `from_shapely` voegt exact gelijke XY-vertices samen. Na het aanmaken van categorienodes mag daarom niet opnieuw via geometrie naar Ugrid1d worden geconverteerd.
- Laplace `xy_weights=True` gebruikt genormaliseerde inverse afstanden. De werkelijke signature heeft True als default, ondanks een afwijkende docstring.
- De solver laat seedless componenten binnen een gemengd veld NaN, maar weigert volledig NaN. Iteratieve niet-convergentie is upstream een waarschuwing plus benaderingsresultaat.
- NetworkGridder werkt met constante edgewaarden. `mean` weegt overlaplengtes; `minimum` neemt het minimum van de aangeboden edgewaarden, niet van onderliggende nodehoogten.
- NetworkGridder-templatewaarden vormen geen masker. De geometrie komt uit x/y en celgrenzen. Een as met maar één cel heeft expliciete celbreedte nodig.
- Dask verzorgt geen onafhankelijke ruimtelijke Laplace-oplossing. Een grote component oplossen per tegel met een vaste buffer geeft niet vanzelf hetzelfde resultaat.
- Bewaar/herlaadfunctionaliteit voor NetworkGridder-gewichten is niet onderzocht als werkend runtimecontract; beloof deze niet.

## Gekozen architectuur

Gebruik xugrid als gerichte verplichte rekenafhankelijkheid. Blijf onafhankelijk van waterlagen, zonder adapterlaag of eigen netwerkframework. Gebruik de publieke Ugrid1d-connectiviteitsarrays voor noodzakelijke knoopsplitsingen en bronherkomst.

| Alternatief | Onderhoud en terugportbaarheid | Besluit |
| --- | --- | --- |
| xugrid verplicht | Bestaande solver, topologiecontainers en ruimtelijke snijbewerkingen; beperkte eigen domeincode. Extra xarray/scipy/celltree-afhankelijkheden. | Gekozen: voordeel weegt op tegen dependencykosten. |
| Onafhankelijke kern, optioneel xugrid | Eigen grafiekbeheer/interpolatie/rasterintersecties of parallelle implementaties nodig. Minder typebinding maar meer onderhoud en afwijking. | Afwijzen voor v1. |
| Algoritmen kopiëren of verplaatsen | Kan een zeer kleine ontbrekende primitieve oplossen; volledige solver/refinementfork vraagt onderhoud en MIT-notices. | Geen gekopieerde solver. Alleen kleine expliciete edge-indexering waar het publieke contract geen topologie-identiteit bewaart. |

Gebruik geen `xugrid[all]`. Declareer de werkelijk direct gebruikte packages: xugrid, numpy, pandas, xarray, geopandas, shapely en pyproj waar direct gebruikt; numba_celltree voor de benodigde snijbewerkingen. Geen MeshKernel, HYDROLIB, cloudframework, plotting of waterlagen-dependency.
Voor implementatie: Python 3.11 of hoger sluit aan op waterlagen. Start de compatibiliteitsomgeving met de onderzochte xugrid-versielijn; leg de werkelijk geïnstalleerde versies vast. Claim niet vooraf compatibiliteit met ongeteste toekomstige versies.
Rasterio is niet nodig voor de rekenkern. GeoTIFF-export en waterlagen-integratie kunnen later de bestaande afnemersvoorzieningen gebruiken.

## Publieke API

```python
result = interpolate_bed_elevation(
    objects,
    profiles,
    category="category",
    vertical_datum="NAP",
    method="laplace",          # ook "nearest"
    max_segment_length=25.0,
)

raster = grid_bed_elevation(
    result,
    target,
    method="mean",             # verplicht: "mean" of "minimum"
)
```

De publieke signatures zijn:

```python
def interpolate_bed_elevation(
    objects: geopandas.GeoDataFrame,
    profiles: geopandas.GeoDataFrame,
    *,
    category: str,
    vertical_datum: str,
    method: str = "laplace",
    max_segment_length: float = 25.0,
) -> BedElevationResult: ...

def grid_bed_elevation(
    result: BedElevationResult,
    target: xarray.DataArray,
    *,
    method: str,
) -> xarray.DataArray: ...
```

Valideer methoden op de hierboven genoemde waarden, max_segment_length op eindig en positief en de beide verplichte tekstparameters op een niet-lege waarde.

`objects` en `profiles` blijven herkenbaar uit het upstreamvoorbeeld. Het argument `points` vervalt omdat de rekenkern geen ruwe puntstatistiek afleidt. `elevation` en `line_id` blijven de herkenbare profielvelden.
`category` benoemt een daadwerkelijk aanwezige kolom; geen impliciete voorkeur voor naam of een HyDAMO-code. `vertical_datum` is verplicht en beschrijft de reeds uniforme invoer; het veroorzaakt geen transformatie.
`method` behoudt upstreambenamingen; de rasterreductie heet `minimum`, niet een nieuwe alias `min`.
Gebruik Laplace met bestaande standaardwaarden (`xy_weights=True`, `direct_solve=False`, `rtol=0.0`, `atol=1e-4`, `maxiter=500`). Voeg geen eigen solver of configuratieraamwerk toe. Wanneer tuning nodig blijkt, exposeer alleen concrete parameters onder hun bestaande naam.
Nearest gebruikt bestaande topologische nearest-invulling; het raster interpoleert vervolgens lineair tussen de resulterende nodehoogten. Dat onderscheid moet in API-documentatie en tests staan.

Eén kleine resultaatdataclass `BedElevationResult` bevat:

- `network: xu.UgridDataset | None` met nodevariabelen `elevation`, `is_anchor` en `source_node_id`, en edgevariabelen `source_edge_id`, `hydroobject_id` en `category`, plus eventuele hydroobjectnaam. De edgevolgorde is de sleutel voor herkomst. `source_node_id` bewaart de fysieke knooprelatie vóór categoriesplitsing; een tweede eigen netwerkobject is niet nodig. Bij volledig overgeslagen invoer is network None.
- `diagnostics: pandas.DataFrame` met vaste kolommen `hydroobject_id`, `line_id`, `reason`, `action`; lege diagnostiek is een lege tabel met hetzelfde schema.

Dit is een concrete resultaatstructuur, geen interface- of pluginframework. Geen tweede parallelle netwerkrepresentatie.
`target` is een tweedimensionale xr.DataArray met dimensies (y, x), strikt monotone regelmatig verdeelde x/y-celcentra, positieve scalaire coördinaten dx/dy (celbreedten) en attrs['crs']. dx/dy zijn verplicht, ook voor een as met één cel. Controleer de onderlinge consistentie van centra en breedten. Maak per as expliciete onder-/bovengrenzen uit centrum ± halve breedte en gebruik publieke Ugrid2d.from_structured_bounds; behoud rij-/kolomvolgorde expliciet bij terugvormen van facewaarden. Dit voorkomt het raden van de footprint van één-cel-assen. Het resultaat is een xr.DataArray met dezelfde oriëntatie, shape en coördinaten, floating-point meters en NaN-NoData; attrs bewaren CRS, vertical_datum, units en gekozen methode. Een volledig overgeslagen netwerk levert volledig NaN op dit target.

## Netwerkopbouw, profielen en categoriegrenzen

Behoud de oorspronkelijke topologische node-identiteit vóór discretisatie. Leg de minimale geometrische route expliciet vast: gedeelde aangeleverde XY-vertices zijn verbonden; een kruising zonder gedeelde vertex is dat niet. Versie 1 kiest expliciet dit geometrische invoercontract. Topologisch gescheiden nodes op exact dezelfde aangeleverde XY-vertex zijn daarmee niet uit te drukken; daarvoor moet de aanroeper gescheiden netwerken afzonderlijk aanbieden. Voeg nu geen tweede publieke ingang voor willekeurige connectivity toe. Onverbonden geometrische kruisingen zonder gedeelde invoervertex blijven wél ondersteund, ook wanneer discretisatie daar nieuwe punten toevoegt.

Bewaar per rechte bronelement `source_edge_id`, `hydroobject_id` en categorie. Segmentatiepunten en profielankers worden aan de expliciete parent-edge gekoppeld. Vermijd globaal XY-dedupliceren van nieuw toegevoegde punten: dat kan kruisende maar gescheiden watergangen alsnog verbinden.

Kies één kleine edge-splitroutine met expliciete parent-edge-index en fractie langs die edge: sorteer splitposities per edge, maak kindedges, behoud originele endpoint-identiteiten en geef de kind→parent-mapping terug. Gebruik de publieke Ugrid1d-constructor; geen eigen ruimtelijke index of interpolatiesolver. Leg deze noodzakelijke uitbreiding als afzonderlijk terugportvoorstel vast en vergelijk haar normale gevallen met publieke `refine_by_vertices`. Gebruik geen tweede geometrische refinementroute in de hoofdworkflow; die zou dezelfde identiteitsregels tweemaal moeten onderhouden.

Splits daarna nodes op `(original_node_id, category_value)`. Bij lege categorie wordt de key hydroobjectspecifiek. Hergebruik dezelfde XY voor verschillende keys zonder verbindingsedge. De constructor bewaart deze node-identiteit; voer hierna geen from_shapely of globale coordinate-refinement uit.
Bekende hoogten koppelen via profiel-ID, parent-edge en node-index, nooit via toevallige resultaatvolgorde. Eén identieke ankerhoogte op dezelfde node mag worden samengevoegd; tegenstrijdige hoogten op één node zijn een fout. Gescheiden categorienodes mogen verschillende hoogten hebben.

Laplace rekent over de resulterende verbonden componenten. Een blad zonder anker krijgt dezelfde hoogte als zijn buur; een keten zonder extra anker tussen buitenste profiel en blad wordt dus constant. Een component met één anker wordt geheel constant. Bij een aansluiting op andere ankers in dezelfde categorie kan een hydroobject met één eigen profiel wél variëren.
Cycli volgen dezelfde harmonische netwerkvergelijking; de kern kiest geen unieke route door een cyclus. De toekomstige laagste-route-regel wordt niet nagebootst.

## Exacte rasterwaarden zonder heroplossen van het netwerk

Gebruik publieke `Ugrid2d.intersect_edges(network.edge_node_coordinates)` voor per-cel geknipte asdelen. Dit levert source-edge-ID, target-face-ID en twee geknipte eindpunten. Bepaal de lineaire positie langs de oorspronkelijke edge en daarmee beide hoogten. Er wordt geen nieuw globaal interpolatieprobleem opgelost.

Voor elk geknipt segment met lengte L en eindhoogten z0/z1:

- mean-bijdrage: teller L*(z0+z1)/2, noemer L;
- minimum-bijdrage: min(z0,z1).

Reduceer per doelcel; uitsluitend eindpunten die beide eindige hoogten hebben leveren een geldig segment. Een cel zonder bijdrage blijft NaN.

Dit behoudt de mathematische lengteweging van NetworkGridder, maar voegt exact binnen-cel-verloop toe. Het vermijdt herhaald netwerkrefinement en herstel van herkomst bij iedere rastertegel. De extra vectorinterpolatie en reductie zijn klein en functioneel noodzakelijk, geen eigen spatial-index of grafiekframework.
Gebruik NetworkGridder als publieke vergelijkingsreferentie: exact gelijk bij constante edges en bij vooraf op celgrenzen gesplitste edges met hun juiste gemiddelde/minimum. Het simpel vervangen van mean door minimum op edgegemiddelden is nadrukkelijk geen referentieberekening voor het echte minimum.

## Compatibiliteitsmatrix

| Onderdeel | Upstreamgedrag | Voorstel en reden | Gevolg terugport |
| --- | --- | --- | --- |
| Profielstatistiek | Voorbeeld rekent mean van ruwe punten | Reeds afgeleide hoogte als invoer; afleiding apart | Domeinworkflow, geen corewijziging. |
| Profielraaien | Voorbeeld reshape voor 2 vertices | Segmenten met behouden profiel-ID | Klein voorbeeld/helpervoorstel; dezelfde snij-API. |
| Hoogtekoppeling | Voorbeeld koppelt op retourvolgorde refinement | Expliciete parent/node-identiteit | Robuustheidsverbetering; regressionfixture terugportbaar. |
| Segmentisatie/refinement | XY-georiënteerde publieke refinement zonder parentmapping | Expliciete edge-identiteit behouden bij splitsen | Kleine afzonderlijke primitieve voor upstream; geen solverfork. |
| Categoriekoppeling | Eén netwerk zonder categoriedomeinregel | Node-identiteit splitsen op categorie | Ugrid1d blijft ongewijzigd; voorbeeld/workflowcode. |
| Interpolatie | Publieke nearest en gewogen Laplace | Zelfde solver binnen aangepast netwerk | Geen hernoeming/herschrijving van solver. |
| Geen anker | All-NaN kan fout geven; componenten mogelijk NaN | Per hydroobject overslaan/rapporteren | Domeinbeleid vóór solver. |
| Node→edge | Voorbeeld to_edge().mean | Celgeknipte lineaire eindhoogten, gemiddelde of minimum | Exacte line-in-cell reductie als gerichte uitbreiding/voorbeeld. |
| Rasterreductie | NetworkGridder mean/minimum op constante edgewaarden | Zelfde reducerbetekenis op juiste celbijdragen | Nieuwe kleine workflow met publieke clipping; vergelijkingsproeven verplicht. |
| Niet-convergentie | Waarschuwing plus benaderingsresultaat | Fout, geen succesresultaat | Expliciete betrouwbaarheidseis in caller. |
| CRS/metadata | Voorbeeld beperkt expliciet | Valideren en behouden | Geen algoritmeafwijking. |
| Tegels | Geen globale oplossing per ruimtelijke tile gegarandeerd | Eerst netwerk oplossen, daarna rastertegels | Geen nieuwe solver; orchestratie later. |

## Landelijke verwerking en waterlagen

Netwerkinterpolatie en rasterisatie blijven afzonderlijke functies. Los complete categoriecomponenten op voordat het resultaat ruimtelijk wordt geknipt. Een vaste buffer rond een tegel garandeert geen correcte globale Laplace-oplossing. Onafhankelijke complete componenten kunnen wel apart.

Rastertegels delen origin, celgrootte, CRS en grensconventie. Iedere tegel ontvangt alle snijdende opgeloste edges, ook op zijn buitenrand. Opknippen verandert de lijnintegraal en het minimum niet. Geen gemiddelde van tegelgemiddelden gebruiken.
De huidige Ugrid2d/celltree-aanpak construeert rastertopologie in geheugen. Verwerk daarom eerst kleine volledige targets en bewijs tegelgelijkheid; bouw geen landelijke planner of persistent gewichtenformaat. Een landelijke runtime-/geheugengarantie vergt later benchmarks.

waterlagen leest hydroobjecten reeds als GeoDataFrame, maar heeft geen passende profielreader. Zijn bestaande geometrie-normalisatie verwijdert Z; die mag niet stilzwijgend als bron van profielhoogten worden gebruikt. Hoogteschaal/offset (bijvoorbeeld cm NAP naar m) hoort expliciet vóór de kern.
waterlagen's RasterGrid transform, shape en CRS bepalen pixelgrenzen; het losse resolution-attribuut is onvoldoende. De aanroeper kan daarvan het standaard xarray-target maken. Geen adaptermodule nodig.
De afwateringsboom en rasterinbranding in waterlagen zijn andere berekeningen, geen te hergebruiken bodemhoogtealgoritme. Onderzochte lokale bronnen: [hydroobjectreader](../../../../../waterlagen/src/waterlagen/afwateringseenheden/objects.py), [watersysteemworkflow](../../../../../waterlagen/src/waterlagen/afwateringseenheden/workflow.py), [RasterGrid](../../../../../waterlagen/src/waterlagen/raster/grid.py) en [DEM-productie](../../../../../waterlagen/src/waterlagen/dem/productie.py).

## Package- en repositorystructuur bij latere uitvoering

```text
src/deltares_bodemhoogtegrid/
    __init__.py
    interpolation.py     # herkenbare hoofdworkflow en technische invoercontrole
    network.py           # edgeherkomst, splitsen en categorienodes
    raster.py            # exact per-cel knippen en reduceren
    result.py            # één concrete resultaatdataclass
tests/
    test_interpolation.py
    test_network.py
    test_raster.py
    test_upstream_compatibility.py
docs/
    api.md
    xugrid-compatibility.md
    adr/                 # alleen bij uitvoering duurzame besluiten vastleggen
README.md
pyproject.toml
LICENSE
```

Maak geen lege placeholdermodules voor profielopschoning of bodemhoogteafleiding. Beschrijf hun toekomstige contract: opgeschoonde profielidentiteit/raai en expliciete hoogtebron → voorbereide profiles-invoer. Geen generieke interfaces ontwerpen voor nog onbekende methoden.
Het eigen werkdocument blijft buiten gepubliceerde documentatienavigatie. Wijzig geen .gitignore of docsconfig om het te kunnen opslaan.

## Uitvoeringsstappen

1. Leg na planbevestiging de minimale package/testconfiguratie vast; behoud LICENSE en AGENTS.md. Maak handmatig narekenbare fixtures zonder externe data. Criteria AC01–AC16.
2. Implementeer invoercontract, profielkruisingen en diagnose voor ontbrekende ankers. Geen plausibiliteitsfilter of profielstatistiek. AC02/03/09/14.
3. Implementeer edgeherkomst en categorienodes; test indexpermutaties, kruisingen en verschillen op dezelfde XY vóór de solver. AC06–09.
4. Verbind bestaande xugrid-interpolatie; behoud ankers en behandel leeg netwerk en niet-convergentie expliciet. AC04–07/13/14.
5. Implementeer exact lijnknippen en mean/minimum, met expliciet targetcontract. AC01/10/11.
6. Bewijs whole-grid/tegels en upstreamgelijkheid met dezelfde kleine fixtures. AC12/13.
7. Documenteer publieke API, duurzame architectuurbesluiten, beperkingen en compatibiliteit; laat onafhankelijk reviewer functionele criteria én menselijke onderhoudbaarheid beoordelen. Geen automatische agentruns of landelijke jobinrichting. AC15/16.

## Teststrategie

Alle genoemde tests zijn toekomstig; nog geen packagecode uitgevoerd.

- Analytische keten: AC04/05, inclusief gewijzigde inputvolgorde en ongelijke segmentlengten.
- T-netwerk met vaste ankers op 10/20/20 m afstand en hoogten 0/10/20 m: gemeenschappelijke Laplacenode 7,5 m; categorievariant verbreekt alleen bedoelde koppelingen.
- A/B-grens: gelijke categorie knoop 10; verschillende categorie twee knopen 8/12; ontbrekende categorie geen match.
- Nul ankers: overslaan/diagnose; volledig lege bruikbare invoer → volledig NaN-target. Een onbemeten tussengelegen hydroobject verbindt de overblijvende buren niet.
- NaN versus numerieke nodata-sentinel; de caller moet sentinels expliciet omzetten, geen magische -9999-regel.
- Profielen op bestaande node, >2 vertices, meerdere raai-segmenten met dezelfde kruising, dubbele IDs, ontbrekende/meerduidige kruisingen en conflicterende nodehoogten.
- Geometrische kruising zonder gedeelde aangeleverde node, inclusief segmentisatiepunt precies op de kruising; geen nieuwe verbinding.
- Segmentlineair verloop door meerdere cellen: per-cel analytische gemiddelden en minima, niet één gemiddelde voor de hele bronedge.
- Pixelrand, pure hoekaanraking, één rij/kolom, aflopende y, leeg targetbereik, meerdere asdelen per cel, gedraaide/niet-reguliere targets afwijzen.
- Eén raster versus twee/vier tegels: gelijke NaN-maskers; numerieke vergelijking met expliciete tolerantie (analytische korte fixtures atol=1e-6; upstreamsolververgelijking afgestemd op diens vastgelegde atol).
- Vergelijk publieke upstream nearest/Laplace op identieke topologie. Vergelijk NetworkGridder op constante en correct vooraf geknipte edges. Bewuste verschillen staan in de matrix.
- Solver-nietconvergentie met gecontroleerde waarschuwing; geen zinloze test die alleen dezelfde eigen reducer tweemaal aanroept.
- Invoerdata blijft ongewijzigd; tests doen geen externe downloads.

Verplichte controles bij uitvoering: `python -m pytest`, `python -m ruff check .`, `python -m ruff format --check .` en `python -m build` in de gekozen testomgeving. Leg pytest, ruff en build vast als ontwikkelvoorzieningen, niet als runtimedeps. Kies geen nieuwe CI/orchestration om alleen de agentworkflow te demonstreren. De implementer rapporteert feitelijke commando's, versies en uitkomsten; reviewer beoordeelt de werkelijke revisie.

## Acceptatiematrix en behoud van traceerbaarheid

Functionele criteria worden uitsluitend in functioneel.md gedefinieerd. Onderstaande
matrix koppelt alle oorspronkelijke IDs aan uitvoering en bewijs. De beschrijving
van de tests is nog geen uitgevoerde test. Gebruik bij implement-plan beide
documenten en leg van beide de SHA-256 vast.

| ID | Definitie | Implementatiestap | Te leveren testbewijs |
| --- | --- | --- | --- |
| AC01 | [functioneel](functioneel.md#functionele-acceptatiecriteria) | 5 | Positieve lijnlengte, leeg bereik en geen breedtebuffer. |
| AC02 | [functioneel](functioneel.md#functionele-acceptatiecriteria) | 2 | Voorbereide elevation ongewijzigd als anker; geen puntstatistiek. |
| AC03 | [functioneel](functioneel.md#functionele-acceptatiecriteria) | 2, 4 | Eén/nul ankers, diagnostiek en geen verbinding via overgeslagen object. |
| AC04 | [functioneel](functioneel.md#functionele-acceptatiecriteria) | 4 | Analytische keten: 2/5/8 en constante uitloop zonder diagnose. |
| AC05 | [functioneel](functioneel.md#functionele-acceptatiecriteria) | 4 | Eén anker, bekende hoogten vast, geïsoleerde component constant. |
| AC06 | [functioneel](functioneel.md#functionele-acceptatiecriteria) | 3, 4 | Gelijke categorie: 10; gescheiden categorie: 8/12 op gelijke XY. |
| AC07 | [functioneel](functioneel.md#functionele-acceptatiecriteria) | 3 | Lege categorie, parent-ID en categoriesplitsing; geen verlies van afkomst. |
| AC08 | [functioneel](functioneel.md#functionele-acceptatiecriteria) | 3 | Niet-verbonden kruising, ook met nieuw splitpunt op die XY. |
| AC09 | [functioneel](functioneel.md#functionele-acceptatiecriteria) | 2, 3 | Indexpermutatie, bestaande node, meervoudige raai-segmenten, >2 vertices. |
| AC10 | [functioneel](functioneel.md#functionele-acceptatiecriteria) | 5 | Gewogen −2,5; lineair in cel mean=−2, minimum=−3. |
| AC11 | [functioneel](functioneel.md#functionele-acceptatiecriteria) | 5 | Verplichte method, dx/dy, CRS, oriëntatie en geen impliciet template-masker. |
| AC12 | [functioneel](functioneel.md#functionele-acceptatiecriteria) | 6 | Hele grid versus tegels, gelijke NaN-maskers, rand en hoek. |
| AC13 | [ontwikkelcriterium](#ontwikkelcriteria) | 3, 4, 6 | Publieke upstreamrefinement/interpolatie/gridder op dezelfde kleine fixtures. |
| AC14 | [functioneel](functioneel.md#functionele-acceptatiecriteria) | 2, 4 | Invoerfouten, nul-lengte, conflicten en solver-nietconvergentie. |
| AC15 | [ontwikkelcriterium](#ontwikkelcriteria) | 5, 7 | Standaard in-/uitvoer, geen waterlagen-imports/paden/configuratie. |
| AC16 | [ontwikkelcriterium](#ontwikkelcriteria) | 1–7 | Navigeerbare hoofdworkflow, gerichte comments, synthetische tests zonder downloads. |

De oorspronkelijke criteria AC07/AC09 beschrijven invariant herkomst en koppeling;
hun functionele formulering vermijdt nu edge/nodejargon. AC13/AC15/AC16 zijn niet
geschrapt maar verplaatst. De onderzoeksevidentie en nog te draaien numerieke tests
blijven hieronder afzonderlijk herkenbaar. Bestaande bevestiging Q15 blijft geldig.

## Afgeronde grilling en besluiten

Gebruikte centrale bronnen: [architect](C:/Users/danie/.codex/skills/architect/SKILL.md), [grilling](C:/Users/danie/.codex/skills/grilling/SKILL.md), [domain-modeling](C:/Users/danie/.codex/skills/domain-modeling/SKILL.md) en [software-quality](../../../../../devtools/standards/software-quality.md). Directe combinatie van onderliggende interview-/domeinskills; de wrapper is niet als afzonderlijke skill uitgevoerd. Begrippen en ADR-voorstellen staan uitsluitend in dit eigen plan. De interviewrondes en expliciete eindbevestiging zijn daadwerkelijk uitgevoerd.

- Q1: aslijnproduct bevestigd.
- Q2: minimum gemeten profielpunten eerst bevestigd; door Q8/Q10 uit de rekenkern verplaatst.
- Q3/Q6: bestaande methoden blijven; routekeuze op naam/laagste hoogte later.
- Q4: aangeleverde topologie leidend.
- Q5/Q7: toepassingsafhankelijke, verplichte mean/minimum; werkelijk celminimum bevestigd.
- Q8/Q11: twee profielen eerst genoemd; gebruiker wijzigt expliciet naar minimaal één. Nul ankers rapporteren/overslaan.
- Q9/Q10: profielopschoning en bodemhoogteafleiding afzonderlijk, later; nu uitsluitend voorbereidende contracten.
- Q12: constante uitloop zonder melding; doorgaan over aansluitingen met dezelfde categorie. Dit begrenst de eerdere globale-Laplacekeuze.
- Q13 bevestigd: de aanroeper kiest het categorieattribuut; alleen dezelfde ingevulde waarde verbindt. Verschillende of ontbrekende waarden vormen een grens.
- Q14 bevestigd: een overgeslagen hydroobject verdwijnt ook uit het rekennetwerk.
- Q15 op 2026-11-04 expliciet bevestigd: “Ja, dit is het bedoelde ontwerp (aanbevolen)”. Dit omvat het invoer-/topologiecontract, de architectuur, de scope en alle samengevatte domeinregels. Grilling afgerond; geen blokkerende ontwerpbesluiten over.

Belangrijkste getoetste tegenvoorbeelden: gemiddeld profiel is geen bodemminimum; edgegemiddelde is geen celminimum; één gedeelde categorienode kan niet twee verschillende grenshoogten vasthouden; een rastertegel zonder verre ankers is geen volledige Laplace-oplossing; globale XY-deduplicatie kan niet-verbonden watergangen verbinden.

ADR-voorstellen voor later vastleggen: (1) xugrid verplicht, waterlagen onafhankelijk; (2) voorbereide bodemhoogten als grens van de kern; (3) categoriegebonden interpolatienodes; (4) exacte lijnreducties met gescheiden netwerkoplossing/rasterisatie. Geen ADR-bestanden in deze architectuuropdracht wijzigen.

## Resterende risico's en beheersing

- De toegepaste bodemhoogte kan hydrologisch onjuist zijn; de kern maakt haar niet betrouwbaarder door interpolatie. Afleiding en plausibiliteit worden in latere modules onderzocht.
- Gelijke categorie is een expliciet gebruikersbeleid, geen bewijs van gelijke watergangnaam of stromingsrichting. Vertakkingen en cycli blijven gewogen harmonisch, zonder laagste-routeprioriteit.
- Het geometrische invoercontract kan afzonderlijke nodes op dezelfde aangeleverde vertex niet onderscheiden. Dat geval vereist afzonderlijke invoernetwerken; geen stille reparatie.
- Edge-splitsing met behouden identiteit en exacte celreductie zijn nieuwe packagecode. Analytische tests én upstreamvergelijking zijn vereist voor acceptatie.
- Celrandgedrag en lege topologieën kunnen per dependencyversie verschillen. Leg geïnstalleerde versies vast en verifieer de benoemde grensfixtures; geen landelijke schaalclaim zonder benchmark.
- Er zijn geen blokkerende ontwerpbesluiten meer. De beschreven numerieke werking moet nog tijdens de afzonderlijke implementatie worden bewezen; dit plan is geen test-PASS.

## Bronnen en historisch uitgevoerd onderzoek

- [xugrid HyDAMO-workflow](https://github.com/Deltares/xugrid/blob/735a560997272b95ca3fce8067ceba2ddfd6f7bd/examples/hydamo_network.py)
- [Netwerkgridding-voorbeeld](https://github.com/Deltares/xugrid/blob/735a560997272b95ca3fce8067ceba2ddfd6f7bd/examples/network_gridder.py)
- [Ugrid1d en refinement](https://github.com/Deltares/xugrid/blob/735a560997272b95ca3fce8067ceba2ddfd6f7bd/xugrid/ugrid/ugrid1d.py)
- [Refinement-regressie upstream](https://github.com/Deltares/xugrid/blob/735a560997272b95ca3fce8067ceba2ddfd6f7bd/tests/test_ugrid1d.py#L795)
- [Publieke accessors](https://github.com/Deltares/xugrid/blob/735a560997272b95ca3fce8067ceba2ddfd6f7bd/xugrid/core/dataarray_accessor.py)
- [Interne Laplace-implementatie, uitsluitend bronanalyse](https://github.com/Deltares/xugrid/blob/735a560997272b95ca3fce8067ceba2ddfd6f7bd/xugrid/ugrid/interpolate.py)
- [Publieke gridconversie](https://github.com/Deltares/xugrid/blob/735a560997272b95ca3fce8067ceba2ddfd6f7bd/xugrid/ugrid/ugrid2d.py#L1974)
- [Publieke clipping-wrapper](https://github.com/Deltares/xugrid/blob/735a560997272b95ca3fce8067ceba2ddfd6f7bd/xugrid/ugrid/ugridbase.py#L1325)
- [NetworkGridder-tests](https://github.com/Deltares/xugrid/blob/735a560997272b95ca3fce8067ceba2ddfd6f7bd/tests/test_regrid/test_network_gridder.py)
- [Dependencies](https://github.com/Deltares/xugrid/blob/735a560997272b95ca3fce8067ceba2ddfd6f7bd/pyproject.toml)
- [DAMO-profielrelaties](https://damo.hetwaterschapshuis.nl/DAMO%202.4/Objectenhandboek%20DAMO%202.4/html/ProfielGroep.html): profielpunt→profiellijn→profielgroep→hydroobject is een mogelijke administratieve relatieketen, geen garantie voor complete leveringen.
- [HYDROLIB-reader](https://github.com/Deltares/HYDROLIB/blob/1241a96672e7a74d3578dd3910d44df28a4b3651/hydrolib/dhydamo/io/common.py#L231): expliciete point-Z/kolomconventies; geen reden voor een HYDROLIB-dependency in deze kern.

Uitgevoerd: controle van het plandocument op 16 unieke acceptatierijen, gesloten codeblokken, verouderde open vragen en UTF-8-leesbaarheid; Git-statuscontrole toont behoud van de bestaande wijzigingen. Daarnaast read-only inventarisatie van doelrepository en waterlagen; xugrid bron/API/tests en beperkte HyDAMO-broninspectie; dependencybeschikbaarheid onderzocht. De lokale onderzochte Python-omgevingen hadden geen xugrid/xarray; niets geïnstalleerd.
Niet uitgevoerd: numerieke xugrid-run, eigen regressietests, benchmarks, packagebuild of implementatiereview. Statisch gelezen upstreamtests zijn geen lokaal geslaagde tests. Dit beschrijft het oorspronkelijke architectuuronderzoek; daarbij was geen productiecode, testcode, configuratie of bestaande gebruikersdocumentatie gewijzigd. De huidige opdracht herschrijft uitsluitend de planpresentatie en centrale instructies.


## Controle van deze presentatieherschrijving

Bronbestand: het oorspronkelijke gecombineerde plan; SHA-256 van de gelezen bytes:
`9307f5a51c3f2ff4c4bc33215f78d59d56eb8a72b0acf6419999709bb3b058a3`. Het oude bestand wordt pas verwijderd nadat de inhoud en verwijzingen
van beide nieuwe documenten zijn gecontroleerd. De bestaande ontwerpstatus blijft
uitvoerbaar. Deze controle is geen bewijs dat de package al geïmplementeerd is.

Er is geen nieuwe functionele onzekerheid aangetroffen die een nieuw besluit
vereist. Een al bestaande technische omgevingsonzekerheid blijft staan: numeriek
gedrag en celrandconventies moeten tijdens implementatie op de geïnstalleerde
dependencyversies worden getest. De compatibiliteitsmatrix en risico's leggen dit vast.
