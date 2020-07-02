## Feature Overview

Starting with version 1.5, AdvantEDGE provides the possibility to share the platform between multiple friendly users via sandboxes.<br>

This new feature provides the following capabilities:
- creation/deletion of independent sandboxes
- independent execution/monitoring/termination of scenarios
- collaboration by viewing other users scenarios

> It is important to note that AdvantEDGE default deployment configuration provided in the repository assumes a **friendly & secure environment** where co-workers/collaborators can share a single platform (e.g. lab, home, etc.).

In order to manage expectations, the following is to be expected when using AdvantEDGE in a multi-users environment.
- platform does not provide user authentication by default
- platform does not require REST API keys - hence all endpoints are exposed by default

Because of the above, default configuration is not meant to be deployed in a public manner or an insecure environment.
The following should therefore be expected:
- using the AdvantEDGE frontend - users can impact other users
- they can see/modify/delete all scenarios in the scenario store
- they can see/deploy/terminate execution of scenario in other sandboxes
- they can see/add/modify/delete dashboards present in Grafana
- sandbox lifecycle monitoring & management is not implemented in version 1.5 and has to be manually performed using the frontend

## How to use Sandboxes

Using the platform frontend, in the execution tab, a user can create a sandbox by using the `NEW` sandbox button in the upper left corner.

![sandbox-create.md](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/sandbox-create.png)

Once the sandbox is created, the scenario buttons are enabled and a scenario can be deployed as per the usual procedure.<br> Once a scenario is deployed, everything that is shown in the dashboards is related to the scenario running in the sandbox.

Selecting another sandbox using the drop-down menu switches the dashboards and displayed information to the new sandbox.

A single user or many users can create multiple sandboxes until they exhaust the system resources.

![sandbox-create2.md](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/sandbox-create2.png)
