# Public health event data and taxonomy

_How research requirements become shared event fields, a public-health extension, and an editable project taxonomy_

---

## From research to a data model

Our research started with a practical question: **which information do people need to find and understand public-health events, offers, and services?** We reviewed existing health-information platforms, public-health guidance, and the requirements of the Healthy Neighbourhoods 2.0 project.[^1]

After identifying the required information, we divided it into three layers:

1. **Core event attributes** contain stable information needed across different event profiles, such as title, date, provider, venue, and language.
2. **Public-health profile attributes** add stable information that public-health events particularly need, such as registration, cost details, and age notes.
3. **Project-specific taxonomy** adds selectable dimensions and terms used for classification and filtering. These values can change between projects, cities, and countries, so they are editable data rather than fixed event fields.

This is one progressively enriched event, not three competing event models.

```mermaid
flowchart LR
    accTitle: Public Health Event Enrichment
    accDescr: A shared event becomes a public-health event by adding a typed public-health profile and then becomes project-specific through editable taxonomy assignments.

    research([Research requirements]) --> core_event[1. Core event attributes]
    core_event -->|add PH fields| public_health_event[2. Public-health event]
    public_health_event -->|assign dimensions and terms| project_event[3. Project-specific event]

    classDef research_style fill:#f3f4f6,stroke:#6b7280,stroke-width:2px,color:#1f2937
    classDef core_style fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a5f
    classDef profile_style fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#3b0764
    classDef taxonomy_style fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d

    class research research_style
    class core_event core_style
    class public_health_event profile_style
    class project_event taxonomy_style
```

In implementation terms:

```text
Public-health event = core Event + PublicHealthEventProfile + taxonomy assignments
```

## Core event attributes

Core attributes are reusable across event profiles. The list below focuses on user-facing event information identified during the research. Internal identifiers, publication internals, map-layer relationships, and deprecated fields are intentionally omitted.

### Title and description

| Field | Type | Purpose |
| --- | --- | --- |
| `title` | String, max. 255 characters | Unique display title |
| `summary` | String, max. 100 characters | Short description shown in compact views |
| `content_override` | Structured JSON, optional | Detailed event description and content |

### Provider and contact

| Field | Type | Purpose |
| --- | --- | --- |
| `provider_name` | String, max. 255 characters | Provider or organisation name |
| `provider_address` | String, max. 512 characters | Provider address |
| `provider_phone` | String, max. 50 characters | Telephone contact |
| `provider_email` | Email address | Email contact |
| `provider_social` | String, max. 512 characters | Social-media contact |
| `provider_url` | URL | Provider website |

At least one way for interested people to contact the provider is required.

### Date, time, and series

| Field | Type | Purpose |
| --- | --- | --- |
| `start_datetime` | Date and time | Event start |
| `end_datetime` | Date and time | Event end |
| Weekday | Derived value | Calculated from the start date |
| Duration | Derived value | Calculated from start and end |
| `series` | Optional event-series reference | Connects an occurrence to its series |

The event-series configuration supports individual and recurring occurrences, including daily, weekly on one or more days, biweekly, and monthly schedules.

### Venue and delivery

| Field | Type | Purpose |
| --- | --- | --- |
| `location_mode` | Enum | `physical`, `online`, `hybrid`, `by_arrangement`, or `home_visit` |
| `location` | Geographic point, WGS84 | Map position for physical and hybrid events |
| `venue_address` | String, max. 512 characters | Event address |
| `district` | String, max. 120 characters | District or local area |
| `online_url` | URL | Link for online participation |
| `online_platform` | String, max. 255 characters | Online platform name |
| `access_notes` | Text | Instructions for online, home-visit, or arranged access |

### Language, lead, and external information

| Field | Type | Purpose |
| --- | --- | --- |
| `language` | List of language-code enums | One or more event languages |
| `language_note` | String, max. 255 characters | Free-text language detail when `other` is selected |
| `lead_name` | String, max. 120 characters | Name and optional qualification of the person leading the offer |
| `external_url` | URL | External description or registration page |

## Public-health profile attributes

The public-health profile extends the core event with stable fields that are mainly relevant to public-health offers. It has a one-to-one relationship with a core event and is used only when the event type has the profile key `public_health`.

