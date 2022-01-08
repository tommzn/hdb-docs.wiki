# HomeDashboard Project Documentation

## General Architecture
This picture shows all componenty of the HomeDashboard project.
![General Architecture](img/GeneralArchitecture_v3.png)

## Datasources
Datsources collect data or process events to generate new data. Each datasource will publish it's data to a separate queue in AWS SQS. 

### Core 
The [Core](https://github.com/tommzn/hdb-datasource-core) contains interfaces and generic components which will be used by datasources.

### Weather
Weather data sources fetches current weather data and a 7-days forecast from OpenWeatherMap.

Repository: https://github.com/tommzn/hdb-datasource-weather

### Exchange Rates
Exchange rates are requested from a publisc API for defined currencie combinations.

Repository: https://github.com/tommzn/hdb-datasource-exchangerate

### AWS Billing
AWS uploads a billing report several times a day to a defined S3 bucket. A billing calculator picks this report up, calculates total cost of current AWS usage and publish this costs as a message.

Repository: https://github.com/tommzn/hdb-datasource-awsbilling

### Indoor Climate
Indoor climate date, temperature, humidity and sensor battery status, is collected by ioBroker from several sensors and published to a MQTT topic running on a Raspberry PI 3B+. 
A consumer, running on Kubernetes will listen to this indoor climate topics and publish all received messages to an AWS SQS queue.

Repository: https://github.com/tommzn/hdb-datasource-indoorclimate

## Message Forwarding 
Kafka is uses as source for all renderers. Default retention time for all topics is 1 day, which means renderer can read entire topic content on startup. 
With this approach a separate persistence layer, like a database, is not necessary.

### Message Agent
Message reads messages from SQS queues and forward all of them to Kafka topics. 

Repository: https://github.com/tommzn/hdb-message-agent

## Events
Each datasoure publishes it's data as an event to AWS SQS. Events structures are maintained in a central event schema repo.

[Event Schema](https://github.com/tommzn/hdb-events)

Based on central events schema programming language specific data structures are generated at each change.

| Language | Generated Event Structures |
|----------|----------------------------|
| Golang   | https://github.com/tommzn/hdb-events-go |


## Event Archiver
For archiving each message will be published to a separate archive queue as well. An archiver will pick up all messages and persist them to a S3 bucket.

## Indoor Climate Sensors
To collect indoor climate we use Xiaomi Mi Temperature and humidity monitor 2. Sensors will send their data to ioBroker running on a RaspberryPi.
### Customer Firmware
By default this Xiaomi doesn't broadcast their data. To enable sending climate data on a defined schedule, e.g. each 10 minutes, you've to flash it with a custom firmare.
Use [Telink Flasher for Mi Thermostat](https://atc1441.github.io/TelinkFlasher.html). This page provides a possibility to change some device settings, temperature unit or advertising internal, as well.
Here some useful notes https://github.com/AlCalzone/ioBroker.ble/issues/352