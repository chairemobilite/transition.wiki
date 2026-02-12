# Property Registry Database Schema

**Comprehensive International Survey for Transportation Analysis**

*Research completed on 2026-01-14 by Anthropic Claude AI Opus 4.5, updated by Chaire Mobilité*

---

## Executive Summary

This document provides a comprehensive but non-exhaustive analysis of property registry data availability across multiple jurisdictions worldwide, designed to inform the development of a generic database schema for transportation analysis.

> **Note:** This survey covers **60+ jurisdictions** across 6 continents:
> - **North America:** All 13 Canadian provinces and territories, multiple US states/counties
> - **Europe:** Netherlands, Denmark, UK, France, Germany, Switzerland, Finland, Spain, Italy, Poland, Austria, Czech Republic, Belgium, Estonia, Portugal, Greece, Sweden, Lithuania, Turkey
> - **Asia-Pacific:** Australia (NSW, Victoria), New Zealand, Singapore, Japan, South Korea, India, Indonesia
> - **Africa:** South Africa, Cape Town, Rwanda, Kenya, Morocco, Nigeria, plus pan-African ML building footprint datasets
> - **Latin America:** Brazil, Mexico, Colombia, Argentina, Chile, Peru, Costa Rica, and other Central/South American countries
> - **Middle East:** UAE/Dubai
> 
> Non-English data sources are fully acceptable for integration. Field names and documentation in French, Dutch, Danish, German, Portuguese, Spanish, Finnish, Italian, Polish, Czech, Estonian, Greek, Turkish, and other languages can be translated during integration.

### Key Findings

