# SmartEx — Explainable Engine Application

## Overview

SmartEx is a prototype implementation of a reference architecture for generating user-centric explanations in smart environments. It is designed to integrate with Home Assistant and uses MongoDB for data storage.

The `counterfactual` branch extends SmartEx with functionality for generating counterfactual explanations. These explanations describe the changes that would have been necessary to achieve a user's expected outcome instead of the observed outcome.

The extension identifies relevant automation rules, generates candidate changes, filters them according to controllability, and ranks the remaining candidates using minimal-change criteria. The implementation is in `src/main/java/exengine/engineservice/CounterfactualExplanationService.java`.

## Prerequisites

- Java 17
- Maven (a wrapper is included: `./mvnw`)
- MongoDB, running locally on the default port before startup and for the integration tests
- Home Assistant, only for explanations of a live environment; not needed in demo mode

## Installation and Startup

```bash
./mvnw clean install      # build and run the tests
./mvnw spring-boot:run    # start the service on http://localhost:8080
```

On startup, the database is filled with the users, devices, and rules defined in `src/main/resources/seeds/`.

## Configuration

- Port and database name (`exengine_repo`) are set in `src/main/resources/application.properties`.
- The service starts in demo mode and generates explanations from recorded log entries (`src/main/resources/demoLogs.json`). Switch with `POST /demo/off` and `POST /demo/on`.
- For live use, set the address and access token of your Home Assistant instance in `HomeAssistantConnectionService.java`.

## Generating Counterfactual Explanations

```
GET /explain?userid=<id>&device=<device>&min=<minutes>&expgentype=counterfactual
```

`userid` is the user asking for the explanation, `device` the device whose last action should be explained, and `min` the minutes of history to consider (default 30).

```bash
curl "http://localhost:8080/explain?userid=2&device=fan&expgentype=counterfactual"
```

The response is the explanation as plain text.

## Reproducing the Examples

The repository includes test scenarios with their expected explanations (`src/test/resources/counterfactual_explanation_test_cases.csv`; rules, devices, and logs in `src/main/resources/testingData/`), for example:

> "The fan would be on instead of off if in the past the window was not open."

```bash
./mvnw test -Dtest=CounterfactualExplanationTest       # request -> explanation for each scenario (needs MongoDB)
./mvnw test -Dtest=CounterfactualExplanationUnitTest   # individual computation steps
```

To try your own scenario, such as the lamp example from the paper, add the devices to `seeds/entities.yaml` and the rules to `seeds/rules.yaml`, restart the service, and request an explanation for the device.

## User Study

The materials and aggregated results of the user study evaluating the counterfactual explanations, together with scripts that reproduce the reported statistics and figures, are available at https://doi.org/10.5281/zenodo.25137078.
