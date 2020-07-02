This page describes deployment details of AdvantEDGE default configuration.

## Deployment cheat sheet
The following steps are a summary of the steps to follow to perform specific AdvantEDGE tasks.<br>
Requires _Runtime & Build environment setup_ + `git clone https://github.com/InterDigitalInc/AdvantEDGE.git`

Bootstrapping (first time & after repo upgrade)

No  | Description | Command
--- | --- | ---
1   | `./go-apps/meepctl/install.sh`        | Build & install meepctl CLI tool
2   | `meepctl config ip <your-ip>`         | Configure meepctl
3   | `meectl config gitdir <path-to-git>`  | Configure meepctl
4   | `meepctl deploy dep`                  | Deploy dependencies pods
5   | `meepctl build all`                   | Build core pods
6   | `meepctl dockerize all`               | Generate core pod containers
7   | `meepctl deploy core`                 | Deploy platform core pods

- _skip #2/3 on version change_
- _skip #1/2/3 on restart all_
- _skip #1/2/3/4 on recompile & restart without changing deps_

Shutting down

No  | Description | Command
--- | --- | ---
1   | `meepctl delete core`         | Deletes platform core pods
2   | `meepctl delete dep`          | Deletes dependencies pods

Manually cleaning un-terminated sandbox pods after deleting platform
```
helm ls --short | grep <sandbox-name> | xargs -L1 helm delete --purge
```
Manually cleaning un-terminated scenario pods after deleting platform
```
helm ls --short | grep <scenario-name> | xargs -L1 helm delete --purge
```

## Deployment files & paths
The following are common locations where AdvantEDGE resources are installed; path may vary depending on your environment

Location | Usage
--- | ---
`~/.meepctl.yaml`                     | meepctl CLI tool main configuration file
`~/AdvantEDGE/.meepctl-repocfg.yaml`  | meepctl CLI tool repo configuration file
`~/gocode/bin/meepctl`                | meepctl installation folder
`~/.meep/`                            | platform files, pods persistent storage
`~/.meep/active/`                     | active scenarios charts
`~/.meep/certs/`                      | certificates
`~/.meep/codecov/`                    | code coverage reports
`~/.meep/codecov-bak/`                | previous code coverage reports
`~/.meep/couchdb/`                    | couchdb persistent storage
`~/.meep/docker-registry/`            | docker registry persistent storage
`~/.meep/grafana/`                    | grafana persistent storage
`~/.meep/influxdb/`                   | influxdb persistent storage
`~/.meep/omt/`                        | open-map-tiles persistent storage
`~/.meep/postgis/`                    | postgis persistent storage
`~/.meep/tmp/`                        | grafana persistent storage
`~/.meep/user/`                       | user provided resources (fe, swagger, chart-values)
`~/.meep/virt-engine/`                | virt-engine persistent storage




## Deployment ports and ingress
AdvantEDGE platform API and frontend are served via an ingress controller on port 80 & 443<br>
The following table presents a summary of the service exposure table.

Module | type | default
-|-|-
_DEPENDENCY_        |
couchdb             |internal | -
docker-registry     |port     | 30001
grafana             |ingress  | `/grafana`
influxdb            |internal | -
kube-state-metrics  |internal | -
nginx-ingress       |port     | 80/443
open-map-tiles      |ingress  | `/map`<br>`/styles`<br>`/images`<br>`/fonts`<br>`/data`<br>`/leaflet-hash`
postgis             |internal | -
redis               |internal | -
_PLATFORM_          |
meep-platform-ctrl  |ingress  | `/`<br>`/api`<br>`/platform-ctrl`
meep-sandbox-ctrl   |ingress  | `/<sandbox-name>/api`<br>`/<sandbox-name>/sandbox-ctrl`
meep-mon-engine     |ingress  | `/mon-engine`
meep-virt-engine    |internal | -
meep-webhook        |internal | -
_SANDBOX_           |
meep-loc-serv       |ingress  | `/<sandbox-name>/location`
meep-rnis           |ingress  | `/<sandbox-name>/rni`
meep-metrics-engine |ingress  | `/<sandbox-name>/metrics`
meep-mg-manager     |ingress  | `/<sandbox-name>/mgm`
meep-gis-engine     |ingress  | `/<sandbox-name>/gis`
meep-tc-engine      |internal | -
meep-tc-sidecar     |internal | -
