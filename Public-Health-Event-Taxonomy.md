# HAGIS Feature 3 – Filter Category System

This supplementary material documents the filter categories and information fields implemented for **Feature 3 (health promotion and prevention information)** of the Hamburg Health Information System (HAGIS).

The Excel file **`Kategoriensystem_DB_v4.xlsx`** contains the complete category and filter system. Each worksheet represents a category or a related information set used for entering, filtering and displaying health promotion and prevention services.

## Structure of the Excel file

The workbook contains the following worksheets:

| No. | Worksheet | Content |
|---|---|---|
| – | `Informationen_Information` | Background information, sources, explanations, authorship and licence |
| 1 | `1_Handlungsfeld_action field_C` | Action field / main category |
| 2 | `2_Titel_title_C` | Title of the service |
| 3 | `3_Beschreibung_description_C` | Short and detailed description |
| 4 | `4_Anbieter_Provider_C` | Provider information and contact details |
| 5 | `5_Anbieter_provider type_PH` | Provider / organisation type |
| 6 | `6_Art_Event Type_PH` | Type of service or event |
| 7 | `7_DatumZeit_DateTime_C` | Date and time |
| 8 | `8_Reihe_Event series info_C` | Information on individual and recurring service series |
| 9 | `9_Veranstaltungsort_venue_C` | Venue and mode of delivery |
| 10 | `10_Zielgruppe_Target group_PH` | Target groups |
| 11 | `11_Teilnahme_participation_PH` | Participation / registration |
| 12 | `12_Kosten_costs_fees_PH` | Costs, fees and funding |
| 13 | `13_Sprache_Language_C` | Language |
| 14 | `14_Barrierefrei_barrier-free_PH` | Accessibility |
| 15 | `15_Leitung_head_C` | Person responsible for the service |
| 16 | `16_URL_C` | External URL |
| 17 | `17_WeitereInfo_furtherInfo_PH` | Further information |

The workbook also contains the worksheet **`Beispiele_Examples`**, which provides example entries illustrating how the category system can be applied to individual services.

## Core and Public Health categories

The worksheet names indicate two types of categories:

- **C = Core:** essential core information required for a service to be listed.
- **PH = Public Health:** categories providing additional public-health-relevant information and filtering options.

For worksheets 1–11, the basic information is required. Information in worksheets 12–17 can be provided additionally.

## Target groups

The worksheet `10_Zielgruppe_Target group_PH` contains target-group categories and further specifications. Examples include:

- Early childhood
- Adolescents
- Young adults
- Adults
- Older adults
- Families
- Parents
- Pregnant women
- People with disabilities
- People with dementia or cognitive impairments
- People with mental health conditions
- People with migration history
- LGBTQIA+
- People without health insurance

Multiple target groups can be selected where applicable.

## Sources and development

The category system was developed as part of the project **Healthy Neighbourhoods 2.0 (Gesunde Quartiere 2.0)** for the HAGIS health promotion and prevention information feature.

The category system draws on existing categories and information from several platforms and sources, including:

- mein-grosslohe.de
- Gesund-in-Muenchen.de
- guterplan.info
- gesundes-wnd.de
- Borutta et al. (2021)
- the Prevention Guide of the National Association of Statutory Health Insurance Funds (GKV-Spitzenverband)
- Hamburgische Arbeitsgemeinschaft für Gesundheitsförderung e.V.

The category system of **mein-grosslohe.de** served as the main reference source. Categories and information from the included platforms and sources were largely adopted verbatim; in some cases, terms were slightly modified without changing their meaning. Categories and information developed independently within the project are also included.

## Translation

The workbook contains German category names and filter options. For an English version, Excel's integrated translation function can be used (**Review → Translate**).

## Citation and licence

Behde, D., Köse, G. B., & Pohlan, J. (2026). *Filterkategoriensystem für Public Health Angebote und Services.*

The material is licensed under **CC BY-SA 4.0**.

For further information on the Healthy Neighbourhoods project and related publications, see the project website.
