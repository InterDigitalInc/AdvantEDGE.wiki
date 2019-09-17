![AdvantEDGE-logo](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/images/AdvantEDGE-logo_Blue-01.png)

AdvantEDGE is a Mobile Edge Emulation Platform (MEEP) that runs on Docker & Kubernetes.

> AdvantEDGE provides an emulation environment, enabling experimentation with Edge Computing Technologies, Applications, and Services.  The platform facilitates users to explore edge / fog deployment models and their impact to applications and services in short and agile iterations.

## Motivation

- [x] **Accelerate Mobile Edge Computing adoption**
- [x] **Discover new edge application use cases & services**
- [x] **Help to answer questions such as:**
  - Where should my application components be located in the edge network?
  - How do network characteristics (such as latency, jitter, and packet loss) impact my application or service?
  - How will my application behave when the user moves within and across access networks?

## Intended Users

- [x] **Edge Application Developers**
- [x] **Edge Network and Service Designers**
- [x] **Edge Researchers**
- [x] **Technologists that are simply interestied learning how the Edge works**

## Concepts

An understanding of some AdvantEDGE concepts is helpful towards effectively using the platform and understanding how it works.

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

## Upstream communication

We use GitHub issues.

So just open an issue in the repo to provide user feedback, report software bugs or request enhancements.

## Licensing

Currently licensed under the [Apache 2.0 License](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/LICENSE.md)

## How to Contribute

We welcome feedback and improvement suggestions. Please open a Git issue in the repo to report bugs or request enhancements.

At this time, we are not ready to accept pull requests. However, we plan to do so in the future.

In the meantime, if you have interest in becoming an AdvantEDGE contributor, we would like to hear from you.

We can be reached at <AdvantEDGE@InterDigital.com>