| Profile field | Type | Purpose |
| --- | --- | --- |
| `target_age_note` | String, max. 120 characters | Optional free-text age refinement, such as `0–X years` |
| `registration` | Enum | `required`, `not_required`, or `by_arrangement` |
| `short_notice_possible` | Boolean | Whether short-notice participation is possible |
| `cost_amount_eur` | Decimal, optional | Regular price or self-payment in euros |
| `reduced_amount_eur` | Decimal, optional | Reduced price in euros |
| `subsidy_program` | String, max. 255 characters | Subsidy or funding programme |
| `insurance_eligible` | Boolean | Whether the offer is eligible for health-insurance funding |
| `transit_note` | String, max. 255 characters | Public-transport stops or access details |
| `referral_required` | Boolean | Whether participation requires a referral |

Cost values must be non-negative. When both prices are provided, the reduced price cannot exceed the regular price.

Registration is represented completely by the profile. Target groups, cost categories, and further practical information combine typed profile details with editable taxonomy terms.

## Editable public-health taxonomy

Taxonomy is the final enrichment layer. It stores the classification choices that may vary between projects, cities, countries, or future research versions.

Instead of adding a new database field whenever a project changes a category, administrators can edit dimensions and terms:

- A **dimension** defines the question, such as “Which target groups does this offer address?”
- A **term** defines an available answer, such as “Adults” or “Families.”
- A dimension can allow one term or multiple terms.
- Terms can have parent-child relationships for optional refinements.
- Dimensions can be limited to the `public_health` profile.
- Active status and sort order control what is shown without changing the event schema.

```mermaid
flowchart LR
    accTitle: Editable Taxonomy Assignment Model
    accDescr: Administrators define reusable dimensions and terms, while each public-health event stores assignments to the applicable terms.

    administrator([Administrator]) --> dimension[Taxonomy dimension]
    dimension --> term[Taxonomy term]
    term --> child_term[Optional child term]
    public_health_event[Public-health event] --> assignment[Taxonomy assignment]
    assignment --> term

    classDef editor_style fill:#f3f4f6,stroke:#6b7280,stroke-width:2px,color:#1f2937
    classDef taxonomy_style fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef event_style fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#3b0764

    class administrator editor_style
    class dimension,term,child_term,assignment taxonomy_style
    class public_health_event event_style
```

Taxonomy managers can arrange dimensions and terms in the order in which users should see them. Each dimension can allow either a single answer or several answers, depending on the type of information being collected. Terms can also be grouped into parent and refinement levels when a broad category needs a more specific choice.

Dimensions and terms can be activated or retired without deleting earlier event classifications. A dimension can also be restricted to a relevant event profile, so public-health filters do not appear for unrelated event types. Stable internal codes keep existing assignments and integrations intact when display labels are translated or revised.

### Taxonomy coverage

After the core event and public-health profile attributes are applied, the remaining controlled vocabularies are:

| Dimension | Selection | Requirement |
| --- | --- | --- |
| Action field | Multiple | At least one term |
| Provider type | Single parent and optional refinement | Required |
| Service or event type | Single | Required |
| Target group | Multiple | At least one baseline term |
| Costs, fees, and funding | Multiple | Optional |
| Accessibility | Multiple | Optional |
| Further information | Multiple | Optional |

### Action field

- **Code:** `action_field`
- **Selection:** Multiple
- **Purpose:** Main subject areas used to classify the offer

Terms:

- Begegnung/Austausch
- Beratung/Familienhilfe
- Erholung/Entspannung/Stressmanagement
- Ernährung/Kochen
- Kultur & Freizeit
- Nachbarschaftshilfe & Ehrenamt
- Selbsthilfegruppen
- Sport & Bewegung
- Umgang mit Computer, Tablet, Smartphone
- Spielen
- (Sexualisierte) Gewalt, Mobbing, Extremismus
- Sexualität
- Sucht
- Mentale Gesundheit

### Provider type

- **Code:** `provider_type`
- **Selection:** One parent term and, where available, one refinement
- **Purpose:** Type of organisation providing the offer

