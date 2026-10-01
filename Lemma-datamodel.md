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

## Factors

Field | Type | Function
-- | -- | --
id | UUID | Interne unieke identifier
timepoint_id | UUID | Verwijzing naar het tijdpunt
category | string | Hoofdcategorie: hard of soft
subcategory | string | Nadere classificatie, bijvoorbeeld bebouwing, groen, mobiliteit, identiteit of veiligheid
title | string | Naam van de factor
description | text | Toelichting op de factor
value | string | Optionele waarde, score, hoeveelheid of classificatie
source | string | Bronvermelding, link of verwijzing naar onderzoek
created_at | datetime | Moment waarop de factor is aangemaakt
updated_at | datetime | Moment waarop de factor voor het laatst is gewijzigd

## Audiences

Field | Type | Function
-- | -- | --
id | UUID | Interne unieke identifier
timepoint_id | UUID | Verwijzing naar het tijdpunt
name | string | Naam van de doelgroep of gebruikersgroep
description | text | Beschrijving van de groep en haar relatie met de plaats
role | string | Rol van de groep, bijvoorbeeld bewoner, bezoeker, ondernemer of gebruiker
created_at | datetime | Moment waarop de doelgroep is toegevoegd
updated_at | datetime | Moment waarop de doelgroep voor het laatst is gewijzigd

## Changes

Field | Type | Function
-- | -- | --
id | UUID | Interne unieke identifier
timepoint_id | UUID | Verwijzing naar het tijdpunt waarbinnen de verandering wordt beschreven
title | string | Korte naam van de verandering
description | text | Toelichting op wat er veranderde
date_from | date | Startdatum of beginjaar van de verandering
date_to | date | Einddatum of eindjaar van de verandering
impact | string | Verwachte of geconstateerde impact op de plaats
created_at | datetime | Moment waarop de verandering is aangemaakt
updated_at | datetime | Moment waarop de verandering voor het laatst is gewijzigd

## Connections

Field | Type | Function
-- | -- | --
id | UUID | Interne unieke identifier
timepoint_id | UUID | Verwijzing naar het tijdpunt
type | string | Type connectie, bijvoorbeeld ruimtelijk, sociaal, economisch, historisch of infrastructureel
title | string | Korte naam van de connectie
description | text | Toelichting op de relatie of verbinding
target_place_id | UUID | Optionele verwijzing naar een andere plaats in de database
external_target | string | Naam of externe URL wanneer de connectie niet naar een interne plaats verwijst
created_at | datetime | Moment waarop de connectie is aangemaakt
updated_at | datetime | Moment waarop de connectie voor het laatst is gewijzigd

## Organisations

Field | Type | Function
-- | -- | --
id | UUID | Interne unieke identifier
name | string | Naam van de buurtorganisatie, bewonersgroep of het project
type | string | Type organisatie: buurtorganisatie, bewonersinitiatief, project of anders
description | text | Beschrijving van doel, activiteiten en betrokkenheid
website | string | Website of externe informatiebron
created_at | datetime | Moment waarop de organisatie is toegevoegd
updated_at | datetime | Moment waarop de organisatie voor het laatst is gewijzigd

## 