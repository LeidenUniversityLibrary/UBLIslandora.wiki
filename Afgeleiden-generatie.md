Afgeleiden worden in principe automatisch gegenereerd door Islandora indien nodig. In admin > Islandora > configure is wel een instelling om de afgeleiden niet gelijk te genereren: "Defer derivative generation during ingest".

De afgeleiden worden aangemaakt gebaseerd op het content model van de collectie waarin ingelezen wordt. Dit content model moet passen bij het soort object wat ingelezen wordt, maar wordt altijd expliciet aangegeven tijdens de inlees actie.

Het content model bevat een DS-COMPOSITE-MODEL waarin wordt aangegeven uit welke onderdelen het object hoort te bestaan. Deze onderdelen worden aangeduid met een dsTypeModel element dat een attribute ID heeft waarin de datastream naam staat. Hierbinnen worden de formaten aangeduid. Een dsTypeModel kan optioneel zijn, wat betekent dat een bestand van dit formaat niet gevonden wordt voor dit type datastream.

Als bijvoorbeeld gewenst is dat voor large image content model ook JP2000 formaat bestanden geschikt zijn als OBJ datastreams, moet het dsTypeModel OBJ niet optioneel zijn.

Bovenstaand mechanisme geeft aan welke formaten bestanden een bepaald type datastream kan zijn. In principe kan bijvoorbeeld een large image object dus ook van andere types zijn dan TIFF of JP2 als dit wordt toegevoegd aan het DS-COMPOSITE-MODEL van het large image content model, maar de code die de afgeleiden genereert heeft ook beperkingen, dus niet elk type is geschikt.