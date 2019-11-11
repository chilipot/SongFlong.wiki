# Introduction
SongFlong exposes a super simple REST API for submitting requests and receiving videos.

# API Endpoints

## Basic Endpoints
These are endpoints that are not associated with the application's functionality.

***

**Endpoint**
```
GET /
```
**Return**
```
Hello, World!
```
An request to the base URL will return a nice `Hello, World!` message.

***

**Endpoint**
```
GET /ping
```
**Return**
```
pong
```
Returns a nice `pong` message. Mostly to test that the URL routing is functional.

## Submission

**Endpoint**
```
GET /submit/<song title>
```
**Return**
```
{
    "job_ids": ["<RQ Job ID>"]
}
```
**Error**
```
{"status": Unable to find video stream!}, 424
```
A song submission will start a long-running call that downloads the song's video stream, collects the shared BPM songs and queues their download in the Redis Queue. It then returns a list of the Job IDs associated with the songs. If the application is unable to download the video stream of the inputted song, a `424 status code` is returned.

## Video Output

**Endpoint**
```
GET /results/<RQ Job ID>
```
**Return**
```
{
    "filepath": "<Video File Name>",
    "title": "<Shared BPM Song Title>"
}
```
```
{"status": 'Job has not finished!'}, 202
```
**Error**
```
{"status": 'Job has failed!'}, 400
```
This endpoint is meant for long-polling the status of the RQ Job with it's ID. When the task is completed, the output name of the transcribed video and the song title of the overlaid audio is returned. The Redis Task Queue will return a `202 status code` to signify that the task is still processing. If the task fails to complete, a `400 status code` is returned instead. 

***

**Endpoint**
```
GET /video/<Video File Name>
```
**Return**
```
<Static Video File>
```
**Error**
```
lmao we have no error message
```
This returns the video file of the transcribed shared BPM music video. It is meant to go directly into the video player's source.