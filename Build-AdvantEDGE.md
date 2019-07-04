## Prerequisites

- Set up [AdvantEDGE Development Environment](https://github.com/InterDigitalInc/AdvantEDGE/wiki/development-environment)

## Build & Install meepctl

The [_meepctl CLI tool_](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/meepctl/meepctl.md) tool is built & installed using a bash script.

```
cd ~/AdvantEDGE/go-apps/meepctl
./install.sh
```

A first time install of meepctl must also be configured.

```
meepctl config ip <your-node-ip>
meepctl config gitdir /home/<user>/AdvantEDGE

# To view current meepctl configuration
meepctl config
```

## Build AdvantEDGE micro-services

The [_meepctl CLI tool_](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/meepctl/meepctl.md) is used to build the AdvantEDGE binaries using the [_meepctl build_](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/meepctl/meepctl_build.md) command.

```
meepctl build all

# To build a single micro-service:
# meepctl build <micro-service name>
```

>**NOTE**<br>
Linters are run by default on every build. To disable linting use the `--nolint` flag.

This command generates the _core_ micro-service binaries, as well as the frontend web application.

To deploy the new binaries, follow the [Deploy AdvantEDGE](https://github.com/InterDigitalInc/AdvantEDGE/wiki/deploy-advantedge) procedure.
