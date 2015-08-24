<h1>Inleiding</h1>
Bij een export uit DigiTool worden MARC21 bestanden met beschrijvende metadata aangemaakt. Bij een import in Islandora is MODS beschrijvende metadata nodig. Hieronder de gekozen mapping tussen deze twee formaten.


<h1>Classification</h1>
MARC: dmdSec/mdWrap/xmlData/record/subfield[@tag='084']/subfield[@code='a']
MODS: ```xml<classification>	```

<h1>Signature</h1>
MARC: dmdSec/mdWrap/xmlData/record/subfield[@tag='099']/subfield[@code='a']
MODS: ```xml<location><shelfLocator>```
het shelfmark/signatuur wordt nu ook als id gebruikt.
MODS: ```xml<identifier type="local">```

<h1>Issue title</h1>
MARC: dmdSec/mdWrap/xmlData/record/subfield[@tag='245']/subfield[@code='a']
MODS: ```xml<titleInfo><title>	```

<h1>originInfo date manufacture</h1>
MARC: dmdSec/mdWrap/xmlData/record/subfield[@tag='260']/subfield[@code='g']
MODS: ```xml<originInfo><dateOther type="manufacture">	```

<h1>Extent</h1>
MARC: dmdSec/mdWrap/xmlData/record/subfield[@tag='300']/subfield[@code='a']
MODS: ```xml<physicalDescription><extent>```

<h1>physicalDescription</h1>
MARC: dmdSec/mdWrap/xmlData/record/subfield[@tag='340']/subfield[@code='3']
MODS: ```xml<physicalDescription><type="physical description">```

<h1>Materials applied to surface</h1>
MARC: dmdSec/mdWrap/xmlData/record/subfield[@tag='340']/subfield[@code='c']
MODS: ```xml<extent>```

<h1>General note</h1>
MARC: dmdSec/mdWrap/xmlData/record/subfield[@tag='500']/subfield[@code='a']
MODS: ```xml<note>```

<h1>Note - Main entry of original</h1>
MARC: dmdSec/mdWrap/xmlData/record/subfield[@tag='534']/subfield[@code='a']
MODS: ```xml<note type="original version">```

<h1>Note - Original location</h1>
MARC: dmdSec/mdWrap/xmlData/record/subfield[@tag='535']/subfield[@code='a']
MODS: ```xml<note type="original location">```

<h1>Genre</h1>
MARC: dmdSec/mdWrap/xmlData/record/subfield[@tag='655']/subfield[@code='a']
MODS: ```xml<genre>```

<h1>Genre - attribute authority</h1>
MARC: dmdSec/mdWrap/xmlData/record/subfield[@tag='655']/subfield[@code='2']
letop: het betreft hier het attribuut: authority=""
MODS: ```xml<genre authority="">```


<h1>Journal title</h1>
MARC: dmdSec/mdWrap/xmlData/record/subfield[@tag='773']/subfield[@code='t']
MODS: ```xml<relatedItem type="host"><titleInfo><title>```
	
<h1>PID</h1>	
MARC: dmdSec/mdWrap/xmlData/record/subfield[@tag='773']/subfield[@code='o']
MODS: ```xml<relatedItem type="host"><identifier type="pid">```

<h1>Location</h1>
MARC: dmdSec/mdWrap/xmlData/record/subfield[@tag='852']/subfield[@code='a']
MODS: ```xml<location><physicalLocation> ```



<h1>Voorbeeld van een hele MODS</h1>	
```xml
<mods xmlns="http://www.loc.gov/mods/v3" xmlns:mods="http://www.loc.gov/mods/v3" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <titleInfo>
    <title>dmdSec/mdWrap/xmlData/record/subfield[@tag='245']/subfield[@code='a']</title>
  </titleInfo>
  <typeOfResource>still image</typeOfResource>
  <genre authority="aat">portraits</genre>
  <originInfo>
    <dateIssued></dateIssued>
    <publisher></publisher>
    <place>
      <placeTerm authority="marccountry" type="code"></placeTerm>
    </place>
    <place>
      <placeTerm type="text"></placeTerm>
    </place>
  </originInfo>
  <digitalOrigin>digitized other analog</digitalOrigin>
  <language>
    <languageTerm authority="iso639-2b" type="code">eng</languageTerm>
  </language>
  <abstract></abstract>
  <physicalDescription>
	<extent>dmdSec/mdWrap/xmlData/record/subfield[@tag='300']/subfield[@code='a']</extent>
    <form authority="marcform">nonprojected graphic</form>
  </physicalDescription>
  <location>
	<shelfLocator>dmdSec/mdWrap/xmlData/record/subfield[@tag='099']/subfield[@code='a']</shelfLocator>
	<physicalLocation>dmdSec/mdWrap/xmlData/record/subfield[@tag='852']/subfield[@code='a']</physicalLocation>
  </location>
  <identifier type="local">dmdSec/mdWrap/xmlData/record/subfield[@tag='099']/subfield[@code='a']</identifier>
  <note>Voorbeeld notitie</note>
  <accessCondition></accessCondition>
  <note>Thesis (M.A.)--Yale University, 1974.</note>
  <note type="original version">Yu Zhuoyun. PALACES OF THE FORBIDDEN CITY. London: Viking, 1984, p. 68, pl. 46, below. (SI 16.C.7)</note>
  <subject></subject>
  <relatedItem type="host">
    <titleInfo>
		<title>dmdSec/mdWrap/xmlData/record/subfield[@tag='773']/subfield[@code='t']</title>
	</titleInfo>
    <identifier type="local">dmdSec/mdWrap/xmlData/record/subfield[@tag='773']/subfield[@code='o']</identifier>
  </relatedItem>
</mods>
</code>
```