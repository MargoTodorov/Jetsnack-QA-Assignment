# Jetsnack – Mobile QA Automation

## Overview

This repository contains a UI automation test for the Jetsnack Android application, created as part of the Access Finance Mobile QA take-home assignment.

The automation was implemented using **Maestro Studio** and is written in YAML.

## Automated Scenario

**Scenario:** Select multiple filter options and close the Filters screen by tapping outside the panel.

The test performs the following actions:

1. Launches the Jetsnack application.
2. Waits for the Filters entry point to become visible.
3. Opens the Filters screen.
4. Selects the `Alphabetical` sorting option.
5. Selects the `$$$$` and `$$$` price categories.
6. Selects the `Chips & crackers` category.
7. Taps outside the Filters panel to close it.
8. Verifies that the Filters screen is no longer visible.

**Note:** The simultaneous selection of the three filter options was also confirmed through visual observation. An automated assertion of the selected state was not possible because Maestro did not expose a detectable selected-state property for these UI elements.

The test focuses on selecting multiple options and dismissing the Filters screen. It does not verify whether the selected filters change the displayed product feed.

## Project Structure

```text
Jetsnack-QA-Assignment/
│
├── Automation/
│   └── selecting_multiple_filters.yaml
│
├── Evidence/
│   ├── BUG-01/
│   ├── BUG-02/
│   ├── ...
│   └── BUG-16/
│
└── README.md
```

## Prerequisites

- Windows, macOS or Linux.
- Android Studio.
- A running Android emulator or connected Android device.
- The Jetsnack application installed on the target device.
- Maestro Studio or Maestro CLI.

## Application Setup

1. Clone the official Android Compose Samples repository:

   `https://github.com/android/compose-samples`

2. Open the `Jetsnack` project in Android Studio.
3. Start an Android emulator.
4. Build and run the application on the emulator.
5. Verify that the Jetsnack application launches successfully.

The application package ID is:

`com.example.jetsnack`

## How to Run the Test

### Option 1 – Using Maestro Studio

1. Install and open Maestro Studio.
2. Open the project workspace containing the automation YAML file.
3. Start an Android emulator and connect it to Maestro Studio.
4. Open `Automation/selecting_multiple_filters.yaml`.
5. Click **Run Test**.
6. Observe the execution on the emulator and check the test result.

### Option 2 – Using Maestro CLI

1. Install Maestro CLI following the official installation guide:
   https://docs.maestro.dev/maestro-cli/how-to-install-maestro-cli

2. Make sure Java 17 or higher is installed and configured.
3. Start the Android emulator.
4. Open a terminal in the root directory of this repository.
5. Execute:

   `maestro test Automation/selecting_multiple_filters.yaml`

6. Maestro will execute the Flow against the connected Android device or emulator and display the execution result in the terminal.

## Why I Chose This Scenario

I chose this scenario because it covers an important part of the Filters user story: selecting multiple options across different filter groups.

It also verifies that the user can dismiss the Filters screen by tapping outside the panel, without relying on an Apply button.

## What I Learned

- How to create and execute UI automation flows using Maestro Studio.
- How to identify UI elements and interact with them using YAML commands.
- How to handle application loading delays using `extendedWaitUntil`.
- I learned how to handle slow application startup by increasing the wait timeout to 45 seconds, 
ensuring that the Filters entry point was available before interacting with it.
- Why synchronization and reliable element identification are important in UI automation.
- How to investigate failed assertions and adjust the automation approach based on the actual application behavior.

## What I Would Automate Next

If more time were available, I would automate:

- Selecting and deselecting individual filter options.
- Verifying the selected state of filter options through accessibility properties, if exposed by the application.
- Testing the Android Back button and other ways of dismissing the Filters screen.
- Verifying filter behavior after the product requirements and expected filtering logic are clarified.
- Testing filter state persistence when navigating between screens.

## Tools Used

- Android Studio
- Android Emulator
- Maestro Studio
- Maestro YAML
- ChatGPT (AI assistance during test design and automation implementation)
