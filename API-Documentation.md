## Overview

Provide a brief overview of API's.

## Application Base URL

URL: https://mindful-tiktok.vercel.app/tiktok/

http://ec2-18-118-105-19.us-east-2.compute.amazonaws.com:8000/tiktok/

## Session Start

To start the session user need to provide the access code that he received

### **Endpoint:** 
`POST /session/start/`

### Request Form Data

| Parameter           | Type    | Description                           | Requirement |
|---------------------|---------|---------------------------------------|-------------|
| access_key          | integer | Access code that user received for participating research experiment     | Required    |
| experiment_condition| integer | Which Experiment screen user is doing | Optional    |

### _Example Request_

```json
{
    "access_key": 123456,
    "experiment_code": 1
}
```
### _Example Response Data_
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
```
***

## Session Save

After finishing the experiment, use session save end point to save the experiment session.

### **Endpoint:** 
`PUT /session/save/`

### _Request Form Data_

| Parameter           | Type    | Description                           | Requirement |
|---------------------|---------|---------------------------------------|-------------|
| session_id          | string  | Session Unique Id generated when experiment is started     | Required    |
| experiment_condition| integer | Which Experiment screen user is finished | Required    |

### _Example Request_

```json
{
    "session_id":"117964ca-4793-4db3-b1cf-c18fdca1cd8f",
    "experiment_condition":1
}
```
### _Example Response Data_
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
    "end_time": "2024-01-27T20:31:33-05:00",
    "auth_id": "19d8cb41-1e96-4d14-b4a4-5692a347a900"
}
```

***

## Session Create

After finishing saving the experiment, use create end point to start the next experiment screen.

### **Endpoint:** 
`POST /session/create/`

### _Request Form Data_

| Parameter           | Type    | Description                           | Requirement |
|---------------------|---------|---------------------------------------|-------------|
| session_id          | string  | Session Unique Id generated when experiment is started     | Required    |
| experiment_condition| integer | Next Experiment screen user is Starting | Required    |

### _Example Request_

```json
{
    "session_id":"117964ca-4793-4db3-b1cf-c18fdca1cd8f",
    "experiment_condition":2
}
```
### _Example Response Data_
The API response returns the following JSON structure:

| Parameter              | Type   | Description                                  |
|------------------------|--------|----------------------------------------------|
| session_id             | string | New Unique identifier for the session.       |
| experiment_condition   | integer| Experiment condition identifier.             |
| start_time             | string | Start time of the session.                   |
| end_time               | string | End time of the session.                     |
| auth_id                | string | Authentication identifier.                   |

```json
{
    "session_id": "6b03ee78-3625-4b99-926f-539c9616af94",
    "experiment_condition": 2,
    "start_time": "2024-01-27T20:31:29.883450-05:00",
    "end_time": "2024-01-27T21:06:10.142601-05:00",
    "auth_id": "19d8cb41-1e96-4d14-b4a4-5692a347a900"
}
```
***

## Get Videos

Fetches List of Video Data based on the hashtags provided

### **Endpoint:** 
`POST /videos/hashtag/`

### _Request Form Data_

| Parameter     | Type         | Description                           | Requirement |
|---------------|--------------|---------------------------------------|-------------|
| hashtags      | List[string] | List of Hashtags User choose          | Required    |

### _Example Request_

```json
{
    "hashtags": ["mining", "nfl"]
}
```
### _Example Response Data_
The API response returns the following JSON structure:

| Field           | Type   | Description                                                                                                            |
|-----------------|--------|------------------------------------------------------------------------------------------------------------------------|
| video_id        | string | Unique identifier for the video.                                                                                        |
| description     | string | Description of the video.                                                                                              |
| user_name       | string | User name associated with the video.                                                                                    |
| create_time     | string | Time when the video was created .                                                                     |
| music_id        | string | Unique identifier for the associated music.                                                                            |
| duration        | integer| Duration of the video in seconds.                                                                                      |
| region_code     | string | Region code indicating the location (e.g., "US" for the United States).                                                |
| video_url       | string | mp4 video url fetched from the rapid API                                                                               |

