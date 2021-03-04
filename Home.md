![AdvantEDGE-logo](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/AdvantEDGE-logo_Blue-01.png)

------

> **_NEW!_**  --  Reaching out to the team is now easier than ever:  -- just initiate a [discussion](https://github.com/InterDigitalInc/AdvantEDGE/discussions)

------

AdvantEDGE is a Mobile Edge Emulation Platform (MEEP) that runs on Docker & Kubernetes.

AdvantEDGE provides an emulation environment, enabling experimentation with Edge Computing Technologies, Applications, and Services.  The platform facilitates exploring edge / fog deployment models and their impact on applications and services in short and agile iterations.

## Motivation

- [x] **Accelerate Mobile Edge Computing adoption**
- [x] **Help Discover new edge application use cases & services**
- [x] **Help answer questions such as:**
  - Where should my application components be located in the edge network?
  - How do network characteristics (such as latency, jitter, and packet loss) impact my application or service?
  - How will my application behave when the user moves within and across access networks?

## Intended Users

- [x] **Edge Application Developers**
- [x] **Edge Network and Service Designers**
- [x] **Edge Researchers**
- [x] **Technologists that are simply interested learning how the Edge works**

## Concepts

Understanding AdvantEDGE core concepts is necessary to effectively use the platform.

Before getting started we recommend familiarity with key [AdvantEDGE platform concepts](https://github.com/InterDigitalInc/AdvantEDGE/wiki/platform-concepts)

## Getting started

- [Setup runtime environment (Ubuntu/Dockers/Kubernetes/Helm)](https://github.com/InterDigitalInc/AdvantEDGE/wiki/runtime-environment)

- Clone the AdvantEDGE repo
  ```
  git clone https://github.com/InterDigitalInc/AdvantEDGE.git
  ```
  > **Note:** Assumes local gitdir = `~/AdvantEDGE`

- Obtain AdvantEDGE binaries
  - [Build from source](#building)
  - Optionally use pre-built binaries (from GitHub release)
    ```
    # Get bin folder tarball from desired release
    cd ~/AdvantEDGE
    tar -zxvf advantedge.<version>.linux-amd64.tar.gz
    ```

- Setup [*meepctl*](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/meepctl/meepctl.md) tool
  - Copy to an executable path
    ```
    sudo cp ~/AdvantEDGE/bin/meepctl/meepctl /usr/local/bin/
    ```
  - Configure
    ```
    meepctl config ip <your-node-ip>
    meepctl config gitdir /home/<user>/AdvantEDGE
    ```

- [Deploy AdvantEDGE](https://github.com/InterDigitalInc/AdvantEDGE/wiki/deploy-advantedge)

- Use AdvantEDGE
  - Configure, deploy & monitor scenarios as defined in wiki **USE** section
  - Start with [basic operations](https://github.com/InterDigitalInc/AdvantEDGE/wiki/basic-operation)

## Building

- [Setup development environment (Ubuntu/Go/Node.js/NPM/Linters)](https://github.com/InterDigitalInc/AdvantEDGE/wiki/development-environment)

- Clone the AdvantEDGE repo<br>
  `git clone https://github.com/<your-fork>/AdvantEDGE.git`<br>
  (*assuming local gitdir =* `~/AdvantEDGE`)

- [Build AdvantEDGE](https://github.com/InterDigitalInc/AdvantEDGE/wiki/build-advantedge)

## Testing

The AdvantEDGE platform test procedures are described [here](https://github.com/InterDigitalInc/AdvantEDGE/wiki/test-advantedge)

## How to Contribute
As of June 2020, we can accept contributions to the project.

If you like this project and would like to participate in its evolution, you can find information on contributing [here](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/CONTRIBUTING.md)

We welcome questions, feedback and improvement suggestions via [Git Discussions](https://github.com/InterDigitalInc/AdvantEDGE/discussions) and bugs reporting via [Git Issues](https://github.com/InterDigitalInc/AdvantEDGE/issues)

Hope to hear from you...

## Licensing

AdvantEDGE is licensed under under the [Apache License, Version 2.0](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/LICENSE)
