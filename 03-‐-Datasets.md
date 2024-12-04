# Introduction

Partners to the [Europe's Rail MOTIONAL Project](https://projects.rail-research.europa.eu/eurail-fp1/) is working on making available various datasets available, using the CDM vocabulary. The table below summarizes the available datasets, their origin, their characteristics and the licence under which they are made available.

Please report any anomalies or wishes as __issues in the present repository__.

Also, before you report thousands of apparent anomalies, please remember that the conventions regarding the _representation_ of navigability properties have evolved since RSM 1.2, while the underlying concepts remain the same. Please refer to the [Semantic RSM wiki](https://github.com/UICrail/SemanticRSM/wiki).

# Infrastructure Datasets

| Dataset  | Source | Licence  | Original file<br>(Format) | Notes on dataset | CDM-dataset | CDM-dataset-licence | CDM vocabularies used | Notes on CDM dataset |
| ------------- | -------------  | -------------------- | -------------------------- |  ------------- | ------------- | ------------- | -------------------------- | -------------------------- |
| Baltic Network | Trafikverket  | CC BY-NC-SA 4.0 | XML (Trafikverket schema) | Realistic network with various characteristics, transposed in the Baltic sea for anonymyzation |  (tbc) | CC BY-NC-SA 4.0 | (tbc) | (tbc) |
|  Simplest Example - railML 2.4 | Norwegian Railway Directorate  | CC BY 4.0 (→ Oct 2026) <br> CC BY-ND 4.0 (after Oct 2026)  | railML 2.4: N/A<br>[railML3.2](https://github.com/UICrail/CDM-MOTIONAL/blob/main/datasets/railML%203.2/NRD%20Simplest%20Example%20railML3.2.xml) | Simple network (5 linear elements, 1 platform, a few signals, one bridge) | N/A | CC BY 4.0 (→ Oct 2026)| RSM topology (v1.0rc1), GeoSPARQL | _(For demonstration purposes)_<br>_processing pending_ |
| Simple Example+RTC | Norwegian Railway Directorate |  CC BY 4.0 (→ Oct 2026) <br> CC BY-ND 4.0 (after Oct 2026) | [railML 3.2](https://github.com/UICrail/CDM-MOTIONAL/blob/main/datasets/railML%203.2/Simple%20Example%2BRTC.xml) | Simple network (8 linear elements, a few signals and platforms, one bridge), intended for runtime calculation |  [RDF](https://github.com/UICrail/CDM-MOTIONAL/blob/main/datasets/railML%203.2/Simple%20Example%2BRTC.ttl) | CC BY 4.0 (→ Oct 2026) | RSM topology (v1.0rc1), positioning, GeoSPARQL | _(For demonstration purposes)_<br>focus on topology and geometry, other elements to come |
| Scheibenberg | EU-Rail System Pilar | To be clarified<br>("Open Data") | CCS/TMS Data Model v0.4.2<br>[infra](https://github.com/UICrail/CDM-MOTIONAL/blob/main/datasets/CCS-TMS/Scheibenberg%2C%20June%202024/infra_v0.4.2.xml)<br>[map](https://github.com/UICrail/CDM-MOTIONAL/blob/main/datasets/CCS-TMS/Scheibenberg%2C%20June%202024/map_v0.4.2.xml)  | ------------- | [RDF](https://github.com/UICrail/CDM-MOTIONAL/blob/main/datasets/CCS-TMS/Scheibenberg%2C%20June%202024/scheibenberg.ttl) (single file) | (tbc) | RSM topology, IFC alignment, QUDT | focus on IFC usage and unit representation |
| Sample Railyard| EU-Rail FP1 | CC BY 4.0 | [draw.io](https://github.com/UICrail/CDM-MOTIONAL/blob/main/datasets/draw.io/Sample%20railyard.drawio.xml) (sketch)| Inspired from [OpenTrack document](https://www.opentrack.ch/opentrack/downloads/IT10rail.OpenTrack.Kerwien.pdf) | [RDF](https://github.com/UICrail/CDM-MOTIONAL/blob/main/datasets/draw.io/output(15).ttl) | CC BY 4.0 | RSM topology, GeoSPARQL | focus on topology, other elements to come |
| Sankt Pölten area| EU-Rail FP1 | Track geometry © OpenStreetMap under ODbL | [GeoJSON](https://github.com/UICrail/CDM-MOTIONAL/blob/main/datasets/OpenStreetMap/Sankt_P%C3%B6lten.geojson)| Extract using Turbo Overpass | [RDF](https://github.com/UICrail/CDM-MOTIONAL/blob/main/datasets/OpenStreetMap/Sankt_P%C3%B6lten.ttl) [KML](https://github.com/UICrail/CDM-MOTIONAL/blob/main/datasets/OpenStreetMap/Sankt_P%C3%B6lten.kml) | EUPL-1.2<br>Track geometry © OpenStreetMap under ODbL | RSM topology (v1.0rc1), GeoSPARQL | focus on topology and OSM geometry. With KML output for visual check (can be viewed on Google Earth, QGIS...) |

# Rolling Stock Datasets

Upcoming "soon"

| Dataset  | Source | Licence  | Format | Notes on dataset | CDM-dataset | CDM vocabularies used | Notes on CDM dataset |
| ------------- | -------------  | -------------------- | -------------------------- |  ------------- | ------------- | -------------------------- | -------------------------- |
