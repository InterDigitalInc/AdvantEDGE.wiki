# Radio Network Information (RNI)
The RNI Service provides radio network related information to mobile edge applications, including:
- radio network conditions
- measurement information related to the user plane (3GPP)
- information about devices connected to the radio node(s) associated with the mobile edge host and their radio access bearers
- updates on information related to devices as they move across the network

## API Version
- Radio Network Information Service is compliant with the ETSI MEC012 Specification, v2.1.1:
  - [ETSI GS MEC 012 V2.1.1](https://www.etsi.org/deliver/etsi_gs/MEC/001_099/012/02.01.01_60/gs_mec012v020101p.pdf)
  - [ETSI Forge - Radio Network Information API repository](https://forge.etsi.org/rep/mec/gs012-rnis-api)
  - [ETSI Forge - Swagger UI - Radio Network Information API](https://forge.etsi.org/swagger/ui/?url=https://forge.etsi.org/rep/mec/gs012-rnis-api/raw/stf593-final/RniAPI.yaml)
- API
  - [API Definition](https://github.com/InterDigitalInc/AdvantEDGE/tree/master/docs/api-rnis)
  - Based on OpenAPI Specification (OAS) 3.0

## RNI Service Design and Implementation options
- RNI service is implemented as a single sandbox pod within AdvantEDGE, providing service for all applications running as part of that sandbox

- 3 components:
  - Northbound Interface (NBI) & Core - (tightly coupled) implements the RNI Service API & internal service logic
  - Southbound Interface (SBI) - (decoupled from NBI/Core) implements glue logic between AdvantEDGE & the NBI/Core

  - Threads:
    - Main thread      - (NBI/Core) Handles requests to the RNI Service API (server) from users (i.e. scenario pods)
    - NBI event thread - (NBI/Core) Handles event channel from SBI (for RNI Service subscriptions)
    - SBI event thread - (SBI) Handle events from AdvantEDGE (scenario updates, mobility events, etc.) & updates Loc. Service database)

  - Supports hot-restart
    - User / app subscriptions with and without a duration parameter survive RNI service pod restarts
  <br>