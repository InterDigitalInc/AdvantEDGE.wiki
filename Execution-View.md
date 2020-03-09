The Execution view provides a graphical interface to perform scenario run-time operations. You can use this view to deploy and terminate scenarios in the backend. You can also inject events to change the network topology or link characteristics.

The Execution view is divided into the following sections:
- [Headline bar](#headline-bar)
- [Event configuration bar](#event-configuration-bar)
- [Dashboard configuration bar](#dashboard-configuration-bar)
- [Visualization dashboard](#visualization-dashboard)
- [Manual event pane](#manual-event-pane)
- [Replay event pane](#replay-event-pane)
- [Process status table](#process-status-table)

## Headline Bar
This bar is always visible within the Execution view. It provides the following buttons:

### DEPLOY
Activate a scenario:
- Opens a dialog prompt to select a scenario to deploy
  - Scenario list is retrieve from the backend persistent store
- Sends the chosen scenario name to the backend for deployment
  - Opens the Visualization dashboard with the selected views
  - Shows the Process status table with the scenario pod status

### SAVE
Save deployed scenario:
- Opens a dialog prompt for the scenario name to be saved
  - Validates the scenario name format & length
- Sends the current state of the deployed scenario to the backend where it is added to the persistent store

> **NOTE:** This operation overwrites any existing scenario with the same name. Be careful to use a unique name when saving the deployed scenario.

### TERMINATE
Deactivate a deployed scenario:
- Opens a dialog prompt to confirm deployed scenario termination
- Sends the termination request to the backend
  - Closes the Visualization dashboard
  - Closes the Process status table only after all scenario pods have terminated

### REFRESH
Refresh the frontend state of the deployed scenario:
- Retrieves the deployed scenario state from the backend
  - Updates the Visualization dashboard views

> **NOTE:** The Automatic Refresh setting in the [Settings View](https://github.com/InterDigitalInc/AdvantEDGE/wiki/settings-view) can be used to trigger a periodic refresh.

### EVENT
Opens the event configuration bar.

### DASHBOARD
Opens the dashboard configuration bar.

## Event Configuration Bar

## Dashboard Configuration Bar

## Visualization Dashboard

## Manual Event Pane

## Replay Event Pane

## Process Status Table