| Parent term | Refinement terms |
| --- | --- |
| Bildungseinrichtung | Kindergarten/Hort; Grundschule; Weiterführende Schule; Hochschule; Volkshochschule |
| Gesundheitsdienstleister | Krankenhaus; Gesundheitszentrum; Arztpraxis; Fachklinkik; Rehaklinik; Apotheke; Psychotherapeutische Praxis; Ergotherapie; Logotherapie; Physiotherapie |
| Privater Leistungserbringer | Sportstudio; Heilpraktiker |
| Zivilgesellschaftliche Organisatin/zivilgesellschaftlicher Zusammenschluss | Selbsthilfegruppe; Verein; Nachbarschaftstreff |
| Krankenkasse | — |
| Gemeinschafts- / Begegnungsstätte | — |
| Kultureinrichtung | — |
| Kommune | — |
| Quartiersmanagement | — |
| Gesundheitsamt | — |
| Sozialpsychatrischer Dienst | — |
| Beratungseinrichtung | — |
| Religions- / Glaubensgemeinschaft | — |
| Kinder- und Jugendarbeit | — |
| Inklusionsbetrieb | — |
| Werkstatt für Menschen mit einer Behinderung | — |
| Gesundheitstreff | — |
| Servicezentrum | — |
| Freizeiteinrichtung | — |
| Wohlfahrtsverband | AWO, Caritas, Diakonie, DRK, Der Paritätische etc.; Caritas; Diakonie; DRK; Der Paritätische |
| Stiftung | — |
| Stadtentwicklung / Wohnungsbaugesellschaft | — |

The category system permits a free-text value when no provider type fits.

### Service or event type

- **Code:** `service_type`
- **Selection:** Single
- **Purpose:** Format in which the offer is delivered

Terms:

- Sprechzeit/Sprechstunde
- Kurs
- Workshop
- Infoveranstaltung
- Seminar
- Fortbildung
- Beratung
- Pflege
- Vortrag
- Treff
- Vorsorgetermin
- Tagesstrukturierende Angebote
- Unterstütztes Wohnen
- Besondere Wohnform
- Selbsthilfegruppe

The category system permits a free-text value when no service type fits.

### Target group

- **Code:** `target_group`
- **Selection:** Multiple
- **Purpose:** People for whom the offer is intended
- **Typed detail:** `profile.target_age_note` stores a free-text age range

Baseline terms:

- Frühe Kindheit (0-6)
- Frühe Kindheit (0-3)
- Kitaalter/-phase (3-6)
- Jugendliche (10-18)
- Junge Erwachsene (18-25)
- Erwachsene
- Seniorinnen/Senioren

Specialization terms:

- Interessierte Fachpersonen aus Fachbereich/Zielgruppe
- Menschen mit kognitiven Behinderung
- Menschen mit einer körperlichen Behinderung
- Menschen mit einer psychischen Erkrankung/seelischen Behinderung
- Menschen mit riskantem Konsumverhalten
- Menschen mit einer Sinnesbehinderung
- Menschen mit einer Suchterkrankung
- Menschen mit Demenz/kognitiven Beeinträchtigungen
- Menschen mit körperlichen Beeinträchtigungen
- Menschen mit psychischen/seelischen Beeinträchtigungen
- Pflegende Angehörige oder vergleichbar Nahestehende
- Menschen mit Behinderung
- Familien
- Schwangere
- Eltern
- Mütter
- Väter
- Menschen mit Migrationsgeschichte
- LGBTQIA+
- Männlich
- Weiblich
- Divers
- Menschen ohne Krankenversicherung

### Costs, fees, and funding

- **Code:** `cost_or_funding`
- **Selection:** Multiple
- **Purpose:** Cost and funding categories used for filtering
- **Typed details:** Price, reduced price, insurance eligibility, and subsidy programme are stored in the public-health profile

Terms:

- Förderfähiger Präventionskurs der Krankenkasse
- Zuschuss der Krankenkasse
- Krankenkassenleistung
- Kostenpflichtig
- Ermäßigung verfügbar
- Gegen Spende
- Vergünstigung für BuT-berechtigte Kinder (Bildungspaket)
- Kostenlos
- Sonstiger Zuschuss möglich

Multiple selection supports combinations such as “Kostenpflichtig” and “Ermäßigung verfügbar.”

