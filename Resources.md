- [Architecture](#architecture)
- [Specifications](#specifications)
- [Deployments](#deployments)
- [Software](#software)

# Architecture

<a href="https://github.com/wmo-im/new-oscar-architecture/blob/main/architecture/c4.container-option-1.png"><img alt="WIGOS Metadata System C4 component diagram" src="https://github.com/wmo-im/new-oscar-architecture/blob/main/architecture/c4.container-option-1.png?raw=true" width="800"/></a>

<a href="https://github.com/wmo-im/new-oscar-architecture/blob/main/architecture/c4.container-option-2.png"><img alt="WIGOS Metadata System C4 component diagram" src="https://github.com/wmo-im/new-oscar-architecture/blob/main/architecture/c4.container-option-2.png?raw=true" width="800"/></a>

# Specifications
- WIGOS Metadata Record (WMDR2)
  - [specification (DRAFT)](https://wmo-im.github.io/wmdr2) ([working area](https://github.com/wmo-im/wmdr2))
  - [schemas](https://github.com/wmo-im/wmdr2/tree/main/schemas)
  - [codelists](https://codes.wmo.int/wmdr) ([working area](https://github.com/wmo-im/wmds))
- WIS2 Topic Hierarchy (WTH)
  - [codelists](https://codes.wmo.int/wis) ([working area](https://github.com/wmo-im/wis2-topic-hierarchy))
- WIS2 Notification Message (WNM)
  - [specification](https://wmo-im.github.io/wis2-notification-message) ([working area](https://github.com/wmo-im/wis2-notification-message))
- WIS2 Monitoring Events (WME)
  - [specification](https://wmo-im.github.io/wis2-monitoring-events) ([working area](https://github.com/wmo-im/wis2-monitoring-events))

# Deployments

| Component | URL | Software | Contact | Notes |
|-----------|---|---|------|-------|
|Global Observing Facility Catalogue | https://wmo-resource-catalogue.labs.wis2dev.io/collections/wigos-observing-facility-metadata | [wmo-resource-catalogue](https://github.com/wmo-im/wmo-resource-cstalogue) |@tomkralidis        | TBD    |
|WIGOS Node | TBD | TBD | TBD | TBD |
|WIGOS Portal | TBD | TBD | TBD | TBD |

# Software

(in alphabetical order)

|Technology |Function |Standards |Related WMSR component|
|---|---|---|---|
| [mosquitto](https://mosquitto.org)|PubSub server/broker|MQTT|WIGOS Node|
| [pygeometa](https://geopython.github.io/pygeometa)|Obsrving facility metadata generation |WMDR2|GOFC|
| [pygeoapi](https://pygeoapi.io)|API server|OGC API|GOFC|
| [pyoscar](https://github.com/wmo-cop/pyoscar)|OSCAR/Surface Python client|WMDR1||
| [pywmdr](https://github.com/wmo-im/pywcmp)|Observing facility metadata validation, WMDR1 migration|WMDR2|GOFC|
| [pywis-pubsub](https://github.com/wmo-im/pywis-pubsub) | Publish-Subscribe, Download | MQTT, GeoJSON |WIGOS Node, GOFC|
| [pywis-topics](https://github.com/wmo-im/pywis-topics) | Publish-Subscribe | MQTT|WTH|
| [pywmocat](https://github.com/wmo-im/pywmocat)|WIGOS GOFC client|WMDR2|GOFC|
| [wigosbox](https://github.com/World-Meteorological-Organization/wigosbox)|WIGOS Node Reference Implementation|WMDR2|WIGOS Node|
| [wis2box](https://docs.wis2box.wis.wmo.int)|WIS2 Node reference implementation|WIS2 core (all)|WIS2 Node|
| [wmo-resource-catalogue](https://github.com/wmo-im/wmo-resource-catalogue)|WMO Resource Catalogue Reference Implementation|OGC API, WMDR2|GOFC|
