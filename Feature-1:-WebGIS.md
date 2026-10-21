# How to use the WebGIS

## Before you start

The WebGIS uses TOSCA-2 to display geodata provided through GeoServer. You can add available layers and layer groups to the map from the data catalogue. Adding an existing layer to your map is different from uploading or publishing a new dataset.

To provide your own geodata, first obtain approval from the platform administration and arrange the required access and permissions.
## Add layers to the map

1. Open the [WebGIS](https://gq2.dcs.hcu-hamburg.de/).
2. Open the data catalogue on the left, labelled “Datenspeicher” in the German interface.
3. Expand the relevant GeoServer section and select a dataset or layer group.
4. Click “Zur Karte hinzufügen” to add an individual layer, or “Gruppe zur Karte hinzufügen” to add a prepared group of layers.
5. Review the result in the map. Add other datasets as needed to view different topics together.

The instructions below use the German interface labels shown in the current screenshots. A language selector is available in the top-right corner.

## WebGIS interface

<img width="1710" height="472" alt="Bildschirmfoto 2026-10-21 um 11 55 07" src="https://github.com/user-attachments/assets/a063be97-f506-4125-997e-bd40e1ffd169" />

_Figure 1: WebGIS Interface (Source: HAGIS Screenshot)_

| Element | Purpose | How to use it |
|---------|---------|---------------|
| Datenspeicher | Catalogue of available layers and layer groups, organised by GeoServer section. | Expand a section and review the available entries. |
| Dataset entry | Information about an individual layer or a prepared group. | Review the title, data type, tags, and description where available. Groups also show their number of layers. |
| Zur Karte hinzufügen | Adds an existing individual layer to the current map. | Select the dataset you want to display. This does not upload new data. |
| Gruppe zur Karte hinzufügen | Adds a prepared collection of layers to the current map. | Select a group to display its layers together. |
| Map | Main display area for the selected geodata. | Review the selected datasets in their spatial context. |
| Ebenen | Entry point to the map's layer panel on the right. | Open it to access the layer panel. |
| Werkzeugkasten | Panel containing drawing and buffer tools. | Expand the tool you want to use. |

## Use drawing and buffer tools

1. Open “Zeichnen” in the “Werkzeugkasten” panel on the right.
2. Select a geometry mode: “Point”, “Line”, or “Polygon”.
3. Click “Zeichnen starten” and draw the geometry on the map.

A separate “Puffer” section provides access to the buffer tool and its available settings. Drawing a geometry is not the same as publishing a new GeoServer layer.

## Provide your own geodata

**Approval** from the platform administration is required before independently adding new geodata. The administration normally configures the GeoServer connection once; the required access and permissions must be agreed before you begin.

<img width="610" height="278" alt="Bildschirmfoto 2026-10-21 um 11 58 13" src="https://github.com/user-attachments/assets/6a3b0153-cffb-4ec0-a0f0-afe71849d583" />

_Figure 2: Django administration section for Geodata (Source: HAGIS Screenshot)_

1. Prepare and publish the workspace, store, and layer in GeoServer.
2. In the Django administration, open the configured connection under “Geodata Providers” and run the available synchronisation action. Synchronise workspaces before relying on their layers.
3. Review the imported workspaces, stores, and layers. Do not manually recreate provider-owned layer records in Django.
4. Open the imported layer and review its title, description, and publishing state. Resolve synchronisation or publication errors before using it.
5. If a specific appearance is needed, create a style in Django and attach it through a Layer Style Assignment, using the layer inline where available. Only one active default assignment is allowed per layer.
6. Check that the layer is available in the intended WebGIS catalogue section and renders correctly.

Repeat synchronisation to pick up later GeoServer changes. Django-authored layer descriptions and style relationships are preserved. For detailed fields, style formats, and optional sprite assets, see [geodata administration](geodata.md).

## Checks before sharing

- Confirm that the intended datasets are available and load correctly.
- Check that the layer titles, descriptions, and styles are suitable for the intended audience.
- Confirm the intended access settings with the administration. Workspace visibility distinguishes organisation-only access (“Private”) from anonymous read access with owner-organisation write access (“Public”).
- If a layer will also be used in a GeoStory or Calendar event, confirm that its publishing state is “Published” and its “Public” option is enabled.