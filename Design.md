## Data Flow
![Data flow.](http://i.imgur.com/LQ5irZS.png)

## API
Client request if new data available.

```http
GET http://example.com/check-updates?canvasID=<canvas-identifier>&tileX[]=1&tileY[]=1&version[]=<tile-version>&tileX[]=1&tileY[]=2&version[]=<tile-version>
```

Server response no new data.

```json
{
    "status": "no change"
}
```

Server response tile(s) updates.

```json
{
    "status": "new data",
    "tiles": [
        {
            "version": "<new-version>",
            "x": 1,
            "y": 1,
            "image": "<base64-image>"
        },
        {
            "version": "<new-version>",
            "x": 1,
            "y": 2,
            "image": "<base64-image>"
        }
    ]
}
```

***

Client send updates.

```http
POST /update-tile HTTP/1.1
Host: example.com
Content-Type: application/json; charset=utf-8

{
    "canvasID": "<canvas-identifier>",
    "version": "<current-version>",
    "x": 0,
    "y": 0,
    "image": "<base64-image-changes>"
}
```

Server response.

```json
{
    "version": "<new-version>",
    "image": "<base64-image-rendered-composite>"
}