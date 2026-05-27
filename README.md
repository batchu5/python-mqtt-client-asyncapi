# Python MQTT Client Template

A template repository for generating a Python MQTT client from an AsyncAPI document.

This repository implements an AsyncAPI Generator template that produces a Python client using the MQTT protocol.

> Implementation in this repository follows this tutorial from AsyncAPI:
> https://www.asyncapi.com/docs/tools/generator/generator-template

## Repository Overview

- `package.json` - defines the template package, generator metadata, and test scripts.
- `template/index.js` - the AsyncAPI Generator template entry point that renders `client.py`.
- `components/TopicFunction.js` - helper component that generates MQTT publish methods for received operations.
- `test/fixtures/asyncapi.yml` - sample AsyncAPI document used for template generation.
- `test/project/` - generated Python client output from the sample fixture.

## How It Works

The template reads an AsyncAPI document and generates a Python client file (`client.py`).

`template/index.js` does the following:
- imports MQTT client support from `paho.mqtt.client`.
- extracts the MQTT broker host from the selected server.
- creates a Python client class named after the AsyncAPI `info.title`.
- generates `send<OperationName>` methods for every operation marked with `action: receive`.

`components/TopicFunction.js` builds function definitions for each topic by reading the operation ID and channel address.

## Requirements

- Node.js and npm
- AsyncAPI Generator CLI available as `asyncapi`
- Python 3
- `paho-mqtt` Python package for generated clients

## Installation

```bash
npm install
```

If you do not already have the AsyncAPI CLI installed, install it globally:

```bash
npm install -g @asyncapi/cli
```

For the generated Python client, install Paho MQTT:

```bash
pip install paho-mqtt
```

## Generating the Client

The repository includes scripts to generate the Python client from `test/fixtures/asyncapi.yml`.

```bash
npm run test:generate
```

This runs:

```bash
asyncapi generate fromTemplate test/fixtures/asyncapi.yml ./ --output test/project --force-write --param server=dev
```

## Running the Example

The generated example client is available in `test/project/client.py` and the runtime example is `test/project/test.py`.

```bash
npm run test:start
```

That script runs:

```bash
python test/project/test.py
```

## Notes

- The sample AsyncAPI document uses a `dev` MQTT server at `test.mosquitto.org`.
- Generated methods are named based on operation IDs and publish messages to the channel address.
- The repository is designed as a generator template, not as a standalone MQTT client library.

## Example Generated Client

The generated client example includes methods like:

- `sendTemperatureDrop`
- `sendTemperatureRise`

These methods publish to topics:

- `temperature/dropped`
- `temperature/risen`