```json
[
    {
        "video_id": "'7318911919102922026'",
        "description": "RUSSELL WILSON MAY NOT BE A BRONCO MUCH LONGER BUT HE IS A CLASS ACT #nba #basketball #k #nfl #sports #lebronjames #lakers #ballislife #mlb #nbabasketball #nike #lebron #nbaplayoffs #jordan #football #kobe #kobebryant #nbafinals #bball #explorepage #dunk #basket #nhl #michaeljordan #espn #explore #hoops #sport #nbanews #nbamemes #tiktok #seattleseahawks #Denver #Broncos #viral #viralvideo ",
        "user_name": "misterfouroneone",
        "create_time": "2024-01-01T04:56:34-05:00",
        "music_id": "'7318912010770860846'",
        "duration": 60,
        "region_code": "US",
        "video_url": "https://example.com/video1.mp4"
    },
    {
        "video_id": "'7318911886475545899'",
        "description": "Cris carter!!! #criscarter #justinjefferson #jerryrice #nfl #nflfootball #vikings #49ers ",
        "user_name": "keileeboi",
        "create_time": "2024-01-01T04:56:32-05:00",
        "music_id": "'7275512686313884422'",
        "duration": 60,
        "region_code": "US",
        "video_url": "https://example.com/video2.mp4"
    },
]
```
***

## Get Video by video id

Fetches Video Data based on the video id provided
video URL will be fetched on request

### **Endpoint:** 
`POST /videos/id/`

### _Request Form Data_

| Parameter     | Type      | Description                                     | Requirement |
|---------------|-----------|-------------------------------------------------|-------------|
| video_id      | string    | Video unique Id specific to each video          | Required    |
| session_id    | string    | New Unique identifier for the session.          | Required    |

### _Example Request_

```json
{
    "session_id": "6b03ee78-3625-4b99-926f-539c9616af94",
    "video_id": "7318911919102922026"
}
```
### _Example Response Data_
The API response returns the following JSON structure:

| Field           | Type   | Description                                                                                                            |
|-----------------|--------|------------------------------------------------------------------------------------------------------------------------|
| video_id        | string | Unique identifier for the video.                                                                                       |
| description     | string | Description of the video.                                                                                              |
| user_name       | string | User name associated with the video.                                                                                   |
| create_time     | string | Time when the video was created .                                                                                      |
| music_id        | string | Unique identifier for the associated music.                                                                            |
| duration        | integer| Duration of the video in seconds.                                                                                      |
| region_code     | string | Region code indicating the location (e.g., "US" for the United States).                                                |
| video_url       | string | mp4 video url fetched from the rapid API                                                                               |
| is_liked        | bool   | Is video liked by the user                                                                                             |

```json
{
    "video_id": "7318911919102922026",
    "description": "RUSSELL WILSON MAY NOT BE A BRONCO MUCH LONGER BUT HE IS A CLASS ACT #nba #basketball #k #nfl #sports #lebronjames #lakers #ballislife #mlb #nbabasketball #nike #lebron #nbaplayoffs #jordan #football #kobe #kobebryant #nbafinals #bball #explorepage #dunk #basket #nhl #michaeljordan #espn #explore #hoops #sport #nbanews #nbamemes #tiktok #seattleseahawks #Denver #Broncos #viral #viralvideo ",
    "user_name": "misterfouroneone",
    "create_time": "2024-01-01T04:56:34-05:00",
    "music_id": "'7318912010770860846'",
    "duration": 60,
    "region_code": "US",
    "video_url": "https://example.com/video.mp4",
    "is_liked" : false
}
```
***

## Get Videos in Pagination

Fetches List of Video Data based on the hashtags provided in chunk
video url will be fetched on request

### **Endpoint:** 
`POST /hashtag/videos/`

### _Request Form Data_

