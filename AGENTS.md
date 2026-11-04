# AGENTS.md

## Project

`deltares_bodemhoogtegrid` is een zelfstandige, MIT-gelicentieerde Python-package voor het bepalen en vergridden van bodemhoogten van watergangen op basis van HyDAMO-gegevens.

De code wordt ontwikkeld voor overdracht aan Deltares en moet later eenvoudig bruikbaar zijn binnen `waterlagen`.

## Architectuur

- Gebruik de bestaande xugrid-code en API als uitgangspunt.
- Behoud bestaande algoritmen, namen en aanroepconventies waar mogelijk.
- Documenteer noodzakelijke afwijkingen van de xugrid-API en hun gevolgen voor terugporten.
- Vermijd onnodige afhankelijkheid van xugrid. Accepteer een afhankelijkheid alleen wanneer de technische of functionele voordelen dat rechtvaardigen.
- Houd de functionele kern zelfstandig bruikbaar, zonder afhankelijkheid van `waterlagen`.
- Introduceer geen adapterlagen of abstracties zonder aantoonbare noodzaak.
- Optimaliseer niet voortijdig voor landelijke schaalbaarheid.

## Codekwaliteit

- Schrijf leesbare Python met een herkenbare functionele hoofdworkflow.
- Pas DRY pragmatisch toe.
- Gebruik functionele comments bij betekenisvolle verwerkingsstappen.
- Houd de hoeveelheid modules, helpers en dependencies beperkt.
- Gebruik bestaande Engelse Python-identifiers en Nederlandse hydrologische terminologie in Nederlandstalige documentatie.

## Ontwikkelproces

- Gebruik de centrale devtools-skills `architect`, `implement-plan`, `implementer`, `reviewer` en `cleanup-workdocs`.
- Werk substantiële wijzigingen eerst uit in een functionele specificatie en technisch implementatieplan.
- Laat implementaties onafhankelijk reviewen.
- Behoud reproduceerbare regressietests.
- Leg duurzame architectuurbesluiten vast in ADR's.
- Bewaar tijdelijke implementatieplannen en reviewcases alleen zolang deze nodig zijn voor uitvoering, review of herstel.
- Maak geen commits, pushes of PR's zonder expliciete opdracht.

## Documentatie

Documenteer de publieke API, relevante functionele keuzes en afwijkingen van xugrid. Houd documentatie compact, direct en gericht op gebruikers en ontwikkelaars.