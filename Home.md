# HomeDashboard Project Documentation

## General Architecture
This picture shows all componenty of the HomeDashboard project.
![General Architecture](img/GeneralArchitecture_v1.png)

## Datasources
Datsources collect data or process events to generate new data. Each datasource will publish it's data to a separate queue in AWS SQS.

### Core 
The [Core](https://github.com/tommzn/hdb-datasource-core) contains interfaces and generic components which will be used by datasources.

### Weather
Weather data sources fetches current weather data and a 7-days forecast from OpenWeatherMap.

Repository: https://github.com/tommzn/hdb-datasource-weather

### Exchange Rates
Exchange rates are requested from [...].

Repository: https://github.com/tommzn/hdb-datasource-exchangerate

## Events
Each datasoure publishes it's data as an event to AWS SQS. Events structures are maintained in a central event schema repo.

[Event Schema](https://github.com/tommzn/hdb-events)

Based on central events schema programming language specific data structures are generated at each change.

| Language | Generated Event Structures |
|----------|----------------------------|
| Golang | (https://github.com/tommzn/hdb-events-go) |