| Parameter     | Type         | Description                                          | Requirement |
|---------------|--------------|------------------------------------------------------|-------------|
| hashtags      | List[string] | List of Hashtags User choose                         | Required    |
| page_size     | Integer      | Number of records to be in the Page (Default is 1)   | Optional    |
| page          | Integer      | Page number (Default is 1)                           | Optional    |

### _Example Request_

```json
{
    "hashtags": ["mining", "nfl"]
}
```
### _Example Response Data_
The API response returns the following JSON structure:

| Field           | Type   | Description                                                                                                            |
|-----------------|--------|------------------------------------------------------------------------------------------------------------------------|
| video_id        | string | Unique identifier for the video.                                                                                        |
| description     | string | Description of the video.                                                                                              |
| user_name       | string | User name associated with the video.                                                                                    |
| create_time     | string | Time when the video was created .                                                                     |
| music_id        | string | Unique identifier for the associated music.                                                                            |
| duration        | integer| Duration of the video in seconds.                                                                                      |
| region_code     | string | Region code indicating the location (e.g., "US" for the United States).                                                |
| video_url       | string | mp4 video url fetched from the rapid API                                                                               |

```json
{
    "total_pages": 13,
    "current_page": 1,
    "result": [
        {
            "video_id": "7317442933047807275",
            "description": "Wifey shxt ðŸ˜®â€ðŸ’¨ðŸ’ðŸ»â€â™€ï¸ #makedinnerwithme #dinner #dinnerideas #dinnerwithme #cooking #cookwithme #bonappetit #fyp #fypage #fypã‚· #fypã‚·ã‚šviral #foryourpage #girlswithtattoos #altgirl #alttiktok #dadrock #dreads #locs #goddessbraids #siestakey #florida #4u #mondaymood #wifey #letseat ",
            "user_name": "that_gh0ulmama",
            "create_time": "2023-12-28T05:56:00-05:00",
            "music_id": "7121130781983934466",
            "duration": 60,
            "region_code": "US",
            "video_url": "https://example.com/video-mp4"
        }
    ]
}
```

***

## Save Participant Interaction

Saves the User Interaction to the individual video

### **Endpoint:** 
`POST /participant/save/`

### _Request Form Data_

| Parameter       | Type     | Description                               | Requirement |
|-----------------|----------|-------------------------------------------|-------------|
| video_id        | string   | Unique identifier for the video.          | Required    |
| session_id      | string  | Unique identifier for the session.         | Required    |
| start_time      | string  | Start time of the video watching (Format: "YYYY-MM-DD HH:mm:ss").  | Required    |
| end_time        | string  | End time of the video watching (Format: "YYYY-MM-DD HH:mm:ss").    | Required    |
| is_liked        | boolean | Indicates whether the video is liked (true/false).    | Required    |

### _Example Request_

```json
{
    "video_id": "7318911886475545899",
    "session_id":"6b03ee78-3625-4b99-926f-539c9616af94",
    "start_time": "2024-01-27 20:40:00",
    "end_time": "2024-01-27 20:42:12",
    "is_liked": true
}
```
### _Example Response Data_
The API response returns the following JSON structure:

| Field         | Type    | Description                                           |
|---------------|---------|-------------------------------------------------------|
| watch_id      | integer | Unique identifier for the watch event.                |
| start_time    | string  | Start time of the watch event.      |
| end_time      | string  | End time of the watch event.        |
| is_liked      | boolean | Indicates whether the video is liked (true/false).    |
| session_id    | string  | Unique identifier for the session associated with the watch event. |
| video_id      | string  | Unique identifier for the video.                      |

```json
{
    "watch_id": 5,
    "start_time": "2024-01-28T01:40:00-05:00",
    "end_time": "2024-01-28T01:42:12-05:00",
    "is_liked": true,
    "session_id": "6b03ee78-3625-4b99-926f-539c9616af94",
    "video_id": "'7318911886475545899'"
}
```
