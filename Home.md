
## Why Build This?

TiVo for HLS Live Streaming

The dog daycare I am using provides a live webcam HLS streaming link that goes live every day at 7 am and ends at around 7 pm.
There are a few client tools and browser extensions that help with downloading HLS streams to a local disk.
However, none of them provides automated scheduled downloads to remote cloud storage.
This server will provide automated scheduled download of HLS streams to remote cloud storage of choice.

## Alternatives Considered

* ffmpeg cli utility running in cronjob - ffmpeg cli utility can be used to download HLS streams to a local disk. This can be scheduled to run automatically at specific time using cronjob on a server. However this does not work due to how ffmpeg handles brief network outages. ffmpeg cli utility would automatically end (with success exit code) This can be a problem for long live streams like dog daycare live streams that last up to 11 hours.

## MVP Tech Stack

* Go HTTP Server
* React Frontend

## MVP Architecture

### Metadata Flow
```mermaid
sequenceDiagram
  participant user as User
  participant fe as React Frontend
  participant be as HTTP API Server
  participant hls as External HLS Server (m3u8 url)
  user->>fe: enter m3u8 hls url
  fe->>be: metadata api call
  be->>hls: http get hls url
  hls->>be: download m3u8 playlist
  be->>fe: parsed json metadata
  fe->>user: display metadata
```

### HLS Download Flow
```mermaid
sequenceDiagram
  participant scheduler as Scheduler
  participant worker as Worker
  participant hls as External HLS Server
  participant storage as Remote Storage
  scheduler->>worker: start scheduled job
  loop every 5s
    worker->>hls: request m3u8 playlist
    hls->>worker: download & parse m3u8 playlist
    worker->>hls: request livestream chunk data
    hls->>worker: download livestream chunk data
    worker->>storage: upload livestream chunk data
  end
  scheduler->>worker: end scheduled job (at preconfigured timestamp)
```

## MVP API Definition

#### Retrieve Metadata
```
GET /api/v{1}/hls/
```
#### Initiate Download
```
POST /api/v{1}/hls/download
```

## Future Architecture / Infrastructure

[LINK](https://github.com/yoonsio/gohls/wiki/Future-Architecture)

## Learning Resources

* [Go Tour](https://go.dev/tour/list)
* [Cronjob](https://en.wikipedia.org/wiki/Cron)
* [Chrome Developer Tool](https://developer.chrome.com/docs/devtools/)

## Misc References

* [Markdown Diagram](https://mermaid.js.org/syntax/flowchart.html)
* [HLS](https://en.wikipedia.org/wiki/HTTP_Live_Streaming)
* [Apple Streaming Examples](https://developer.apple.com/streaming/examples/)