- **Best Open Data Sources (Cadastral + Building Attributes):** Quebec (rôle d'évaluation), Manitoba (dwelling units + assessed values), New Brunswick (GeoNB), Netherlands (BAG), New York City (PLUTO), Massachusetts (MassGIS), Denmark (BBR), Spain (Catastro), and Czech Republic (ČÚZK) provide the most comprehensive freely accessible property data with building attributes.

- **Best Open Data Sources (Parcels/Geometry Only):** British Columbia (ParcelMap BC), Yukon (GeoYukon), Nova Scotia (GeoNOVA), Colombia (IGAC), Costa Rica (SNIT), Texas (TxGIO), Colorado, Italy (Agenzia delle Entrate), Poland (GUGiK), Austria (BEV), Belgium (CadGIS), Estonia (Maa-amet), and Portugal (DGT) provide parcel geometry without full assessment data.

- **Best Open Data Sources (Building Footprints Only):** Statistics Canada Open Database of Buildings (14.4M buildings), Microsoft Canadian/Global Building Footprints (11.8M for Canada, 1.4B globally), Google Open Buildings (1.8B for Africa/Global South/Latin America) provide polygon coverage without building attributes.

- **Canadian Coverage:** All 13 provinces and territories have cadastral/parcel data. Quebec, Manitoba, and New Brunswick offer the best fully open access with assessment values. British Columbia, Yukon, and Nova Scotia provide good open parcel geometry. Ontario (MPAC), Alberta (AltaLIS), Saskatchewan (ISC), and PEI (GeoLinc) require commercial licenses or subscriptions.

- **European Coverage:** EU INSPIRE Directive has driven open data availability. Spain, Czech Republic, and Estonia lead with fully open cadastral downloads. Italy released national parcel data as open data in 2025. Most EU countries provide WMS/WFS services for cadastral parcels.

- **Latin America:** Colombia (IGAC) and Costa Rica (SNIT) lead in open cadastral data accessibility. Argentina (Córdoba province) offers provincial open data. Brazil is implementing a new national CIB registry. Mexico City provides open cadastral downloads. Most countries have developing systems with limited bulk data availability.

- **Assessment Values:** Quebec, Manitoba, New Brunswick, and some US counties provide open access to property assessment values. Most jurisdictions restrict this data or provide only transaction prices (UK PPD, France DVF).

- **Building Characteristics:** Number of dwellings, floor area, year built, and building type are widely available but with varying terminology and access restrictions.

- **Africa & Asia:** Formal cadastral data is limited in many developing countries, but machine learning derived building footprints from Google, Microsoft, and GRID3 provide coverage for transportation modeling. India (DILRMP) and Indonesia (BPN) are undergoing major digitization efforts.

---

## Proposed Generic Database Schema

The following schema accommodates diverse international data sources while maintaining consistency for transportation modeling applications:

| Field Name | Type | Description |
|------------|------|-------------|
| `id` | ID | Unique sequential identifier for the record |
| `uuid` | UUID | Unique identifier for the record |
| `internal_id` | VARCHAR | Local parcel/lot identifier (APN, BBL, matricule) (impossible to standardize) |
| `address` | VARCHAR | Standardized street address, should be separated into address components or linked to an external address database via address_id |
| `building_polygon` | GEOMETRY | Building polygon |
| `parcel_polygon` | GEOMETRY | Parcel polygon boundary |
| `building_centroid_point` | GEOMETRY | Building Centroid |
| `parcel_centroid_point` | GEOMETRY | Parcel Centroid |
| `main_entrance_point` | GEOMETRY | Main entrance point location |
| `num_flats` | INTEGER | Number of residential units/dwellings |
| `num_non_residential_units` | INTEGER | Number of non-residential units (commercial/industrial/other) |
| `total_floor_area_m2` | DECIMAL | Gross floor area in square meters (including all levels) |
| `levels` | INTEGER | Number of floors/levels/stories above ground |
| `year_built` | INTEGER | Year of original construction |
| `building_type` | VARCHAR | Building classification (hard to standardize) |
| `assessed_value_total` | DECIMAL | Total assessed value (local currency) |
| `assessed_value_land` | DECIMAL | Land component of assessed value |
| `assessed_value_building` | DECIMAL | Building value |
| `parcel_area_m2` | DECIMAL | Land parcel area in square meters |
| `land_use_code` | VARCHAR | Zoning/land use classification (hard to standardize) |
| `country` | VARCHAR | ISO country code |
| `region` | VARCHAR | Province/state identifier |
| `municipality` | VARCHAR | Municipality/City/Village/Town identifier |
| `borough` | VARCHAR | Borough/District/Neighbourhood identifier |
| `last_updated` | DATE | Date of last data refresh |

---

## United States: State and County Examples

Property data in the USA is highly decentralized, managed by ~3,100 county assessors. Several states and cities provide open data portals:

### New York City: MapPLUTO

| | |
|---|---|
| **Status** | ✅ Fully open data **(EXCELLENT)** |
| **Coverage** | 870,000+ tax lots across 5 boroughs |
| **Key Attributes** | 80+ fields including: `UnitsRes` (residential units), `UnitsTotal`, `BldgArea` (building area), `NumFloors`, `YearBuilt`, `AssessTotal`, `AssessLand`, `LotArea`, `BldgClass`, `ZoneDist`, `OwnerName`, `Address` |
| **Formats** | Shapefile, FGDB, CSV |
| **URL** | https://www.nyc.gov/site/planning/data-maps/open-data.page |
| **Notes** | Processing code available on GitHub (PostgreSQL). Updated monthly. |

### Massachusetts: MassGIS Property Tax Parcels

| | |
|---|---|
| **Status** | ✅ Fully open data **(EXCELLENT)** |
| **Coverage** | All 351 cities and towns, 2.1+ million parcels statewide |
| **Key Attributes** | ~25 fields including: property valuation, site address, state use code, owner, structure information, fiscal year |
| **Formats** | Shapefile, FGDB, GeoJSON (statewide download available) |
| **URL** | https://www.mass.gov/info-details/massgis-data-property-tax-parcels |
| **Notes** | Level 3 standardized parcel mapping. MAPC enhances with floor area ratio, impervious surface. Updated twice yearly. |

### Texas: TxGIO StratMap Land Parcels

| | |
|---|---|
| **Status** | ✅ Open data (partial coverage) **(GOOD)** |
| **Coverage** | 245+ counties, continuing to expand |
| **Key Attributes** | Standardized schema including: property owner, land use codes, appraised value, assessed value, last sold price, address |
| **Formats** | Shapefile, Geodatabase |
| **URL** | https://data.tnris.org/ (DataHub) |
| **Notes** | Aggregated from county appraisal districts. Not survey-grade. Attribute completeness varies by county. Annual refresh target. |

### Colorado: Statewide Aggregate Parcels

| | |
|---|---|
| **Status** | ✅ Open data **(GOOD)** |
| **Coverage** | All 64 counties |
| **Key Attributes** | Address, owner name/address, land use codes, appraised/assessed/sold prices |
| **URL** | https://geodata.colorado.gov/ |
| **Notes** | Annual data call from OIT. Attribute completeness subject to local government availability. |

### California: County-by-County

| | |
|---|---|
| **Status** | ⚠️ Decentralized **(VARIABLE)** |
| **Notes** | No statewide open data portal. Many counties provide free GIS downloads (e.g., Kern County with assessed values, use codes). Statewide aggregation requires commercial providers (ParcelQuest, ATTOM). UC Berkeley Library has archived snapshots. |

---

## Canada

Property data availability varies significantly across Canadian provinces and territories. Quebec, Manitoba, and New Brunswick offer the best open data with assessment values and building attributes. British Columbia provides parcel geometry. Ontario restricts bulk access through MPAC.

**Pan-Canadian Resources:**
- **Statistics Canada Open Database of Buildings (ODB v3.0):** 14.4 million building features from 530 datasets, 107 government sources
- **Microsoft Canadian Building Footprints:** 11.8 million AI-derived footprints covering all provinces/territories
- **Open Building Population Layer:** Building-level population estimates calibrated to census data

### Quebec: Rôle d'évaluation foncière

| | |
|---|---|
| **Status** | ✅ Fully open data **(EXCELLENT)** |
| **Coverage** | Province-wide (1,140 municipalities) |
| **License** | Creative Commons 4.0 Attribution (CC-BY) |
| **Key Attributes** | `nombre de logements` (dwellings), `aire des étages` (floor area), `année de construction` (year built), `valeur du terrain` (land value), `valeur du bâtiment` (building value), physical link type |
| **Formats** | XML, GeoJSON, Shapefile, FGDB, GeoPackage, CSV |
| **URL** | https://www.donneesquebec.ca/recherche/dataset/roles-d-evaluation-fonciere-du-quebec |
| **Updates** | Quarterly |
| **Notes** | Separate land/building values openly available. |

### Ontario: MPAC

| | |
|---|---|
| **Status** | ❌ Commercial/licensed access only **(PAID)** |
| **Provider** | MPAC (Municipal Property Assessment Corporation) |
| **Access** | Propertyline paid service ($5-50 per property report) |
| **Notes** | Digital and Data Directive prevents open release. Assessment values frozen at January 1, 2016 due to COVID-19 postponement. Academic access available via UBC Abacus for some institutions. |

### British Columbia: ParcelMap BC + BC Assessment

| | |
|---|---|
| **Status** | ⚠️ Parcels open / Assessment restricted **(GOOD for parcels)** |

**ParcelMap BC (Open):**
- **Coverage:** 2+ million titled and Crown land parcels province-wide
- **Content:** Parcel boundaries, parcel IDs (not assessment values)
- **License:** Open Government Licence - British Columbia
- **Formats:** Shapefile, FGDB, WMS/WFS
- **URL:** https://catalogue.data.gov.bc.ca/ (search "ParcelMap BC")

**BC Assessment (Restricted):**
- **Content:** UnitsRes, BldgArea, YearBuilt, AssessTotal, AssessLand, BldgClass
- **Access:** Data Advice product via subscription; academic access via UBC Abacus (restricted to BC universities)
- **URL:** https://www.bcassessment.ca/

| | |
|---|---|
| **Notes** | Parcel geometry freely available. Assessment data requires subscription or academic affiliation. Vancouver and other municipalities publish some property tax data openly. |

### Alberta: AltaLIS + SPIN2

| | |
|---|---|
| **Status** | ⚠️ Parcels commercial / Title search free **(LIMITED)** |
| **Managing Agency** | AltaLIS (cadastral), Alberta Land Titles (SPIN2) |

**Available Data:**
- **SPIN2:** Free title search and viewing; purchase required for documents
- **Land Ownership:** Parcel boundaries with LINC numbers, updated monthly
- **GeoDiscover Alberta:** Various provincial geospatial data

| | |
|---|---|
| **Cadastral Provider** | AltaLIS (commercial license) |
| **Title Search** | https://spin.alt.alberta.ca/ (SPIN2 - free search, paid documents) |
| **Open Data** | https://geodiscover.alberta.ca/ |
| **Notes** | Calgary and Edmonton excluded from provincial cadastral. Assessment by municipality aggregates available openly. |

### Saskatchewan: ISC Surface Cadastral

| | |
|---|---|
| **Status** | ⚠️ Commercial license **(PAID)** |
| **Provider** | Information Services Corporation (ISC) |
| **Coverage** | All survey parcels, lots, quarter sections province-wide |
| **Content** | Cadastral boundaries integrated with ownership records |
| **Formats** | ArcGIS (Shapefile, Geodatabase) |
| **URL** | https://www.saskregistries.ca/mapsandphotos/gisdata |
| **Notes** | Map Search tool free for title lookup. Bulk cadastral data requires commercial license. SAMA provides assessment data separately. |

### Manitoba: Property Assessment Information

| | |
|---|---|
| **Status** | ✅ Fully open data **(EXCELLENT)** |
| **Coverage** | All assessed properties province-wide |
| **Key Attributes** | `DWELLING_UNITS`, `TOTAL_VALUE`, `FRONTAGE_OR_AREA`, property address, municipality |
| **Formats** | CSV, GeoJSON, Shapefile, ArcGIS Feature Service |
| **URL** | https://geoportal.gov.mb.ca/ (Data MB portal) |
| **Direct Download** | https://open.canada.ca/data/en/dataset/1cf8672a-2258-2917-0c8e-4cb8eb6401d9 |
| **Notes** | Open data including dwelling units and assessed values. Winnipeg also has separate open data portal. |

### New Brunswick: GeoNB

| | |
|---|---|
| **Status** | ✅ Fully open data **(EXCELLENT)** |
| **Coverage** | All property parcels province-wide |

**Available Datasets:**
- **Property Assessment Map:** Parcel polygons with PAN (Property Account Number)
- **Property Assessment Data:** Valuation and taxation data (TSV download)
- **Digital Property Maps:** Cadastral boundaries with PID

| | |
|---|---|
| **Formats** | CSV, GeoJSON, Shapefile, TSV |
| **URL** | https://geonb.snb.ca/ |
| **License** | Open Government Licence |
| **Notes** | Free orthophotos, DTM, and many other layers available. |

### Nova Scotia: PVSC + GeoNOVA

| | |
|---|---|
| **Status** | ⚠️ Parcels open / Assessment restricted **(MODERATE)** |
| **Assessment Provider** | Property Valuation Services Corporation (PVSC) |
| **Coverage** | 650,000+ property accounts |

**Available Data:**
- **GeoNOVA:** Provincial geodata including some parcel boundaries
- **PVSC:** Individual lookup free with AAN/PIN; bulk data via GIS Division request

| | |
|---|---|
| **Assessment URL** | https://www.pvsc.ca/ |
| **GeoData URL** | https://geonova.novascotia.ca/geodata |
| **Notes** | Individual property lookup available. Bulk assessment data requires request to Service Nova Scotia GIS Division. |

### Prince Edward Island: GeoLinc Plus

| | |
|---|---|
| **Status** | ⚠️ Subscription service **(PAID)** |
| **Provider** | Province of PEI, Land Inventory Services |
| **Content** | Assessment, tax, registry, and property mapping |
| **URL** | https://www.princeedwardisland.ca/en/topic/land-inventory-services |
| **Open Data** | https://data.princeedwardisland.ca/ (limited property data) |
| **Notes** | GeoLinc Plus requires paid subscription. Open data portal has roads and civic addresses but limited property assessment. |

### Newfoundland and Labrador

| | |
|---|---|
| **Status** | ⚠️ Limited open data **(LIMITED)** |
| **Open Data Portal** | https://opendata.gov.nl.ca/ |
| **Notes** | Limited property/cadastral data openly available. Municipal viewers (St. John's, Mount Pearl) provide some property information. |

### Yukon: GeoYukon

| | |
|---|---|
| **Status** | ✅ Open data **(GOOD)** |
| **Coverage** | Surveyed land parcels territory-wide |
| **Content** | Land parcel polygons, parcel addresses, land use designations |
| **Formats** | Shapefile, FGDB, KMZ |
| **URL** | https://open.yukon.ca/ and https://yukon.ca/geoyukon |
| **Notes** | Cadastral boundaries from Canada Lands. No assessment values but good parcel geometry. |

### Northwest Territories and Nunavut: Canada Lands

| | |
|---|---|
| **Status** | ✅ Open data (cadastral only) **(MODERATE)** |
| **Provider** | Natural Resources Canada, Surveyor General Branch |
| **Content** | Cadastral framework including parcels, roads, easements |
| **Formats** | Shapefile, DWG |
| **URL** | https://open.canada.ca/ (search "Cadastral Information NWT" or "Nunavut") |
| **FTP** | ftp://ftp.nrcan.gc.ca/ess/sgb_pub/sgb_datasets/ |
| **Notes** | Canada Lands cadastral data from survey records. No assessment values. Coverage varies by UTM zone. |

### Statistics Canada: Open Database of Buildings (ODB)

| | |
|---|---|
| **Status** | ✅ Open data **(EXCELLENT for footprints)** |
| **Coverage** | 14.4 million building features across all provinces/territories (v3.0, April 2025) |
| **Sources** | 530 datasets from 107 municipal, regional, provincial, and federal government sources |
| **Formats** | GeoPackage (by province/territory) |
| **URL** | https://www150.statcan.gc.ca/n1/pub/34-26-0001/342600012018001-eng.htm |
| **License** | Open Government License - Canada |
| **Notes** | Harmonized collection from open government portals. No building attributes (floor area, dwellings). Good for settlement mapping and trip generation proxies. |

### Microsoft Canadian Building Footprints

| | |
|---|---|
| **Status** | ✅ Open data **(EXCELLENT for footprints)** |
| **Coverage** | 11.8+ million AI-derived building footprints across all provinces/territories |
| **Attributes** | Building polygon, some height estimates |
| **Formats** | GeoJSON |
| **URL** | https://github.com/microsoft/CanadianBuildingFootprints |
| **License** | Open Data Commons ODbL |
| **Notes** | ResNet34-based ML extraction from Bing imagery. Useful for areas with limited open cadastral data. Regularly updated as part of Microsoft's Global ML Building Footprints. |

---

## Europe

### Netherlands: BAG (Basisregistratie Adressen en Gebouwen)

| | |
|---|---|
| **Status** | ✅ Fully open data **(EXCELLENT)** |
| **Managing Agency** | Kadaster (Netherlands Land Registry) |
| **Coverage** | All buildings and dwellings nationwide (~10 million addresses) |

**Available Attributes:**
- **Building (pand):** geometry polygon, status, year of construction (`bouwjaar`)
- **Dwelling (verblijfsobject):** floor area (`oppervlakte`), intended use (`gebruiksdoel` - 11 categories), number of rooms
- **Address:** full address, postal code, coordinates
- **Related:** WOZ values available via separate register (LV-WOZ) since 2019

| | |
|---|---|
| **Formats** | XML, JSON, REST API, Linked Data |
| **URL** | https://www.kadaster.nl/zakelijk/producten/adressen-en-gebouwen |
| **API** | https://bag.basisregistraties.overheid.nl/ |
| **3D Version** | https://3dbag.nl/ - 3D building models with LoD1.3 |
| **Notes** | are data sources, Kadaster manages national database. Free for public bodies; private parties may have distribution costs. |

### Denmark: BBR (Bygnings- og Boligregistret)

| | |
|---|---|
| **Status** | ✅ Open data **(EXCELLENT)** |
| **Managing Agency** | Municipalities (aggregated nationally) |
| **Coverage** | All buildings and dwellings in Denmark |

**Available Attributes:**
- **Building level:** `bygningsår` (construction year), `samletBygningsareal` (total floor area), `antalEtager` (number of floors), `bygningsAnvendelse` (use code), `ydervæggensMateriale` (wall material), `tagdækningsmateriale` (roof material), basement area
- **Dwelling level:** number of units, kitchen conditions, heating type
- **Property level:** ownership type, water/sewage systems

| | |
|---|---|
| **Access** | https://datafordeler.dk/ (requires free account) |
| **API** | https://api.store/denmark-api/ (free API wrapper) |
| **Notes** | Very rich attribute set. Similar to Netherlands BAG. Property valuation available via separate SVUR register. |

### United Kingdom

| | |
|---|---|
| **Status** | ⚠️ Multiple sources with different access **(MODERATE)** |

**Data Sources:**

| Source | Content | Access | URL |
|--------|---------|--------|-----|
| EPC Data | Building characteristics, floor area, energy data | Open (registration required) | https://epc.opendatacommunities.org/ |
| INSPIRE Index Polygons | Parcel boundaries only | Open (OS license) | https://use-land-property-data.service.gov.uk/datasets/inspire/download |
| Price Paid Data | Transaction prices since 1995 | Open | https://landregistry.data.gov.uk/ |

**Notes:** No assessment values in open data. EPC provides floor area and construction age bands. Transaction prices available but not assessed values.

### France

| | |
|---|---|
| **Status** | ⚠️ Split between open and restricted **(MODERATE)** |

| Source | Content | Access | URL |
|--------|---------|--------|-----|
| Plan Cadastral Informatisé (PCI) | Parcel/building polygons | ✅ Open | https://cadastre.data.gouv.fr/ |
| Fichiers fonciers (MAJIC) | Detailed building data | ❌ Restricted (DGALN authorization) | Via Cerema |
| Demandes de Valeurs Foncières (DVF) | Transaction data | ✅ Open | https://cadastre.data.gouv.fr/dvf |

**Notes:** Geometry freely available. Building attributes (floor area, dwellings) require authorization for public bodies/research.

### Germany: ALKIS (Amtliches Liegenschaftskatasterinformationssystem)

| | |
|---|---|
| **Status** | ⚠️ State-level, mostly commercial **(LIMITED)** |
| **Managing Agency** | State surveying authorities (Länder) |
| **Content** | Parcel boundaries, building footprints, land use |
| **Building Polygons** | ~59 million via ZSHH (Central Office) - commercial license |
| **URL** | https://www.adv-online.de/Products/Real-Estate-Cadastre/ |
| **Notes** | Some states (e.g., Rheinland-Pfalz) provide open WMS services. Building attributes (floor area, dwellings) generally not included in cadastral data. No assessment values in open data. |

### Switzerland: GWR (Gebäude- und Wohnungsregister)

| | |
|---|---|
| **Status** | ⚠️ Partially open **(MODERATE)** |
| **Managing Agency** | Federal Statistical Office |
| **Public Data (Stufe A)** | Building coordinates, year built (`Baujahr`), number of dwellings, heating type |
| **Restricted Data** | Detailed characteristics require authorization |
| **Cadastral** | Open via swisstopo |
| **URL** | https://www.housing-stat.ch/ and https://opendata.swiss |
| **Notes** | Some cantons (e.g., Zürich) provide fuller GWR exports as open data. No assessment values. |

### Finland: National Land Survey

| | |
|---|---|
| **Status** | ⚠️ Cadastre open / Building details restricted **(MODERATE)** |
| **Managing Agency** | Maanmittauslaitos (NLS) + DVV (Population Register) |

**Available Data:**
- **Cadastral Index Map (open):** property boundaries, identifiers, boundary markers - vector format
- **Building Register (restricted):** detailed building/dwelling data maintained by Population Register Centre
- **INSPIRE-compliant:** Buildings and Cadastral Parcels themes available via WMS/WFS

| | |
|---|---|
| **Formats** | GML, GeoJSON, GeoPackage, Shapefile |
| **URL** | https://www.maanmittauslaitos.fi/en/e-services/mapsite |
| **Notes** | Cadastral boundaries freely available. Building details (floor area, dwellings) in Population Information System require authorization. |

---

## Asia-Pacific

### Australia: State-Based Cadastres

#### New South Wales: Digital Cadastral Database

| | |
|---|---|
| **Status** | ✅ Open data **(GOOD)** |
| **Managing Agency** | Spatial Services NSW |
| **Content** | Land parcel boundaries, property boundaries, lot/plan details |
| **Formats** | FGDB, WMS/WFS services |
| **URL** | https://data.nsw.gov.au/ |

#### Victoria: Vicmap Property

| | |
|---|---|
| **Status** | ✅ Open data (CC license) **(GOOD)** |
| **Content** | Cadastral map base with land parcels and property details |
| **URL** | https://www.land.vic.gov.au/ and Data.Vic |
| **Notes** | Part of Digital Cadastre Modernisation project. Building attributes more limited than European sources. |

### New Zealand: LINZ Data Service

| | |
|---|---|
| **Status** | ✅ Open data (CC-BY 3.0) **(GOOD)** |
| **Managing Agency** | Land Information New Zealand (LINZ) |

**Available Data:**
- **NZ Parcel Boundaries:** property boundaries, parcel IDs (freely available)
- **NZ Building Outlines:** 2.7+ million building footprints from aerial imagery
- **Property Titles:** ownership information (restricted - requires LINZ Personal Data License)

| | |
|---|---|
| **Formats** | GeoPackage, Shapefile, FGDB, GeoJSON, API |
| **URL** | https://data.linz.govt.nz/ |
| **Notes** | Building outlines extracted from imagery (no floor area/dwelling attributes). Ownership data requires privacy compliance evidence. |

### Singapore: SLA and URA

| | |
|---|---|
| **Status** | ⚠️ Partial open data / Licensed **(LIMITED)** |
| **Managing Agencies** | Singapore Land Authority (SLA), Urban Redevelopment Authority (URA) |

**Open Data Available:**
- Master Plan Land Use polygons (URA) - land use zoning
- Private property transactions (URA) - sales and rental prices
- HDB (public housing) data - various datasets on data.gov.sg

**Licensed Data (Commercial):**
- Digitised Cadastral Dataset: lot numbers, boundaries, land areas, ownership type
- Formats: DGN, DXF, Oracle Spatial, Shapefile

| | |
|---|---|
| **Portals** | https://data.gov.sg/ and https://www.ura.gov.sg/maps/ (URA SPACE) |
| **Notes** | Building footprints available via OpenStreetMap (near-complete). Detailed cadastral data requires commercial license from SLA. |

### Japan

| | |
|---|---|
| **Status** | ⚠️ Limited open data **(LIMITED)** |
| **Notes** | Cadastral surveys conducted by municipalities, ~50% of country surveyed to modern standards. Digital conversion ongoing but limited open access. GSI (Geospatial Information Authority) provides topographic data but not detailed cadastral attributes. |
| **URL** | https://www.gsi.go.jp/ and https://www.land.mlit.go.jp/ |

### South Korea

| | |
|---|---|
| **Status** | ⚠️ Government portal, limited English access **(LIMITED)** |
| **Notes** | Open Data Portal (data.go.kr) provides various datasets. SGIS (Statistics Korea) offers location-based census data including population, households, housing. Administrative boundaries available via GitHub. Detailed cadastral data access primarily in Korean. |
| **URL** | https://www.data.go.kr/ and https://sgis.kostat.go.kr/ |

---

## Africa

Property registry and cadastral data in Africa varies significantly by country. While most countries have developing land administration systems, open data availability is limited. However, several machine learning-derived building footprint datasets provide coverage across the continent.

### South Africa

| | |
|---|---|
| **Status** | ⚠️ Viewable online / Limited bulk download **(MODERATE)** |
| **Managing Agency** | Chief Surveyor General (CSG), Department of Agriculture, Land Reform and Rural Development |
| **Coverage** | ~7 million land parcels nationwide |

**Available Data:**
- **National Cadastral Layer:** Parcel boundaries, Land Parcel Identifier (LPI - 21 digit key), farm/erf/portion details
- **Viewer:** CSG Cadastral Spatial Data Viewer (online map interface)
- **Related:** Municipal valuation rolls (available from individual municipalities), DeedsWeb for title deeds

| | |
|---|---|
| **Access** | Online viewer free; bulk download requires authorization |
| **URL** | http://csg.drdlr.gov.za/ |
| **WMS Service** | https://dffeportal.environment.gov.za/hosting/rest/services/CSG_Cadaster/ |
| **Notes** | Building attributes (floor area, dwellings) not included in cadastral data. Valuation data available from municipalities separately (Cape Town, Johannesburg, eThekwini publish online). |

### City of Cape Town Open Data Portal

| | |
|---|---|
| **Status** | ✅ Open data **(GOOD - Municipal level)** |
| **Coverage** | 850,000+ properties within Cape Town boundaries |
| **Key Attributes** | Land parcels with legal status, zoning, property data reports |
| **Formats** | Shapefile, KML, CSV, GeoJSON |
| **URL** | https://odp-cctegis.opendata.arcgis.com/ |
| **Notes** | Includes 3D model web scenes. Internal City systems have more detailed data. |

### Rwanda

| | |
|---|---|
| **Status** | ⚠️ Comprehensive registry / Not open data **(LIMITED)** |
| **Managing Agency** | National Land Authority (NLA) |
| **Coverage** | 10.3 million parcels demarcated and registered (2009-2013 Land Tenure Regularisation Programme) |
| **System** | Unique Parcel Identifier (UPI) system, e-Title electronic certificates |
| **Portal** | https://landinformation.lands.rw/ (parcel inquiry, requires account) |
| **Notes** | One of Africa's most comprehensive land registries. All records digital. Public parcel inquiry available but bulk data not openly downloadable. |

### Kenya

| | |
|---|---|
| **Status** | ⚠️ Developing system / Not open data **(LIMITED)** |
| **Notes** | Approximately 20% of land parcels surveyed and registered. Cadastre consists of maps of varying positional quality. Ongoing digitization efforts. Open Data Portal (opendata.go.ke) has some administrative boundaries but not cadastral parcels. |
| **URL** | https://www.opendata.go.ke/ |

### Morocco (المغرب)

| | |
|---|---|
| **Status** | ⚠️ Digital system / Not open data **(LIMITED)** |
| **Managing Agency** | ANCFCC (Agence Nationale de la Conservation Foncière, du Cadastre et de la Cartographie) |
| **Coverage** | ~30% of land formally registered (mostly urban areas), ~1.6 million hectares in cadastre |
| **System** | Dual system: formal registration (ANCFCC) and customary (moulkiya documents) |
| **Notes** | Most urban title/deed records digitalized. Land plot maps mostly paper-based. No GIS database for public download. E-services portal available for transactions. |
| **URL** | https://www.ancfcc.gov.ma/ |

### Nigeria

| | |
|---|---|
| **Status** | ⚠️ Decentralized / Not open data **(LIMITED)** |
| **Notes** | Land registration managed at state level. Limited digital cadastral systems. Administrative boundaries available via OSGOF (Office of Surveyor General of Federation). Building footprints available via OpenStreetMap and machine learning derived datasets. |
| **Admin Boundaries** | https://data.humdata.org/dataset/cod-ab-nga |

### Pan-African Building Footprint Datasets

For transportation modeling purposes, machine learning-derived building footprint datasets provide coverage across Africa, even where formal cadastral data is unavailable.

#### Google Open Buildings

| | |
|---|---|
| **Status** | ✅ Fully open data **(EXCELLENT for footprints)** |
| **Coverage** | 1.8 billion buildings across Africa, South Asia, South-East Asia, Latin America, Caribbean |
| **Attributes** | Building polygon, confidence score, Plus Code (centroid) |
| **Formats** | CSV (gzipped), GeoParquet, FlatGeobuf, PMTiles |
| **URL** | https://sites.research.google/gr/open-buildings/ |
| **License** | CC BY 4.0 |
| **Notes** | Derived from high-resolution satellite imagery. No floor area, dwellings, or year built. Useful for settlement extent, population estimation, density analysis. |

#### Microsoft Global ML Building Footprints

| | |
|---|---|
| **Status** | ✅ Fully open data **(EXCELLENT for footprints)** |
| **Coverage** | 1.4 billion buildings globally, extensive Africa coverage |
| **Attributes** | Building polygon, height estimates (for some regions), confidence score |
| **Formats** | GeoJSON (zipped) |
| **URL** | https://github.com/microsoft/GlobalMLBuildingFootprints |
| **License** | ODbL |
| **Notes** | Regular updates. South Africa had 1.5M footprint additions in 2024. Height data available for some countries. |

#### Google-Microsoft Combined Dataset (VIDA)

| | |
|---|---|
| **Status** | ✅ Open data |
| **Coverage** | 2.58 billion footprints (merged Google + Microsoft) |
| **Formats** | GeoParquet, FlatGeobuf, PMTiles (partitioned by country) |
| **URL** | https://source.coop/vida/google-microsoft-open-buildings |
| **Notes** | Optimized for cloud-native access. Spatially ordered by geohash. |

#### GRID3 (Geo-Referenced Infrastructure and Demographic Data for Development)

| | |
|---|---|
| **Status** | ✅ Open data for sub-Saharan Africa |
| **Coverage** | Settlement extents, population estimates, boundaries, infrastructure for 20+ countries |
| **Content** | Settlement polygons, health facility locations, population grids |
| **URL** | https://data.grid3.org/ |
| **Notes** | Combines building footprints from multiple sources (Ecopia, Microsoft, Google, OSM) with demographic modeling. |

---

## Latin America (Central and South America)

Property registry systems in Latin America are typically managed at the national level through cadastral agencies (catastros) linked to tax authorities and land registries. Many countries are modernizing their systems with multipurpose cadastral approaches. Open data availability varies significantly, with Colombia and Argentina leading in data accessibility.

### Brazil (Brasil)

| | |
|---|---|
| **Status** | ⚠️ Decentralized / Developing national system **(LIMITED)** |
| **Managing Agency** | Receita Federal (new CIB system), Municipal cadastros, Cartórios de Registro de Imóveis |
| **Coverage** | ~90 million urban properties, ~5 million rural properties |

**Key Systems:**
- **CIB (Cadastro Imobiliário Brasileiro):** New national property registry (launched 2025) assigning unique georeferenced codes to all properties
- **INCRA CAR:** Rural Environmental Registry for rural properties (mandatory)
- **Municipal Cadastros:** Urban property tax records maintained by municipalities
- **Cartórios:** Real estate registry offices (Matrícula documents)

| | |
|---|---|
| **Open Data** | Limited - Municipal level varies. São Paulo, Rio de Janeiro have some open data |
| **Geobr R Package** | https://ipeagit.github.io/geobr/ (administrative boundaries, census tracts) |
| **IBGE** | https://www.ibge.gov.br/ (census geography, not parcel-level) |
| **Notes** | CIB system will integrate data from multiple sources. Currently no unified national parcel download. Building footprints available via Google/Microsoft global datasets. |

### Mexico (México)

| | |
|---|---|
| **Status** | ⚠️ Decentralized / State-level cadastros **(LIMITED)** |
| **Managing Agency** | INEGI (national statistics), State/Municipal cadastros |
| **Coverage** | 32 states with independent cadastral systems |

**Available Resources:**
- **INEGI:** Land use, administrative boundaries, census geography (not parcel-level cadastre)
- **Mexico City (CDMX):** Open cadastral data with parcel polygons and tax accounts
- **State Cadastros:** Vary significantly in digitization and openness

| | |
|---|---|
| **INEGI Open Data** | https://www.inegi.org.mx/datosabiertos/ |
| **CDMX Cadastre** | https://sig.cdmx.gob.mx/datos/descarga |
| **Formats** | Shapefile, GeoJSON (where available) |
| **Notes** | State-level cadastros generally not openly available for bulk download. |

### Colombia

| | |
|---|---|
| **Status** | ✅ Open data (national cadastre) **(GOOD)** |
| **Managing Agency** | IGAC (Instituto Geográfico Agustín Codazzi) |
| **Coverage** | National coverage; decentralized cadastros for Bogotá, Medellín, Cali, Antioquia, Barranquilla |

**Available Data:**
- **Base Catastral Nacional:** Parcel polygons with cadastral ID, Registros 1 and 2 (ownership/attributes)
- **Cartografía Básica:** Topographic mapping at multiple scales (1:2,000 urban, 1:25,000 rural)
- **Catastro Multipropósito:** Modernized cadastre linking physical, legal, and fiscal information

| | |
|---|---|
| **Geoportal** | https://geoportal.igac.gov.co/ |
| **Colombia en Mapas** | https://www.colombiaenmapas.gov.co/ |
| **Formats** | GDB (ArcGIS), Shapefile, WMS/WFS services |
| **License** | CC BY-SA 4.0 |
| **Notes** | Monthly updates. Geovisor allows parcel queries and exports in GeoJSON, Shapefile, FGDB. |

### Argentina

| | |
|---|---|
| **Status** | ⚠️ Provincial-level systems / Some open data **(MODERATE)** |
| **Managing Agency** | Provincial cadastros (23 provinces + Buenos Aires City) |

**Notable Provincial Systems:**
- **Buenos Aires Province (ARBA):** CARTO system with public parcel viewer and WMS/WFS services
- **Córdoba (IDECOR):** Open data - 2 million parcels downloadable with Ley Provincial 10.454
- **Entre Ríos (ATER):** Public cadastral viewer with WMS/WFS services
- **Buenos Aires City:** Cadastral sections and parcels available

| | |
|---|---|
| **ARBA (Buenos Aires)** | https://geo.arba.gov.ar/ and https://carto.arba.gov.ar/ |
| **IDECOR (Córdoba)** | https://www.idecor.gob.ar/ - MapasCórdoba portal |
| **IDERA** | https://www.idera.gob.ar/ (national SDI) |
| **Notes** | Buenos Aires Province has good public viewer. No unified national cadastral download. |

### Chile

| | |
|---|---|
| **Status** | ⚠️ Digital system / Limited bulk download **(MODERATE)** |
| **Managing Agency** | SII (Servicio de Impuestos Internos) - fiscal cadastre, MBN (Ministerio de Bienes Nacionales) - state property |

**Available Systems:**
- **SII Cartografía Digital:** Interactive map with property roles, valuations, and characteristics
- **IDE MBN Geoportal:** State (fiscal) property cadastre
- **CIREN SitRural:** Rural property cadastre
- **Conservadores de Bienes Raíces:** Legal property registry (title deeds)

| | |
|---|---|
| **SII Portal** | https://www.sii.cl/ (Cartografía Digital section) |
| **IDE MBN** | https://idembn.bienes.cl/ |
| **Geoportal Chile** | https://www.geoportal.cl/ |
| **Notes** | Online viewers available for parcel lookup. Bulk cadastral download not openly available. Individual property data accessible via SII with address/role number. |

### Peru (Perú)

| | |
|---|---|
| **Status** | ⚠️ Multiple systems / Developing integration **(LIMITED)** |
| **Managing Agency** | COFOPRI (urban formalization), SUNARP (property registry), MIDAGRI (rural cadastre) |

**Key Systems:**
- **GEO LLAQTA (COFOPRI):** Urban cadastral platform with formalized properties
- **SICAR (MIDAGRI):** Rural cadastral information system
- **SUNARP:** Property registry with graphic location service
- **SNCP:** National Integrated Cadastral System (integrating all sources)

| | |
|---|---|
| **GEO LLAQTA** | https://catastro.cofopri.gob.pe/geollaqta/ |
| **SICAR** | https://georural.midagri.gob.pe/sicar/ |
| **IDEP Geoportal** | https://www.geoidep.gob.pe/ |
| **Notes** | Multiple geovisors available for consultation. Bulk download not openly available. SNCP working toward unified cadastral integration. |

### Costa Rica

| | |
|---|---|
| **Status** | ✅ Open data via SNIT **(GOOD)** |
| **Managing Agency** | Registro Inmobiliario (Catastro Nacional), IGN (Instituto Geográfico Nacional) |
| **Coverage** | 183 districts declared as "Zona Catastrada" (cadastral zone) |

**Available Data:**
- **Mapa Catastral:** Official parcel boundaries with identification and limits
- **SNIT (Sistema Nacional de Información Territorial):** National SDI with cadastral WMS/WFS services
- **Cartografía base:** Scales 1:1,000, 1:5,000, 1:25,000

| | |
|---|---|
| **SNIT Portal** | https://www.snitcr.go.cr/ |
| **SNIT Visor** | https://www.snitcr.go.cr/Visor/visor |
| **Formats** | WMS, WFS (OGC standard services) |
| **Notes** | Good SDI infrastructure with OGC-compliant services. Cadastral data accessible via web services. Registration required for some advanced tools. |

### Other Central American Countries

| Country | Status | Notes |
|---------|--------|-------|
| **Panama** | LIMITED | Catastro managed by ANATI. Limited open data. |
| **Guatemala** | LIMITED | RIC (Registro de Información Catastral). Developing system. |
| **El Salvador** | LIMITED | CNR manages property registry. CENTA provides land use data. |
| **Honduras** | LIMITED | IP (Instituto de la Propiedad). Limited digitization. |
| **Nicaragua** | LIMITED | INETER provides some geographic data. Cadastre not openly available. |

### Other South American Countries

| Country | Status | Notes |
|---------|--------|-------|
| **Ecuador** | LIMITED | Municipal cadastros. SIGTIERRAS rural cadastre. Limited open data. |
| **Bolivia** | LIMITED | INRA manages rural cadastre. Urban cadastros municipal-level. |
| **Paraguay** | LIMITED | SNC (Servicio Nacional de Catastro). Developing digitization. |
| **Uruguay** | MODERATE | DNC (Dirección Nacional de Catastro). Some WMS services available. |
| **Venezuela** | LIMITED | IGVSB manages cadastre. Limited recent updates/access. |

### Google Open Buildings - Latin America Coverage

| | |
|---|---|
| **Status** | ✅ Open data **(EXCELLENT for footprints)** |
| **Coverage** | Extensive coverage across Latin America and Caribbean |
| **Attributes** | Building polygon, confidence score, Plus Code |
| **URL** | https://sites.research.google/gr/open-buildings/ |
| **Notes** | Provides building footprint coverage where formal cadastral data is unavailable. No building attributes (floor area, dwellings, year built). |

---

## Additional European Cadastral Systems

The following European countries have developed significant cadastral infrastructure beyond those detailed in earlier sections. Most comply with INSPIRE Directive requirements and provide WMS/WFS services.

### Spain (España)

| | |
|---|---|
| **Status** | ✅ Open data (INSPIRE compliant) **(EXCELLENT)** |
| **Managing Agency** | Dirección General del Catastro (DGC) |
| **Coverage** | National (excluding Basque Country and Navarra which have separate systems) |

**Available Data:**
- **Parcelas Catastrales:** Parcel boundaries with cadastral reference
- **Edificios:** Building footprints and parts
- **Direcciones:** Address points geocoded to parcels

| | |
|---|---|
| **INSPIRE Portal** | https://www.catastro.hacienda.gob.es/webinspire/index.html |
| **Sede Electrónica** | https://www.sedecatastro.gob.es/ |
| **Formats** | GML (INSPIRE), Shapefile, CAT format; WMS/WFS services |
| **QGIS Plugin** | Spanish Inspire Catastral Downloader |
| **Notes** | Open data via ATOM download service by municipality. Digital certificate required for full download. |

### Italy (Italia)

| | |
|---|---|
| **Status** | ✅ Open data (new 2025) **(GOOD)** |
| **Managing Agency** | Agenzia delle Entrate |
| **Coverage** | National (excluding Trentino-Alto Adige autonomous provinces) |

**Available Data:**
- **Particelle Catastali:** Parcel boundaries in GML format
- **Fogli:** Cadastral sheets
- **WMS/WFS Services:** Real-time access to cadastral cartography

| | |
|---|---|
| **Geoportale** | https://geoportale.cartografia.agenziaentrate.gov.it/ |
| **Download** | https://www.agenziaentrate.gov.it/portale/download-massivo-cartografia-catastale |
| **License** | CC BY 4.0 |
| **Formats** | GML (INSPIRE), ~16 GB national download |
| **Notes** | Newly released as open data in February 2025. Parcels available; buildings not yet included. Updated semi-annually. |

### Poland (Polska)

| | |
|---|---|
| **Status** | ✅ Open data via services **(GOOD)** |
| **Managing Agency** | GUGiK (Główny Urząd Geodezji i Kartografii) |
| **Coverage** | National - 380 county-level cadastral units |

**Available Data:**
- **EGiB:** Land and Building Register with parcel boundaries
- **BDOT10k:** Topographic database at 1:10,000
- **Address Points:** National address database (~20 GB)

| | |
|---|---|
| **Geoportal** | https://www.geoportal.gov.pl/en/ |
| **WMS Service** | https://integracja.gugik.gov.pl/cgi-bin/KrajowaIntegracjaEwidencjiGruntow |
| **R Package** | rgugik for automated data access |
| **Notes** | WMS/WFS services covering entire country. Bulk download possible via QGIS export. INSPIRE compliant. |

### Austria (Österreich)

| | |
|---|---|
| **Status** | ✅ Open data (vector tiles) **(GOOD)** |
| **Managing Agency** | BEV (Bundesamt für Eich- und Vermessungswesen) |
| **Coverage** | National - integrated with Land Register (Grundbuch) |

**Available Data:**
- **Digitale Katastralmappe (DKM):** Digital cadastral map with parcel boundaries
- **Grundstücksdatenbank (GDB):** Real estate database linking cadastre and land register
- **basemap.at:** National open government basemap

| | |
|---|---|
| **Kataster Portal** | https://kataster.bev.gv.at/ |
| **basemap.at** | https://basemap.at/en/ |
| **Vector Tiles** | https://kataster.bev.gv.at/tiles/{kataster|symbole}/{z}/{x}/{y}.pbf |
| **License** | CC BY 4.0 |
| **Notes** | Modern vector tile services available. basemap.at provides open government mapping. GDB has ~20 million queries annually. |

### Czech Republic (Česká republika)

| | |
|---|---|
| **Status** | ✅ Open data **(EXCELLENT)** |
| **Managing Agency** | ČÚZK (Český úřad zeměměřický a katastrální) |
| **Coverage** | National - 99.34% digitized as of 2025 |

**Available Data:**
- **Katastrální mapa:** Cadastral map with parcel boundaries, buildings, geodetic points
- **RUIAN:** Register of territorial identification, addresses and real estates
- **ZABAGED®:** Fundamental base of geographic data

| | |
|---|---|
| **Geoportal** | https://geoportal.cuzk.cz/ |
| **Open Data** | https://data.gov.cz/datasets?keywords=cadastral+parcel |
| **License** | CC BY 4.0 |
| **Formats** | SHP, DXF, GML (INSPIRE) |
| **R Package** | CzechData, RCzechia |
| **Notes** | All spatial data became open data in July 2023. Coverage and quality. Multiple format options. |

### Belgium (België/Belgique)

| | |
|---|---|
| **Status** | ✅ Open data **(GOOD)** |
| **Managing Agency** | FPS Finance - General Administration of Patrimonial Documentation |
| **Coverage** | National |

**Available Data:**
- **CadGIS:** Cadastral parcel plan with buildings and property boundaries
- **Tax Situation:** Annual snapshots (January 1st) since 2018
- **INSPIRE Dataset:** Harmonized cadastral parcels

| | |
|---|---|
| **CadGIS Viewer** | https://ccff02.minfin.fgov.be/cadgisweb/ |
| **Download Portal** | https://finance.belgium.be/en/experts-partners/open-data-patrimony |
| **Formats** | Shapefile, WMS, WFS |
| **Notes** | Continuously updated cadastral map. Open data download available. Regional portals (Wallonia, Flanders) provide additional services. |

### Estonia (Eesti)

| | |
|---|---|
| **Status** | ✅ Open data **(EXCELLENT)** |
| **Managing Agency** | Maa-amet (Estonian Land Board) |
| **Coverage** | National - fully digital cadastre |

**Available Data:**
- **Cadastral Units:** Parcel boundaries with cadastral ID, address, area, land use
- **Restrictions:** Cadastral restrictions and zones
- **e-Land Register:** Integrated ownership and rights information

| | |
|---|---|
| **Geoportal** | https://geoportaal.maaamet.ee/eng/ |
| **Cadastral Query** | https://ky.kataster.ee/ |
| **WMS/WFS** | https://geoportaal.maaamet.ee/eng/services/public-wms-wfs-p346.html |
| **Notes** | Pioneer in digital land administration via X-Road infrastructure. Free public WMS/WFS services. Integration with population and tax registers. |

### Portugal

| | |
|---|---|
| **Status** | ✅ Open data (OGC API) **(GOOD)** |
| **Managing Agency** | DGT (Direção-Geral do Território) |
| **Coverage** | Mainland Portugal (separate systems for Azores and Madeira) |

**Available Data:**
- **Cadastro Predial:** Property cadastre with parcel boundaries
- **CAOP:** Official Administrative Map of Portugal
- **Ortoimagens:** Orthophoto coverage

| | |
|---|---|
| **Data Portal** | https://dados.gov.pt/en/datasets/cadastro-predial/ |
| **OGC API** | https://ogcapi.dgterritorio.gov.pt/ |
| **Centro de Dados** | https://cdd.dgterritorio.gov.pt/ |
| **License** | CC BY 4.0 |
| **Notes** | New cadastral legal regime (DL 72/2023) modernizing system. Modern OGC API services. HVD (High Value Dataset) compliant. |

### Greece (Ελλάδα)

| | |
|---|---|
| **Status** | ⚠️ INSPIRE services available **(MODERATE)** |
| **Managing Agency** | Hellenic Cadastre (Ελληνικό Κτηματολόγιο) |
| **Coverage** | Progressive - cadastral survey ongoing nationwide |

**Available Data:**
- **Cadastral Parcels:** Land parcels in "Operating Cadastre" system
- **INSPIRE Services:** WMS/WFS compliant services

| | |
|---|---|
| **Cadastre Portal** | https://ktimatologio.gr/ |
| **Geoportal** | https://www.ktimanet.gr/geoportal/ |
| **WFS Service** | https://gis.ktimanet.gr/inspire/rest/services/cadastralparcels/ |
| **Notes** | Mixed system - transitioning from Land Registries to Cadastre. INSPIRE services available for surveyed areas. Not all areas yet covered. |

### Sweden (Sverige)

| | |
|---|---|
| **Status** | ⚠️ INSPIRE available / Products licensed **(MODERATE)** |
| **Managing Agency** | Lantmäteriet |
| **Coverage** | National |

**Available Data:**
- **Fastighetsindelning:** Property division with boundaries
- **Real Property Register:** Property information and ownership
- **INSPIRE Dataset:** Cadastral parcels download

| | |
|---|---|
| **Geodata Portal** | https://www.lantmateriet.se/en/geodata/geodata-portal/ |
| **Products** | https://www.lantmateriet.se/en/geodata/our-products/product-list/ |
| **Notes** | Oldest cadastre in Europe (founded 1628). INSPIRE-compliant download available. Many detailed products require license. |

### Lithuania (Lietuva)

| | |
|---|---|
| **Status** | ⚠️ INSPIRE services **(MODERATE)** |
| **Managing Agency** | SE Centre of Registers (Registrų centras) |
| **Coverage** | National - 1.9 million land parcels |

| | |
|---|---|
| **Geoportal** | https://www.geoportal.lt/geoportal/web/en |
| **INSPIRE Services** | WMS/WFS via geoportal |
| **Notes** | Unified cadastre and land register system. INSPIRE compliant services. Centralized national database. |

### Turkey (Türkiye)

| | |
|---|---|
| **Status** | ⚠️ Viewer available / Limited download **(MODERATE)** |
| **Managing Agency** | TKGM (Tapu ve Kadastro Genel Müdürlüğü) |
| **Coverage** | National |

**Available Data:**
- **TAKBIS:** Land Registry and Cadastre Information System
- **Parsel Sorgu:** Parcel query application with GeoJSON/KML export

| | |
|---|---|
| **Portal** | https://www.tkgm.gov.tr/en |
| **Parcel Query** | TKGM Parsel Sorgu mobile app |
| **Notes** | Modern digital system (TAKBIS) operational since 2012. Individual parcel queries available. Bulk download not openly available. |

---

## Additional Asian Cadastral Systems

### India

| | |
|---|---|
| **Status** | ⚠️ Developing / State-level variation **(LIMITED)** |
| **Managing Agency** | DILRMP (Digital India Land Records Modernization Programme) |
| **Coverage** | 640,000+ villages - varying digitization levels |

**Key Systems:**
- **DILRMP:** National program for land records modernization
- **State Portals:** Each state maintains separate land records (e.g., Bhoomi Karnataka, Bhulekh UP)
- **RoR Integration:** Record of Rights with cadastral maps

| | |
|---|---|
| **DILRMP Portal** | https://dilrmp.gov.in/ |
| **Notes** | Massive ongoing digitization effort. State-by-state implementation varies significantly. Integration of textual records with spatial data in progress. |

### Indonesia

| | |
|---|---|
| **Status** | ⚠️ Developing **(LIMITED)** |
| **Managing Agency** | ATR/BPN (Ministry of Agrarian Affairs and Spatial Planning) |
| **Coverage** | ~126 million parcels, many unmapped |

| | |
|---|---|
| **BHUMI Portal** | https://bhumi.atrbpn.go.id/ |
| **INA-Geoportal** | https://geoportal.big.go.id/ |
| **Notes** | World Bank-funded One Map Project underway. ~30% of parcels registered. Interactive viewer available but limited bulk download. |

---

## Summary: Attribute Availability Matrix

| Jurisdiction | Dwellings | Floor Area | Year Built | Values | Polygons | Open? | Rating |
|--------------|:---------:|:----------:|:----------:|:------:|:--------:|:-----:|:------:|
| Quebec | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | **EXCELLENT** |
| Manitoba | ✓ | ~ | ~ | ✓ | ✓ | ✓ | **EXCELLENT** |
| New Brunswick | ~ | ~ | ~ | ✓ | ✓ | ✓ | **EXCELLENT** |
| NYC PLUTO | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | **EXCELLENT** |
| Massachusetts | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | **EXCELLENT** |
| Netherlands BAG | ✓ | ✓ | ✓ | WOZ | ✓ | ✓ | **EXCELLENT** |
| Denmark BBR | ✓ | ✓ | ✓ | SVUR | ✓ | ✓ | **EXCELLENT** |
| Spain Catastro | ~ | ~ | ~ | ~ | ✓ | ✓ | **EXCELLENT** |
| Czech Republic | ~ | ~ | ~ | ~ | ✓ | ✓ | **EXCELLENT** |
| Estonia | ~ | ~ | ~ | ~ | ✓ | ✓ | **EXCELLENT** |
| Stats Canada ODB | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | **EXCELLENT*** |
| Google Open Buildings | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | **EXCELLENT*** |
| Microsoft Buildings | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | **EXCELLENT*** |
| British Columbia | ~ | ~ | ~ | Sub | ✓ | ✓ | **GOOD** |
| Yukon | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | **GOOD** |
| Texas TxGIO | ~ | ~ | ~ | ✓ | ✓ | ✓ | **GOOD** |
| Colorado | ~ | ~ | ~ | ✓ | ✓ | ✓ | **GOOD** |
| Cape Town | ~ | ~ | ~ | Muni | ✓ | ✓ | **GOOD** |
| Colombia IGAC | ~ | ~ | ~ | ~ | ✓ | ✓ | **GOOD** |
| Costa Rica SNIT | ✗ | ✗ | ✗ | ✗ | ✓ | WFS | **GOOD** |
| Italy | ~ | ~ | ~ | ~ | ✓ | ✓ | **GOOD** |
| Poland | ~ | ~ | ~ | ~ | ✓ | WFS | **GOOD** |
| Austria | ~ | ~ | ~ | ~ | ✓ | ✓ | **GOOD** |
| Belgium | ~ | ~ | ~ | ~ | ✓ | ✓ | **GOOD** |
| Portugal | ~ | ~ | ~ | ~ | ✓ | ✓ | **GOOD** |
| Nova Scotia | ~ | ~ | ~ | Req | ✓ | Part | **MODERATE** |
| UK EPC | ~ | ✓ | ~ | PPD | INSPIRE | Reg. | **MODERATE** |
| France PCI | MAJIC | MAJIC | MAJIC | DVF | ✓ | Part | **MODERATE** |
| Switzerland GWR | ✓ | ✓ | ✓ | ✗ | ✓ | Part | **MODERATE** |
| Finland | DVV | DVV | DVV | ✗ | ✓ | Part | **MODERATE** |
| Australia NSW | ~ | ~ | ~ | ~ | ✓ | ✓ | **MODERATE** |
| South Africa | ✗ | ✗ | ✗ | Muni | ✓ | View | **MODERATE** |
| Argentina (Córdoba) | ~ | ~ | ~ | ~ | ✓ | ✓ | **MODERATE** |
| Chile SII | ~ | ~ | ~ | ✓ | View | View | **MODERATE** |
| Greece | ~ | ~ | ~ | ~ | ✓ | WFS | **MODERATE** |
| Sweden | ~ | ~ | ~ | ~ | ✓ | INSPIRE | **MODERATE** |
| Lithuania | ~ | ~ | ~ | ~ | ✓ | WFS | **MODERATE** |
| Turkey | ~ | ~ | ~ | ~ | ✓ | View | **MODERATE** |
| Alberta | ~ | ~ | ~ | ~ | ✓ | Lic. | **LIMITED** |
| Saskatchewan | ~ | ~ | ~ | ~ | ✓ | Paid | **LIMITED** |
| PEI | ~ | ~ | ~ | ~ | ✓ | Sub | **LIMITED** |
| NL | ~ | ~ | ~ | ~ | ~ | ~ | **LIMITED** |
| NWT/Nunavut | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | **LIMITED** |
| New Zealand | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | **LIMITED** |
| Singapore | ✗ | ✗ | ✗ | Trans | Lic. | Part | **LIMITED** |
| Japan | ~ | ~ | ~ | ~ | ~ | ~ | **LIMITED** |
| South Korea | ~ | ~ | ~ | ~ | ~ | ~ | **LIMITED** |
| Rwanda | ✓ | ~ | ~ | ~ | ✓ | ✗ | **LIMITED** |
| Kenya | ~ | ~ | ~ | ~ | ~ | ✗ | **LIMITED** |
| Morocco | ~ | ~ | ~ | ~ | ~ | ✗ | **LIMITED** |
| Nigeria | ✗ | ✗ | ✗ | ✗ | OSM | ✗ | **LIMITED** |
| Brazil | ~ | ~ | ~ | Muni | Muni | Muni | **LIMITED** |
| Mexico | ~ | ~ | ~ | Muni | Muni | Muni | **LIMITED** |
| Peru | ~ | ~ | ~ | ✗ | View | View | **LIMITED** |
| India | ~ | ~ | ~ | ~ | State | State | **LIMITED** |
| Indonesia | ~ | ~ | ~ | ~ | View | View | **LIMITED** |
| UAE/Dubai | ~ | ~ | ~ | ~ | View | Req | **LIMITED** |
| Ontario MPAC | ✓ | ✓ | ✓ | ✓ | ✓ | Paid | **PAID ONLY** |

**Legend:** ✓ = Available open | ~ = Partial/varies | ✗ = Not available | Named = Via separate register | Reg. = Registration required | Lic. = License required | Trans = Transaction prices only | View = Online viewer only | Muni = Municipal level | OSM = Via OpenStreetMap | Sub = Subscription | Req = Request required | NL = Newfoundland and Labrador | WFS = Web Feature Service | State = State/provincial level | INSPIRE = Via INSPIRE services

\* Stats Canada ODB, Google, and Microsoft provide polygon coverage but no building attributes (dwellings, floor area, year built)

---

## Recommendations for Transportation Analysis

### Priority Data Sources by Region

- **Canada:** Quebec (comprehensive open data), Manitoba, New Brunswick for best coverage. British Columbia ParcelMap BC for geometry. Statistics Canada Building Outlines for nationwide footprints.

- **USA:** NYC PLUTO, MassGIS, Texas TxGIO, Colorado for diverse state coverage

- **Europe:** Netherlands BAG and Denmark BBR (best building attributes), Spain Catastro (INSPIRE downloads), Czech Republic ČÚZK (fully open 99% coverage), Estonia (WFS services), Italy (newly open 2025), Poland GUGiK (national WMS services), Austria (vector tiles), Belgium CadGIS (national coverage), Portugal DGT (OGC API), France PCI for geometry

- **Asia-Pacific:** Australia state portals for cadastral, NZ LINZ for parcels, India DILRMP (state-by-state), Indonesia BPN (developing)

- **Middle East:** UAE/Dubai GeoDubai (viewer access, request for bulk data)

- **Africa:** Google/Microsoft Open Buildings for footprints, GRID3 for settlement extents and population, Cape Town for municipal-level detail in South Africa

- **Latin America:** Colombia IGAC (best national open cadastre), Costa Rica SNIT (OGC services), Argentina Córdoba province (provincial open data), Mexico City (municipal open data). Google Open Buildings for continent-wide footprint coverage.

### Schema Design Considerations

1. **Geometry Flexibility:** Support both polygon and point geometries. Points are more consistently available and sufficient for many trip generation models.

2. **Value Fields:** Make assessment values nullable. Quebec, Manitoba, New Brunswick, and some US counties provide open access. Transaction prices (UK PPD, France DVF) may serve as proxies elsewhere.

3. **Building Type Enumeration:** Create standardized mapping from local codes (NYC BldgClass, Danish bygningsAnvendelse, etc.) to common categories: residential-single, residential-multi, commercial, industrial, mixed, institutional.

4. **Area Conversions:** Store all areas in metric (m²). Include conversion factors for imperial sources. Note gross vs. net floor area distinctions.

5. **Metadata Tracking:** Essential fields: source_country, source_region, last_updated, data_quality_flag (surveyed vs. estimated).

### Critical Attributes for Trip Generation

1. **num_dwellings** - Primary residential trip generator
2. **total_floor_area_m2** - Commercial/office trip estimation
3. **building_type** - ITE trip rate category assignment
4. **geometry_point** - Minimum spatial requirement
5. **year_built** - Building stock age analysis, accessibility modeling

---

## Download Links

### Canada

| Jurisdiction | URL |
|--------------|-----|
| Quebec | https://www.donneesquebec.ca/recherche/dataset/roles-d-evaluation-fonciere-du-quebec |
| Ontario MPAC | https://www.mpac.ca/ (commercial) |
| British Columbia ParcelMap | https://catalogue.data.gov.bc.ca/ |
| BC Assessment | https://www.bcassessment.ca/ |
| Alberta SPIN2 | https://spin.alt.alberta.ca/ |
| Alberta GeoDiscover | https://geodiscover.alberta.ca/ |
| Saskatchewan ISC | https://www.saskregistries.ca/mapsandphotos/gisdata |
| Saskatchewan GeoHub | https://geohub.saskatchewan.ca/ |
| Manitoba | https://geoportal.gov.mb.ca/ |
| New Brunswick GeoNB | https://geonb.snb.ca/ |
| Nova Scotia GeoNOVA | https://geonova.novascotia.ca/geodata |
| Nova Scotia PVSC | https://www.pvsc.ca/ |
| PEI GeoLinc | https://www.princeedwardisland.ca/en/topic/land-inventory-services |
| PEI Open Data | https://data.princeedwardisland.ca/ |
| Newfoundland | https://opendata.gov.nl.ca/ |
| Yukon GeoYukon | https://open.yukon.ca/ |
| NWT/Nunavut Canada Lands | https://open.canada.ca/ (search cadastral) |
| Stats Canada ODB v3.0 | https://www150.statcan.gc.ca/n1/pub/34-26-0001/342600012018001-eng.htm |
| Microsoft Canadian Buildings | https://github.com/microsoft/CanadianBuildingFootprints |

### United States

| Jurisdiction | URL |
|--------------|-----|
| NYC PLUTO | https://www.nyc.gov/site/planning/data-maps/open-data.page |
| Massachusetts | https://www.mass.gov/info-details/massgis-data-property-tax-parcels |
| Texas | https://data.tnris.org/ |
| Colorado | https://geodata.colorado.gov/ |
| USA Data.gov | https://catalog.data.gov/dataset?tags=parcels |

### Europe

| Jurisdiction | URL |
|--------------|-----|
| Netherlands BAG | https://www.kadaster.nl/zakelijk/producten/adressen-en-gebouwen |
| Netherlands 3DBAG | https://3dbag.nl/ |
| Denmark BBR | https://datafordeler.dk/ |
| UK EPC | https://epc.opendatacommunities.org/ |
| UK INSPIRE | https://use-land-property-data.service.gov.uk/datasets/inspire/download |
| UK Land Registry | https://landregistry.data.gov.uk/ |
| France PCI | https://cadastre.data.gouv.fr/ |
| France DVF | https://cadastre.data.gouv.fr/dvf |
| Switzerland | https://www.housing-stat.ch/ and https://opendata.swiss |
| Finland | https://www.maanmittauslaitos.fi/en/e-services/mapsite |
| Spain Catastro INSPIRE | https://www.catastro.hacienda.gob.es/webinspire/index.html |
| Spain Sede Electrónica | https://www.sedecatastro.gob.es/ |
| Italy Agenzia Entrate | https://www.agenziaentrate.gov.it/portale/download-massivo-cartografia-catastale |
| Italy WFS | https://wfs.cartografia.agenziaentrate.gov.it/inspire/wfs/owfs01.php |
| Poland Geoportal | https://www.geoportal.gov.pl/en/ |
| Poland WMS | https://integracja.gugik.gov.pl/cgi-bin/KrajowaIntegracjaEwidencjiGruntow |
| Austria Kataster | https://kataster.bev.gv.at/ |
| Austria basemap.at | https://basemap.at/en/ |
| Czech Republic Geoportal | https://geoportal.cuzk.cz/ |
| Czech Republic Open Data | https://data.gov.cz/datasets?keywords=cadastral+parcel |
| Belgium CadGIS | https://finance.belgium.be/en/experts-partners/open-data-patrimony |
| Belgium WFS | https://ccff02.minfin.fgov.be/cadgisweb/ |
| Estonia Geoportal | https://geoportaal.maaamet.ee/eng/ |
| Estonia Cadastral Query | https://ky.kataster.ee/ |
| Portugal DGT | https://www.dgterritorio.gov.pt/dados-abertos |
| Portugal OGC API | https://ogcapi.dgterritorio.gov.pt/ |
| Greece Cadastre | https://ktimatologio.gr/ |
| Greece Geoportal | https://www.ktimanet.gr/geoportal/ |
| Sweden Lantmäteriet | https://www.lantmateriet.se/en/geodata/geodata-portal/ |
| Lithuania Geoportal | https://www.geoportal.lt/geoportal/web/en |
| Turkey TKGM | https://www.tkgm.gov.tr/en |

### Asia-Pacific

| Jurisdiction | URL |
|--------------|-----|
| Australia NSW | https://data.nsw.gov.au/ |
| New Zealand | https://data.linz.govt.nz/ |
| Singapore | https://data.gov.sg/ |
| India DILRMP | https://dilrmp.gov.in/ |
| Indonesia BHUMI | https://bhumi.atrbpn.go.id/ |
| Indonesia Geoportal | https://geoportal.big.go.id/ |

### Middle East

| Jurisdiction | URL |
|--------------|-----|
| UAE/Dubai GeoDubai | https://geodubai.dm.gov.ae/ |
| Dubai Land Department | https://dubailand.gov.ae/en/open-data/ |

### Africa & Global

| Jurisdiction | URL |
|--------------|-----|
| South Africa CSG | http://csg.drdlr.gov.za/ |
| Cape Town Open Data | https://odp-cctegis.opendata.arcgis.com/ |
| Rwanda Land Portal | https://landinformation.lands.rw/ |
| Google Open Buildings | https://sites.research.google/gr/open-buildings/ |
| Microsoft Buildings | https://github.com/microsoft/GlobalMLBuildingFootprints |
| VIDA Combined Dataset | https://source.coop/vida/google-microsoft-open-buildings |
| GRID3 Data Hub | https://data.grid3.org/ |
| Africa GeoPortal | https://www.africageoportal.com/ |

### Latin America

| Jurisdiction | URL |
|--------------|-----|
| Brazil IBGE | https://www.ibge.gov.br/ |
| Brazil Geobr (R package) | https://ipeagit.github.io/geobr/ |
| Mexico INEGI | https://www.inegi.org.mx/datosabiertos/ |
| Mexico City CDMX | https://sig.cdmx.gob.mx/datos/descarga |
| Colombia IGAC Geoportal | https://geoportal.igac.gov.co/ |
| Colombia en Mapas | https://www.colombiaenmapas.gov.co/ |
| Argentina IDERA | https://www.idera.gob.ar/ |
| Argentina Buenos Aires ARBA | https://geo.arba.gov.ar/ |
| Argentina Córdoba IDECOR | https://www.idecor.gob.ar/ |
| Chile SII | https://www.sii.cl/ |
| Chile IDE MBN | https://idembn.bienes.cl/ |
| Chile Geoportal | https://www.geoportal.cl/ |
| Peru GEO LLAQTA | https://catastro.cofopri.gob.pe/geollaqta/ |
| Peru SICAR (Rural) | https://georural.midagri.gob.pe/sicar/ |
| Peru IDEP | https://www.geoidep.gob.pe/ |
| Costa Rica SNIT | https://www.snitcr.go.cr/ |

---

## Appendix: Field Name Translations

Key attribute translations for non-English data sources:

### Quebec (French)

| French Field | English Equivalent | Notes |
|--------------|-------------------|-------|
| nombre de logements | num_dwellings | Number of dwelling units |
| aire des étages | floor_area | Total floor area (m²) |
| année de construction | year_built | Construction year |
| valeur du terrain | land_value | Land assessment value |
| valeur du bâtiment | building_value | Building assessment value |
| matricule | parcel_id | Unique property identifier |

### Netherlands BAG (Dutch)

| Dutch Field | English Equivalent | Notes |
|-------------|-------------------|-------|
| bouwjaar | year_built | Construction year |
| oppervlakte | floor_area | Floor area (m²) |
| gebruiksdoel | building_use | Intended use category |
| pand | building | Building record |
| verblijfsobject | dwelling | Dwelling/residence unit |
| nummeraanduiding | address | Address designation |

### Denmark BBR (Danish)

| Danish Field | English Equivalent | Notes |
|--------------|-------------------|-------|
| bygningsår | year_built | Construction year |
| samletBygningsareal | total_floor_area | Total building area (m²) |
| antalEtager | num_stories | Number of floors |
| bygningsAnvendelse | building_use | Use code |
| ydervæggensMateriale | wall_material | Exterior wall material |
| tagdækningsmateriale | roof_material | Roof covering material |

### France (French)

| French Field | English Equivalent | Notes |
|--------------|-------------------|-------|
| parcelle | parcel | Land parcel |
| bâtiment | building | Building |
| surface | area | Surface area |
| valeur foncière | property_value | Property transaction value |
| date mutation | transaction_date | Date of sale/transfer |

### Switzerland GWR (German)

| German Field | English Equivalent | Notes |
|--------------|-------------------|-------|
| Baujahr | year_built | Construction year |
| Gebäude | building | Building |
| Wohnung | dwelling | Dwelling unit |
| Heizungsart | heating_type | Type of heating system |
| Koordinaten | coordinates | Location coordinates |

### Finland (Finnish)

| Finnish Field | English Equivalent | Notes |
|---------------|-------------------|-------|
| kiinteistö | property | Real property |
| rakennus | building | Building |
| rakennusvuosi | year_built | Construction year |
| kerrosala | floor_area | Floor area |
| huoneisto | apartment | Apartment/dwelling |

### Latin America (Spanish/Portuguese)

| Spanish/Portuguese Field | English Equivalent | Notes |
|--------------------------|-------------------|-------|
| predio | parcel/property | Land parcel |
| parcela | parcel | Land parcel |
| lote | lot | Building lot |
| manzana | block | City block |
| avalúo | assessment | Property valuation |
| superficie | area | Surface area (m²) |
| área construida | built_area | Built/floor area |
| uso del suelo | land_use | Land use classification |
| número catastral | cadastral_id | Cadastral identifier |
| matrícula | registration_id | Property registration number |
| propietario | owner | Property owner |
| año de construcción | year_built | Construction year |
| valor catastral | cadastral_value | Cadastral/assessed value |
| zona | zone | Zone/district |
| departamento | department/province | Administrative division |
| municipio | municipality | Municipal division |

### Spain (Spanish - Catastro)

| Spanish Field | English Equivalent | Notes |
|---------------|-------------------|-------|
| referencia catastral | cadastral_reference | Unique 20-character identifier |
| parcela catastral | cadastral_parcel | Cadastral parcel polygon |
| edificio | building | Building footprint |
| construcción | construction | Building part/volume |
| dirección | address | Address location |
| superficie construida | built_area | Constructed floor area |
| uso | use | Building use category |

### Italy (Italian - Catasto)

| Italian Field | English Equivalent | Notes |
|---------------|-------------------|-------|
| particella | parcel | Cadastral parcel |
| foglio | sheet | Cadastral map sheet |
| comune | municipality | Municipal code |
| sezione | section | Cadastral section |
| superficie | area | Surface area |
| categoria | category | Building category |
| rendita catastale | cadastral income | Assessed rental value |

### Poland (Polish - Kataster)

| Polish Field | English Equivalent | Notes |
|--------------|-------------------|-------|
| działka | parcel | Land parcel |
| budynek | building | Building |
| obręb | precinct | Cadastral precinct |
| gmina | commune | Municipal unit |
| powiat | county | County/district |
| powierzchnia | area | Surface area |
| numer ewidencyjny | register_id | Registration number |

### Czech Republic (Czech - Katastr)

| Czech Field | English Equivalent | Notes |
|-------------|-------------------|-------|
| parcela | parcel | Land parcel |
| budova | building | Building |
| katastrální území | cadastral_territory | Cadastral area |
| číslo parcely | parcel_number | Parcel identifier |
| výměra | area | Surface area |
| druh pozemku | land_type | Land use type |

### Estonia (Estonian - Kataster)

| Estonian Field | English Equivalent | Notes |
|----------------|-------------------|-------|
| katastriüksus | cadastral_unit | Cadastral parcel |
| piiripunkt | boundary_point | Boundary marker |
| pindala | area | Surface area |
| sihtotstarve | intended_use | Land use designation |
| aadress | address | Property address |
| tunnus | identifier | Cadastral ID |

### Portugal (Portuguese - Cadastro)

| Portuguese Field | English Equivalent | Notes |
|------------------|-------------------|-------|
| prédio | property | Real property |
| parcela cadastral | cadastral_parcel | Cadastral parcel |
| área | area | Surface area |
| NIC | cadastral_id | Number of cadastral inscription |
| limite | boundary | Property boundary |
| secção cadastral | cadastral_section | Cadastral section |

### Greece (Greek - Κτηματολόγιο)

| Greek Field | English Equivalent | Notes |
|-------------|-------------------|-------|
| γεωτεμάχιο (geotemachio) | parcel | Land parcel |
| αριθμός κτηματολογίου | cadastral_number | Cadastral ID |
| εμβαδόν (emvadon) | area | Surface area |
| χρήση (chrisi) | use | Land use |

### Turkey (Turkish - Tapu Kadastro)

| Turkish Field | English Equivalent | Notes |
|---------------|-------------------|-------|
| parsel | parcel | Land parcel |
| ada | block | City block |
| tapu | title_deed | Property title |
| alan | area | Surface area |
| nitelik | property_type | Property classification |
| il/ilçe | province/district | Administrative division |
