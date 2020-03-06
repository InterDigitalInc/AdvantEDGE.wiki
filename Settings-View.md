The Settings view provides an interface for the AdvantEDGE platform user to configure frontend settings and view platform information.

The Settings view is divided into the following sections:
- [Headline Bar](#headline-bar)
- [Execution Settings](#execution-settings)
- [Development Settings](#development-settings)
- [Local Storage Settings](#local-storage-settings)
- [About Information](#about-information)

## Headline Bar
This bar is always visible within the Settings view. It provides a single button to reach this wiki page.

## Execution Settings
This section provides the following scenario execution options:

### Automatic Refresh
Checkbox & Number field to enable automatic polling of the deployed scenario in the backend. If checked, when you are in the Execute View the frontend will poll the backend for the deployed scenario at the interval specified in the settings. This will trigger a periodic refresh of the Execute View visualization to match the latest backend state.

## Development Settings
This section provides the following developer options:

### VIS Configuration Mode
Checkbox to enable development settings for the Configuration & Execution View visualizations. If checked, you will have access to visualization configuration options to edit the [vis.js](https://visjs.org/) graph look & feel.

## Local Storage Settings
This section provides the following browser options:

### Clear UI Cache
Button to trigger deletion of the web application local storage. Certain frontend settings are persisted in the browser local storage to recover from a browser refresh. This button clears the local storage and resets the frontend state to its default values.

> **NOTE:** Clearing the UI cache should only be necessary in certain version upgrade cases where state values may have changed. This should not happen often.

## About Information
This section provides details about the running frontend version.