### Accessibility

- **Code:** `accessibility`
- **Selection:** Multiple
- **Purpose:** Accessibility features available at the offer

Terms:

- Barrierefreie Toilette
- Sprachunterstützung
- Aufzüge vorhanden
- Aufzüge geeignet für Elektrorollstuhl
- Behindertenparkplätze
- Rollstuhlgerecht
- Leichte Sprache
- Zugang schwellenfrei oder mit Rampe
- Gebärdendolmetscher*in
- Induktionsschleife oder FM-Anlage für Schwerhörige
- Reizarme Umgebung, Ruheraum, viel Platz
- Taktiles Leitsystem für blinde Menschen
- Assistenz/Begleitperson erlaubt

### Further information

- **Code:** `further_information`
- **Selection:** Multiple
- **Purpose:** Additional practical features of the offer
- **Typed detail:** `profile.transit_note` stores nearby public-transport stops or access details

Terms:

- Gut mit ÖPNV erreichbar
- Kinderbetreuung vor Ort
- Parkplätze vorhanden
- Bring- und Abholservice
- Fahrradabstellanlage vorhanden
- Dusch- und Waschraum vorhanden
- Umkleideräume vorhanden
- Räume klimatisiert
- Anonym

## Sources, citation, and licence

The category system was developed for Healthy Neighbourhoods 2.0. Categories were largely adopted from the named platforms and publications, sometimes with minor wording changes that preserve their meaning. Additional categories were developed within the project. Mein Großlohe served as the principal reference.[^1][^2]

Additional research sources are:

- Gesund in München, City of Munich[^3]
- GuterPlan.info, Landkreis Breisgau-Hochschwarzwald and City of Freiburg[^4]
- gesundesWND, Landkreis Sankt Wendel[^5]
- Borutta et al. (2021), “Entwicklung und Implementierung quartiersbezogener Interventionen,” in _Gesunde Quartiere_, pp. 233–264[^6]
- _Leitfaden Prävention_, GKV-Spitzenverband, version dated 17 December 2025[^7]
- Hamburgische Arbeitsgemeinschaft für Gesundheitsförderung e.V.[^8]

### Preferred citation

> Behde, D., Köse, G. B., & Pohlan, J. (2026). _Filterkategoriensystem für Public Health Angebote und Services._

The material is licensed under [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) (`CC BY-SA 4.0`).

---

[^1]: Gesunde Quartiere 2.0. “Healthy Neighbourhoods 2.0 project and HAGIS updates.” https://gesundequartiere.de/index.php/aktuelles/

[^2]: HAW Hamburg. “Mein Großlohe — Gesundheitsangebote rund um Großlohe.” https://mein-grosslohe.de/

[^3]: Landeshauptstadt München. “Gesund in München.” https://www.gesund-in-muenchen.de/services

[^4]: Landkreis Breisgau-Hochschwarzwald and City of Freiburg. “GuterPlan.info.” https://guterplan.info/

[^5]: Landkreis Sankt Wendel. “gesundesWND.” https://gesundes-wnd.de/

[^6]: Borutta, J. S., Buchcik, J., Busch, S., Jürgensen, I.-N., Mindermann, N., Pohlan, J., Schattenschneider, R., von Mendelsloh, F., Westenhöfer, J., & Yosifova, E. (2021). “Entwicklung und Implementierung quartiersbezogener Interventionen.” In J. Westenhöfer, S. Busch, J. Pohlan, O. von dem Knesebeck, & E. Swart (Eds.), _Gesunde Quartiere: Gesundheitsförderung und Prävention im städtischen Kontext_ (pp. 233–264). oekom Verlag. https://www.oekom.de/buch/gesunde-quartiere-9783962383060

[^7]: GKV-Spitzenverband. (2025). “Leitfaden Prävention — Fassung vom 17. Dezember 2025.” https://www.gkv-spitzenverband.de/krankenversicherung/praevention_selbsthilfe_beratung/praevention_und_bgf/leitfaden_praevention/leitfaden_praevention.jsp

[^8]: Hamburgische Arbeitsgemeinschaft für Gesundheitsförderung e.V. “HAG.” https://www.hag-gesundheit.de/home
