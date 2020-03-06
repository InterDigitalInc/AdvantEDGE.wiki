The recommended AdvantEDGE platform upgrade procedure is as follows:
- [Uninstall AdvantEDGE](#uninstall-advantedge)
- [Get latest release](#get-latest-release)
- [Build AdvantEDGE](#build-advantedge)
- [Deploy AdvantEDGE](#deploy-advantedge)

## Uninstall AdvantEDGE
To uninstall AdvantEDGE, begin by terminating any running scenario using the frontend. When terminated, you may run the following _meepctl_ commands to remove the core & dependency micro-services:

```
meepctl delete core
meepctl delete dep
```

> **NOTE:** The _meepctl_ tool uses the _.meepctl-repocfg.yaml_ file in the cloned AdvantEDGE repository to determine which core & dependency micro-services belong to a release. The _meepctl_ tool verifies that the configured git directory has a compatible version before executing commands. For this reason, it is important that you uninstall the old AdvantEDGE version before fetching the latest release and installing a new _meepctl_ version.

## Get latest release
Get the latest release code from the [AdvantEDGE github repo](https://github.com/InterDigitalInc/AdvantEDGE) by pulling the latest updates from the _master_ branch or cloning the latest repo.

## Upgrade meepctl
Build & deploy the new _meepctl_ tool using [this procedure](https://github.com/InterDigitalInc/AdvantEDGE/wiki/build-advantedge#build--install-meepctl).

> **NOTE:** You may need update the configured git directory in the _meepctl_ tool if the latest release is in a new location.

## Build AdvantEDGE
To build a new release, you must do the following:
- Upgrade _meepctl_ tool
- Use _meepctl_ to build platform micro-services

> **NOTE:** You may need update the configured git directory in the _meepctl_ tool if the latest release is in a new location.

The build procedure is documented [here](https://github.com/InterDigitalInc/AdvantEDGE/wiki/build-advantedge).

## Deploy AdvantEDGE
Deploy the latest release using [this procedure](https://github.com/InterDigitalInc/AdvantEDGE/wiki/deploy-advantedge).