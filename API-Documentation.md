AdvantEDGE has an integrated frontend GUI (described [here](https://github.com/InterDigitalInc/AdvantEDGE/wiki/frontend-concepts) & [here](https://github.com/InterDigitalInc/AdvantEDGE/wiki/gui-overview)) that can initially be used to perform most platform operations.

Advanced users may however want to integrate their software with some of the AdvantEDGE platform's APIs to experiment with more complex use cases.

Reasons may vary, but here's a few examples where integration is useful:
1. Software triggers Mobility Events of UEs (ex: a car simulator)
1. Software changes network characteristics of a PoA (ex: signal strength simulator, load simulation, algorithm training, etc.)
1. Software automation (ex: scenario lifecycle management)
1. Software reads metrics from the platform (ex: plot graphs)

This section describes how to learn, integrate and use the various AdvantEDGE APIs

- [APIs Overview](#apis-overview) - High level description
- [Working with APIs](#working-with-apis) - Finding/Viewing/Experimenting/Interfacing<br>
  - Micro-Service APIs:
    - [Platform Controller API](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/api-platform-ctrl/README.md)
    - [Sandbox Controller API](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/api-sandbox-ctrl/README.md)
    - [Monitoring Engine API](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/api-mon-engine/README.md)
    - [GIS Engine API](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/api-gis-engine/README.md)
    - [Metrics API](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/api-metric-engine-v2/README.md)
    - [Location API](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/api-location/README.md)
    - [RNIS API](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/api-rnis/README.md)
    - [WAIS API](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/api-wais/README.md)
    - [Application State Transfer API](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/api-mg-manager/README.md)
  - Notification APIs:
    - [Metrics Notification API](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/api-metrics-engine-notif/README.md)
    - [Application State Transfer Notification API](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/api-mg-manager-notif/README.md)


  We currently do not provide documentation on ETSI MEC Services (Location, RNIS & WAIS) in markdown format in the Wiki; instead they are documented via SwaggerUI documentation. If AdvantEDGE is running, SwaggerUI API details are available here `https://<your-platform-ip>/<your-sandbox-name>/api`; alternatively we provide links to SwaggerUI publicly hosted on ETSI Forge (look for `Callbacks` under the Subscription endpoints):
  - [Location API on ETSI Forge](https://forge.etsi.org/swagger/ui/?url=https://forge.etsi.org/gitlab/mec/gs013-location-api/raw/stf593/LocationAPI.yaml)
  - [RNIS API  on ETSI Forge](https://forge.etsi.org/swagger/ui/?url=https://forge.etsi.org/gitlab/mec/gs012-rnis-api/raw/stf593/RniAPI.yaml)
  - [WAIS API  on ETSI Forge](https://forge.etsi.org/swagger/ui/?url=https://forge.etsi.org/gitlab/mec/gs028-wai-api/raw/stf593/WlanInformationApi.yaml)


## APIs Overview
AdvantEDGE is a RESTful system and as such it exposes various REST-compliant APIs. These allow external users to interact with the platform.

The APIs are subdivided in two categories: the Controller API and Edge Services APIs

_Controller API_ is the main entry point into the platform to perform CRUD operations on the scenarios & sandboxes, control scenario lifecycle, inject events in active scenarios, control GIS automations, monitor platform state and much more.<br>
Technically, the _Controller API_ is a composition of multiple different APIs that are combined by the Ingress controller to look as a single monolithic API.<br>By default the controller API is exposed on port 80 & 443 of the node where AdvantEDGE is deployed.

_Edge Services APIs_ are independent built-in edge services offered out-of-the-box by AdvantEDGE. These services typically do not play a role at the platform level but are mainly services targeted to be used by an edge application running as part of a scenario. These services are also exposed externally via the ingress controller - they are typically used be a user's edge application running internally or externally to the platform.

The following edge services are currently offered:

Service | Description
---------|------------
_[Location](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/api-location/README.md)_   | An Edge Service that allow edge application to learn & be notified of UE location based on ETSI-MEC 013 Location API specification
_[Radio Network Information](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/api-rnis/README.md)_   | An Edge Service that allow edge application to learn & be notified about cellular radio network conditions, measurement information related to the user plane (3GPP) and devices connected to the radio node(s) based on ETSI-MEC 012 RNIS API specification
_[WLAN Access Information](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/api-wais/README.md)_   | An Edge Service that allow edge application to learn & be notified about WLAN radio network conditions and devices connected to the WLAN node(s) based on ETSI-MEC 028 WAIS API specification
_[Application State Transfer](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/api-mg-manager/README.md)_ | An Edge Service that facilitates UE state transfer between edge application instances

## Working with APIs
AdvantEDGE follow the [OpenAPI Specification](https://github.com/OAI/OpenAPI-Specification) (OAS) standard to define the platform APIs. Our APIs are currently aligned on OAS 2.0 version of the standard (formerly known as Swagger 2.0)

As such, AdvantEDGE APIs benefit from a rich eco-system of tools to facilitate integration as described below.
###### Finding API Specification
In the GitHub repo, each application/package offering an API has a swagger.yaml file in its tree containing the specification.

This specification file can be found under the _"component-name"/api/_ folder for Go language and under _component-name"/src/api/"_ folder for JS language

For example, the platform controller's API is found here: [AdvantEDGE/go-apps/meep-platform-ctrl/api/](https://github.com/InterDigitalInc/AdvantEDGE/tree/master/go-apps/meep-platform-ctrl/api)

Finally note that not all component of the system offer a REST API.
###### Viewing API Specification
While YAML format is a convenient way to define an API, it is not a user friendly one to look at the API and understand its structure and details.

For that reason, AdvantEDGE provides a specification viewer with the AdvantEDGE Controller. Once the AdvantEDGE platform is deployed, simply access the _your-ip-address/api/_ endpoint from a browser to access the Swagger UI. For sandbox-specific APIs, simply access the _your-ip-address/your-sandbox-name/api/_ endpoint.

Swagger-UI (shown below) provides a convenient point-and-click interface to view API details (by clicking an operation) and a drop down menu (top right) to select the desired API.
![swagger-ui](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/swagger-ui.png)

###### Experimenting with API
There are various ways to experiment with AdvantEDGE APIs.

One convenient way is to do it directly from Swagger-UI.
As shown below, when you expand an operation to view details, the Swagger-UI offers a _Try It Out_ button (right side) that allows to send the corresponding REST request to the live running system.
![swagger-try-it-out](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/swagger-try-it-out.png)

This is useful to quickly ramp-up on an API functionality.

Alternatively, CLI curl or numerous browser integrated HTTP probing solutions can be used to achieve the same result.

> **IMPORTANT NOTE**<br>
_Try It Now_ functionality is not supported for Notification APIs since these have  to be implemented by the service user.<br><br>For example, _Location Service Subscription Notification Callback REST API_ is an API implemented by a user of the _Location Service REST API_ <br>Therefore, _Try It Now_ works for _Location Service_ but not for _Location Service Subscription Notification Callback_

###### Interfacing with API
Interfacing with AdvantEDGE APIs can be done following different methods.

Using the specifications, a user could invoke AdvantEDGE HTTP endpoints direclty from software (using a HTTP library) or from a script (using curl or similar tool). This method works but is not optimal.

A convenient alternative is using a code-generator to create a client package from the API specification. The package is subsequently integrated in your user codebase. As maintainers of this project, this what we do. Below, we detail the approach to help achiving this task for your user application.

Since AdvantEDGE specifications follow the OAS 2.0 - we use the swagger-codegen from [this repo](https://github.com/swagger-api/swagger-codegen)

Swagger-codegen can generate client packages for many different languages:
```
java -jar swagger-codegen-cli.jar
Available languages: [ada, ada-server, akka-scala, android, apache2, apex, aspnetcore, bash, csharp, clojure, cwiki, cpprest, csharp-dotnet2, dart, dart-jaguar, elixir, elm, eiffel, erlang-client, erlang-server, finch, flash, python-flask, go, go-server, groovy, haskell-http-client, haskell, jmeter, jaxrs-cxf-client, jaxrs-cxf, java, inflector, jaxrs-cxf-cdi, jaxrs-spec, jaxrs, msf4j, java-pkmst, java-play-framework, jaxrs-resteasy-eap, jaxrs-resteasy, javascript, javascript-closure-angular, java-vertx, kotlin, lua, lumen, nancyfx, nodejs-server, objc, perl, php, powershell, pistache-server, python, qt5cpp, r, rails5, restbed, ruby, rust, rust-server, scala, scala-gatling, scala-lagom-server, scalatra, scalaz, php-silex, sinatra, slim, spring, dynamic-html, html2, html, swagger, swagger-yaml, swift4, swift3, swift, php-symfony, tizen, typescript-aurelia, typescript-angular, typescript-inversify, typescript-angularjs, typescript-fetch, typescript-jquery, typescript-node, undertow, ze-ph, kotlin-server]
```

> **NOTE v2 vs v3 swagger-codegen**<br>
As explained [here](https://github.com/swagger-api/swagger-codegen#versioning), both version support OAS 2.0 but differently
- v2 swagger-codegen supports natively OAS 2.0 specs<br>
- v3 swagger-codegen supports natively OAS 3.0 specs and supports OAS 2.0 via spec conversion prior to code generation<br><br>
To avoid unexpected results, we recommend sticking with v2 swagger-codegen since we use v2 internally

We currently use [Version 2.4.9](https://github.com/swagger-api/swagger-codegen/releases/tag/v2.4.9) - The pre-compiled JAR file can be obtained directly via<br>

```
wget http://central.maven.org/maven2/io/swagger/swagger-codegen-cli/2.4.9/swagger-codegen-cli-2.4.9.jar -O swagger-codegen-cli.jar
```

Help from the tool can be obtained via
```
# general help
java -jar swagger-codegen-cli.jar help

# generate command help
java -jar swagger-codegen-cli.jar help generate
```
Finally, here are some code-gen examples for generating the AdvantEDGE Controller client package for various languages
```
# Generating Controller Client API (go)'
java -jar swagger-codegen-cli.jar generate -i meep-platform-ctrl-api.yaml -l go -o ./platform-ctrl-client/go -DpackageName=client
# Generating Controller Engine Client API (python)'
java -jar swagger-codegen-cli.jar generate -i meep-platform-ctrl-api.yaml -l python -o ./platform-ctrl-client/python -DpackageName=client
# Generating Controller Engine Client API (javascript)'
java -jar swagger-codegen-cli.jar generate -i meep-platform-ctrl-api.yaml -l javascript -o ./platform-ctrl-client/js/
```
How to use the generated package from your codebase is described in the generated README file.
