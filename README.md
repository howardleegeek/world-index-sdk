# ClawVision — Real-Time World Index SDK

> `world.query()` for the physical world.

ClawVision indexes the real world in real time. 30,000+ phones capture 1 frame per second, spatiotemporally indexed via H3, queryable via API.

## Quick Start

```bash
pip install clawvision    # Python (coming soon)
npm i @clawvision/sdk     # Node.js (coming soon)
```

```python
from clawvision import World

w = World(api_key="your_key")

# What's happening at Times Square right now?
events = w.query(lat=40.758, lon=-73.9855, radius=200, hours=1)
for e in events:
    print(e.cell, e.ts, e.summary)
```

## API Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /v1/world/cells` | List active H3 cells with latest events |
| `GET /v1/world/stats` | Network-wide statistics |
| `GET /v1/world/events` | Query events by location and time |
| `POST /v1/nodes/register` | Register a new vision node |
| `POST /v1/events/frame` | Submit a frame from a node |

## Architecture

```
Phone Fleet (30K+)
  ↓ 1fps JPEG + GPS + Audio
H3 Spatial Index (res 9, ~100m cells)
  ↓ Event stream
world.query() API
  ↓ Structured responses
Your Application
```

## Links

- **Portal**: [clawvision.org](https://clawvision.org)
- **Live Map**: [clawvision.org/map](https://clawvision.org/map.html)
- **API Docs**: [clawvision.org/api](https://clawvision.org/api.html)
- **Whitepaper**: [Real-Time World Index](https://clawvision.org/whitepaper.html)

## Category

ClawVision defines the **Real-Time World Index (RTWI)** category:
- World Labs generates synthetic worlds → ClawVision indexes the real one
- Hivemapper maps roads → ClawVision indexes all scenes
- Niantic scans 3D twins → ClawVision streams live events

## License

Apache 2.0
