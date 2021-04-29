Topic | Abstract
------|------
[Location Service](#location-service) | AdvantEDGE implementation of ETSI MEC013 specification that can be used by edge applications to gain location information on terminals and network access points.
[Radio Network Information Service](#radio-network-information-service) | AdvantEDGE implementation of ETSI MEC012 specification that can be used by edge applications to gain information about the cellular mobile network.
[Wireless Access Information Service](#wireless-access-information-service) | AdvantEDGE implementation of ETSI MEC028 specification that can be used by edge applications to gain information about the WLAN network.
[Application State Transfer Service](#application-state-transfer-service) | AdvantEDGE proprietary implementation of a state transfer service that can be used by edge applications to transfer a state to another applciation instance.
NEXT STEP: [Platform APIs](#next-step) |

-----
## Location Service
AdvantEDGE provides a built-in Location Service implementation that integrates with scenarios.

This service provides the following capabilities:
- _Learning location of a device within the network_
- _Learning information on all devices located within a zone or connected to a point-of-access_
- _Getting real-time updates on device location as they move across the network_

Want to know more about Location service: [Location Service](https://github.com/InterDigitalInc/AdvantEDGE/wiki/overview-location-service)

-----
## Radio Network Information Service
AdvantEDGE provides a built-in RNIS implementation that integrates with scenarios.

This service provides the following capabilities:
- _Learning radio network conditions_
- _Performing user plane measurements_
- _Learning about devices connected to the radio node(s) associated with the mobile edge host and their radio access bearers_
- _Getting real-time updates on devices radio conditions as they move across the network_

Want to know more about RNIS: [Radio Network Information Service](https://github.com/InterDigitalInc/AdvantEDGE/wiki/overview-rnis)

-----
## Wireless Access Information Service
AdvantEDGE provides a built-in WAIS implementation that integrates with scenarios.

This service provides the following capabilities:
- _Learning terminal (station or STA) information_
- _Learning access-point information_
- _Getting real-time updates on devices WLAN conditions as they move across the network_

Want to know more about WAIS: [Wireless Access Information Service](https://github.com/InterDigitalInc/AdvantEDGE/wiki/overview-wais)

-----
## Application State Transfer Service
AdvantEDGE provides a proprietary application state transfer service that facilitates state transfer between edge application instances.

This service provides the following capabilities:
- _Creating & configuring a Mobility Group (MG)_
- _Registering edge applications to the MG_
- _Executing application state transfers_

Want to know more about Application State Transfer: [Application State Transfer](https://github.com/InterDigitalInc/AdvantEDGE/wiki/overview-state-transfer)

----
## Next Step
Learn about the various [Plarform APIs](overview-api) that allows integration of your applications with the AdvantEDGE platform:
- Platform APIs
- Edge Service APIs
