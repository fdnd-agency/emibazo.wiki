## Places

Field | Type | Function
-- | -- | --
id | UUID | Interne unieke identifier
name | string | Naam van de plaats
address | string | Straat, huisnummer, postcode en plaats
latitude | decimal | GPS-breedtegraad van de plaats
longitude | decimal | GPS-lengtegraad van de plaats
map_url | string | Link naar kaartweergave of externe kaartbron
created_at | datetime | Moment waarop de plaats is aangemaakt
updated_at | datetime | Moment waarop de plaats voor het laatst is gewijzigd

## Lemmas

Field | Type | Function
-- | -- | --
id | UUID | Interne unieke identifier
name | string | Naam van de plaats
address | string | Straat, huisnummer, postcode en plaats
latitude | decimal | GPS-breedtegraad van de plaats
longitude | decimal | GPS-lengtegraad van de plaats
map_url | string | Link naar kaartweergave of externe kaartbron
created_at | datetime | Moment waarop de plaats is aangemaakt
updated_at | datetime | Moment waarop de plaats voor het laatst is gewijzigd

## Curators

Field | Type | Function
-- | -- | --
id | UUID | Interne unieke identifier
name | string | Naam van de curator
organisation | string | Organisatie of functie van de curator
email | string | Contactadres van de curator
created_at | datetime | Moment waarop de curator is toegevoegd
updated_at | datetime | Moment waarop de curator voor het laatst is gewijzigd

## Timepoints

Field | Type | Function
-- | -- | --
id | UUID | Interne unieke identifier
lemma_id | UUID | Verwijzing naar het lemma
type | string | Soort tijdpunt: verleden, heden of eventueel toekomst
label | string | Leesbaar label, bijvoorbeeld “Tijdpunt 1: 1950–1970”
date_from | date | Startdatum of beginjaar van de beschreven periode
date_to | date | Einddatum of eindjaar van de beschreven periode
sequence | integer | Volgorde van tijdpunten binnen het lemma
short_description | text | Korte algemene beschrijving van de plaats in deze periode
pre_existence | text | Beschrijving van wat vóór dit tijdpunt aanwezig of relevant was
created_at | datetime | Moment waarop het tijdpunt is aangemaakt
updated_at | datetime | Moment waarop het tijdpunt voor het laatst is gewijzigd

