The AdvantEDGE platform currently supports end-to-end testing using [Cypress](https://www.cypress.io/). This Node-based JavaScript testing tool simulates user interactions with the frontend and validates expected UI updates. It captures DOM snapshots for each event and allows for quick debugging of issues within the browser.

## Prerequisites
- Set up [Run-time Environment](https://github.com/InterDigitalInc/AdvantEDGE/wiki/runtime-environment)
- Set up [Development Environment](https://github.com/InterDigitalInc/AdvantEDGE/wiki/development-environment)

## Setup Cypress testing environment
Before running the tests, do the following:

- [Build AdvantEDGE](https://github.com/InterDigitalInc/AdvantEDGE/wiki/build-advantedge)
- [Deploy AdvantEDGE](https://github.com/InterDigitalInc/AdvantEDGE/wiki/deploy-advantedge)
- Install the [demo1](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/examples/demo1/README.md) & [demo2](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/examples/demo2/README.md) scenarios:
  - [Import demo1 scenario](https://github.com/InterDigitalInc/AdvantEDGE/wiki/basic-operation#import-demo1-scenario-in-advantedge)
  - Use the same import procedure for demo2 scenario
- Make sure there is no deployed scenario
- [Install Cypress](#install-cypress)

## Install Cypress

To install Cypress run the following commands:

```
cd ~/AdvantEDGE/test
npm ci
```

## Run Unit Tests
```
cd AdvantEDGE/tests
./start-ut-env.sh
./run-ut.sh
./stop-ut-env.sh
```

## Run Cypress Tests

Test specification files are located [here](https://github.com/InterDigitalInc/AdvantEDGE/tree/master/test/cypress/integration/tests)

### Cypress CLI

```
# Run Cypress tests using CLI
cd ~/AdvantEDGE/test
./run-cypress.sh
```

>**NOTE**<br>
>Default AdvantEDGE URL used by cypress is http://127.0.0.1<br>
>To run tests using another deployment:<br>
>`npm run cy:run -- --env meep_url="http://<Node IP>"`


## Cypress GUI

```
# Run/Debug Cypress tests using GUI
cd ~/AdvantEDGE/test
npm run cy:open
```

>**NOTE**<br>
>Default AdvantEDGE URL used by cypress is http://127.0.0.1<br>
>To run tests using another deployment:<br>
>`npm run cy:open -- --env meep_url="http://<Node IP>"`

>**NOTE**<br>
>Cypress may crash if max inotify watchers is too low. To fix this run the command:<br>
>`echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p`<br>
>See details [here](https://github.com/guard/listen/wiki/Increasing-the-amount-of-inotify-watchers)


## Code Coverage
(THIS SECTION IS OUTDATED - CODE COVERAGE NEEDS TO BE REWORKED)
AdvantEDGE core micro-services can be instrumented with code coverage instrumentation; when used in conjunction with Cypress or other system tests (manual or proprietary), it will provide an overview of the code coverage.

The following is a summary of the steps to enable code coverage measurement in AdvantEDGE:
- Build for code coverage: `meepctl build core --codecov`
- Dockerize: `meepctl dockerize all`
- Deploy for code coverage: `meepctl deploy core --codecov`
- Execute testing - use Cypress, manual or any desired system test

Once testing is completed
- **Stop the micro-services gracefully**: `meepctl delete core`
> Build, dockerize  & deploy will instrument and execute core micro-services so they measure code coverage.
> When terminated gracefully, the core micro-services will store the code coverage result in the following location: `~/.meep/codecov/<micro-service-name>/codecov-<micro-service-name>.out`
- For convenience, code coverage reports can be generated using `meepctl test`
