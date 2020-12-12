# Location Service
The Location Service provides Edge Applications with location information about devices including:
  - Location of a device within the network (PoA, zone)
  - Information on all devices connected within a zone or connected to a point of access
  - Updates on device location changes, as devices move across the network (zones, points of access, etc.)

## API Version
- Location Service is compliant with the ETSI MEC013 Specification, v2.1.1:
  - [ETSI GS MEC 013 V2.1.1](https://www.etsi.org/deliver/etsi_gs/MEC/001_099/013/02.01.01_60/gs_mec013v020101p.pdf)
  - [ETSI Forge - Location API repository](https://forge.etsi.org/gitlab/mec/gs013-location-api)
  - [ETSI Forge - Swagger UI - Location API](https://forge.etsi.org/swagger/ui/?url=https://forge.etsi.org/rep/mec/gs013-location-api/raw/stf593-final/LocationAPI.yaml)
- MEC013 OMA references:
  - [RESTful Network API for Zonal Presence](http://www.openmobilealliance.org/release/REST_NetAPI_ZonalPresence/V1_0-20160308-C/OMA-TS-REST_NetAPI_ZonalPresence-V1_0-20160308-C.pdf)
  - [RESTful Network API for Terminal Location](https://www.openmobilealliance.org/release/TerminalLocationREST/V1_0_1-20151029-A/OMA-TS-REST_NetAPI_TerminalLocation-V1_0_1-20151029-A.pdf)
- API
  - [API Definition](https://github.com/InterDigitalInc/AdvantEDGE/tree/master/docs/api-location)
  - Based on OpenAPI Specification (OAS) 3.0

## Location Service Design and Implementation
- Location service is implemented as a single sandbox pod within AdvantEDGE, providing service for all applications running as part of that sandbox

- 3 components:
  - Northbound Interface (NBI) & Core - (tightly coupled) implements the Location Service API & internal service logic
  - Southbound Interface (SBI) - (decoupled from NBI/Core) implements glue logic between AdvantEDGE & the NBI/Core

- Threads:
  - Main thread      - (NBI/Core) Handles requests to the Location Service API (server) from users (i.e. scenario pods)
  - NBI event thread - (NBI/Core) Handles event channel from SBI (for Location Service subscriptions)
  - SBI event thread - (SBI) Handle events from AdvantEDGE (scenario updates, mobility events, etc.) & updates Loc. Service database)

- Supports hot-restart
  - User / app subscriptions with and without a duration parameter survive location service pod restarts

## Sequence diagrams

[![master](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/flow-mob-event.png)](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/flow-mob-event.png)
