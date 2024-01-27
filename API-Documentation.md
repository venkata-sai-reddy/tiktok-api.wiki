# API Documentation

## Overview

Provide a brief overview of API's.

## Application Base URL

URL: https://mindful-tiktok.vercel.app/tiktok/

## Session Start

To start the session user need to provide the access code that he received

## Endpoint

### `POST /session/start/`

## Request Form Data

| Parameter           | Type    | Description                           | Requirement |
|---------------------|---------|---------------------------------------|-------------|
| access_key          | integer | Access code that user received for participating research experiment     | Required    |
| experiment_condition| integer | Which Experiment screen user is doing | Optional    |

## Example Request

```json
{
    "access_key": 000000,
    "experiment_code": 1
}
```
## Example Response Data
The API response returns the following JSON structure:

| Parameter              | Type   | Description                                  |
|------------------------|--------|----------------------------------------------|
| session_id             | string | Unique identifier for the session.            |
| experiment_condition   | integer| Experiment condition identifier.              |
| start_time             | string | Start time of the session.                    |
| end_time               | string | End time of the session.                      |
| auth_id                | string | Authentication identifier.                    |

```json
{
    "session_id": "117964ca-4793-4db3-b1cf-c18fdca1cd8f",
    "experiment_condition": 1,
    "start_time": "2024-01-27T20:20:35.170732-05:00",
    "end_time": "2024-01-27T20:51:16.982048-05:00",
    "auth_id": "19d8cb41-1e96-4d14-b4a4-5692a347a900"
}