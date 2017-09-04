# Handle

Handles worden binnen Islandora gebruikt voor alle objecten. Als op scharrelaar-p1 nieuwe objecten worden ingelezen dan worden voor die objecten automatisch handles aangemaakt. De instellingen (op admin/islandora/islandora-handle) staan zo dat "https://digitalcollections.universiteitleiden.nl/" als hostname wordt gebruikt, zodat nieuwe handles altijd dit domein gebruiken (dus bij de publieke site uitkomen) en niet "scharrelaar-p1...".
Helaas wordt niet standaard de alias van de URL gebruikt, dus handle 1887.1/item:99999 gaat nog naar https://digitalcollections.universiteitleiden.nl/islandora/object/item:99999

## Batch handles vervangen

Om meerdere handles te vervangen zodat ze de juiste (alias) url gebruiken, is een bestand nodig waarin staat welke handle naar welke URL moet. Dit bestand ziet een als volgt uit:

```
AUTHENTICATE PUBKEY:300:0.NA/1887.1`
/hs/svr_1/admpriv.bin|handle_private_key_passphrase`

MODIFY 1887.1/item:57165`
1 URL 86400 1110 UTF8 https://digitalcollections.universiteitleiden.nl/view/item/57165`

MODIFY 1887.1/item:57582`
1 URL 86400 1110 UTF8 https://digitalcollections.universiteitleiden.nl/view/item/57582`
```

De eerste regel is een authenticatie regel, gevolgd door een regel met de locatie van het bestand met de privé sleutel en de passphrase (handle_private_key_passphrase moet dus vervangen worden).

Hierna kunnen wijzigingscommando's komen:
Eerst een regel beginnend met MODIFY, een spatie en dan de handle zelf. De volgende regel bevat het volgende:
value_index (1) + spatie + value_type (URL) + spatie + ttl (aantal seconde dat handle gecached wordt, standaard 86400) + spatie + permission_set (admin read, admin write, public read, public write; standaard 1110) + spatie + value_data (de nieuwe URL in dit geval).
Daarna een lege regel.

Deze drie regels herhalen voor alle te wijzigen handles.

De batch vervanging kan gestart worden met de volgende regel (als root uitvoeren op scharrelaar-p3):

`/hs/hsj-7.3.1/bin/hdl-genericbatch absoluut_pad_naar_batch_bestand`

Meer informatie is te vinden in hoofdstuk 4 van https://www.handle.net/tech_manual/HN_Tech_Manual_8.pdf

## Handle naar datastream

Om een handle URL direct naar een datastream te kunnen leiden, moet je een urlappend query toevoegen. De waarde van urlappend wordt toegevoegd aan de geredirecte URL van de handle.

`http://hdl.handle.net/1887.1/item:99999?urlappend=/datastream/TN/view`
wordt geredirect naar
`https://digitalcollections.universiteitleiden.nl/view/item/99999/datastream/TN/view`
en toont de thumbnail (TN) van dit object.

## Handle controleren

Natuurlijk kan je een handle controleren of deze naar de juiste URL gaat door de handle URL in een browser in te typen. Maar dit kan ook sneller zonder redirect. Hiervoor moet je `?noredirect` aan de handle URL toevoegen:
`http://hdl.handle.net/1887.1/item:99999?noredirect`

Je krijgt dan te zien waar de handle naar verwijst en wanneer deze voor het laatst gewijzigd is.