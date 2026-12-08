# Sharp Sharp Rank

A lane-crossing arcade game set in a South African minibus taxi rank. Get your commuter across the hooting traffic, pick a path through a pothole-riddled road past trolley pushers and hand carts, and into an open taxi bay before it leaves.

## Play

Open `index.html` in any browser. No build step and no dependencies (fonts load from Google Fonts if you're online).

**Controls:** arrow keys or WASD to move, `P` to pause, `M` to mute the hooters. On touch screens, swipe the board or use the on-screen buttons.

**Rules:**
- Fill all five taxi bays (BARA, TOWN, KASI, JOZI, PTA) to go up a level. Traffic speeds up and more potholes appear each level.
- Get hit by a vehicle, a trolley or a cart, fall in a pothole, or run out of time and you lose a life. You have 3.
- Reach the bay where the gaatjie is waving for an extra R200.

## Run with Docker

```bash
docker build -t sharp-sharp-rank .
docker run -d -p 8080:80 --name sharp-sharp-rank sharp-sharp-rank
```

Then open http://localhost:8080.
