## Data Flow
![Data flow.](http://i.imgur.com/aQ3oKdP.png)

## API
Client request if new data available.

```http
GET http://example.com/api/v1/check-updates?canvasID=<canvas-identifier>&tileX[]=1&tileY[]=1&version[]=<tile-version>&tileX[]=1&tileY[]=2&version[]=<tile-version>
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
POST /api/v1/update-tile HTTP/1.1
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
```

## Architecture
### Client
Canvas is divided into tiles. Tiles are be dynamically added on edges as the user scrolls, allowing unlimited drawing space. Canvas tiles are unloaded once out of frame, and only loaded back when needed, to avoid OOM errors.

A tile consists of three layers. Top layer contains active drawing from the user. When the tile syncs data (every second or two? multiple times per second?) the top layer is pushed to the middle layer, and the top layer is cleared. When the server reports back with the synchronized drawing, the middle layer is cleared, and the synchronized drawing replaces the bottom layer. The bottom layer includes a tile version code, as specified by the server. All three layers are composited when displayed to the user.

### Server
Upon check for updates, compare each of the queried tile version codes to the corresponding ones on the server. Any out-of-date tiles return the new image data and version code.

Upon submit update, pulls the most recent tile version (for said canvas id and tile location), and composites it with the provided changes. Save the tile revision, then update the current tile revision id. If update fails (race condition: another process updated the tile while this one was processing), pull the new most recent tile version and repeat. Delete old versions of this tile from the last 30 minute time block (so one version of history is saved per 30 minutes). Send the composite image and new version code.