# rook-netplay

Multiplayer rooms over WebSocket. The server decides what happens, sends snapshots of the game, and clients blend between them for smooth movement. Written in plain [Rook](https://github.com/Fanorisky/RookLang). Clients run on desktops, Android and in browsers. Servers run on desktops and Linux hosts.

```sh
rook add registry:netplay@1.0.0
```

## The server

Extend `Room` with the rules of your game.

```rook
import collections
import json
import netplay

struct Move { var x: Float; var y: Float }

class Arena extends netplay.Room {
    var players = collections.Map<Int, Move>()

    override fn joined(member: netplay.Member) { this.players.set(member.id, Move(0, 0)) }
    override fn left(member: netplay.Member) { this.players.remove(member.id) }

    override fn received(member: netplay.Member, kind: String, data: json.Value) {
        match json.fromValue<Move>(data) {
            Ok(move) => this.players.set(member.id, Move(clamp(move.x, 0, 320), clamp(move.y, 0, 180)))
            Err(_) => member.kick("invalid move")
        }
    }

    override fn states() -> [netplay.State] {
        let result: [netplay.State] = []
        for (id, at) in this.players.items() { result.push(netplay.State(id, [at.x, at.y])) }
        return result
    }
}

fn arena(name: String) -> netplay.Room { return Arena() }

async fn main() {
    let server = netplay.Server(arena)
    match server.listen("0.0.0.0", 7777) {
        Ok(port) => print("ready on port ${port}")
        Err(error) => assert(false, error)
    }
    await server.run()
}
```

| Method of `Room` | When it runs |
| --- | --- |
| `joined(member)`, `left(member)` | A player arrived or left |
| `received(member, kind, data)` | A message arrived. Check it with `json.fromValue` |
| `step(dt)` | `rate` times per second. Move everything here |
| `states()` | After each step. Return what clients should see |

`broadcast(kind, data)` sends a message to all players and `member.send(kind, data)` to one. The data can be anything that `json.encode` accepts. `room.capacity` limits the players per room.

`Server` has the limits `maxRooms`, `maxMembers` and `maxMessages` per player and second. Set `origins` to the address of your page to keep other websites out. Use `listenTLS` or a proxy with TLS for games on `https://` pages, because browsers only open `wss://` from there.

## The client

`update` never waits, so call it in the game loop.

```text
let client = netplay.Client()
client.connect("ws://127.0.0.1:7777", "lobby", "Rani")

// Every frame:
client.update()
while true {
    match client.poll() {
        Some(event) => { ... }
        None => { break }
    }
}
client.send("move", Move(x, y))
for state in client.states() {
    if state.id != client.id { drawPlayer(state.values[0], state.values[1]) }
}
```

| Event | Meaning |
| --- | --- |
| `Open(id)` | The server accepted the client |
| `Joined(id, name)`, `Left(id)` | Another player. The players that were already there arrive as `Joined` too |
| `Message(kind, data)` | A message from the room |
| `Closed(reason)` | The connection ended. Call `connect` again to return |

- `states()` shows the game `client.delay` milliseconds in the past. Raise the delay when movement stutters. Draw your own player at the position you computed yourself, so that it reacts at once.
- `latest()` returns the newest snapshot without blending, to correct your own position when it is far from the server's.
- `latency` is the time to the server and back in milliseconds.
- Send positions or inputs about 20 times per second, not every frame.

Snapshots carry all states of a room as JSON, with three decimals. That suits rooms with up to about a hundred moving things.
