# Building a multiplayer jigsaw with no game server

I wanted to learn WebRTC properly, and a demo that sends "hello" between two tabs wasn't going to teach me much. So I built a co-op jigsaw puzzle. You upload a photo, pick a piece count, and share a link. Up to eight people solve the same board together, and the moves travel directly between their browsers.

A jigsaw turned out to be a good test. Dragging has to feel instant. Two people will reach for the same piece. Everyone must agree on which pieces have joined, and a session is long enough that somebody's laptop will go to sleep in the middle of it.

This article covers how it works, how I made the main decisions, and the outage that taught me more about WebRTC than the rest of the project put together.

## The shape of the system

One player's browser is the host. It holds the only authoritative copy of the board and decides every grab, drop and join. Everyone else is a guest. Guests connect only to the host, so the network is a star.

![Architecture diagram. A host browser connects directly to up to seven guests over WebRTC. Supabase handles room setup, storage and introductions. A TURN relay is used when no direct route exists.](./images/architecture.svg)

*The orange lines carry the game. Everything dashed or dotted is setup, saving, or a fallback route.*

The browsers still need a little help from outside:

- **Postgres** holds one row per room, with the puzzle settings, the last saved board, and a counter that says who may write.
- **Object storage** holds the photo.
- **A realtime channel** lets two browsers exchange the details they need to connect. Moves never go through it.
- **A small edge function** issues temporary passwords for a relay server, for players who can't connect directly.

All of that is Supabase, apart from the relay, which is Cloudflare's. The app itself is a static site built with React, TypeScript and PixiJS.

I chose a star over a full mesh because a mesh has no natural referee. If two people grab the same piece at the same moment, somebody has to say who got it. With a single host, that question is an ordinary check in one browser, with no consensus protocol needed.

The price is that the host's connection carries everyone's traffic. With eight players all dragging at 25 updates a second, the host would send about 1,400 messages a second. That number is why rooms stop at eight.

## Don't send the puzzle, send the recipe

A 494-piece puzzle has a lot of geometry. When I serialised every curve, it came to 1.8 MB. None of it crosses the network.

A room stores only the photo, a random seed, and the number of rows and columns. Each browser cuts the puzzle for itself from those values and gets the same result as everyone else. The starting scatter comes from the seed too, so a new room has no positions to send.

For that to work, the randomness has to be repeatable. Every random choice in the cut gets its own generator, derived from the seed plus a name for that choice, such as "the vertex at row 3, column 4". With one shared generator, changing the order in which I drew the edges would change the whole puzzle. With named ones, order doesn't matter.

### Pieces that actually fit

My rule for the cut is that pieces don't own their outlines. The generator creates each cut line once, and the two pieces on either side both point to it. One traces it forwards, the other backwards.

![Left, a small puzzle generated from a seed. Right, two neighbouring pieces pulled apart with their one shared edge highlighted on both.](./images/shared-edges.svg)

*Both halves of this figure come from the game's own generator.*

A tab and its matching blank can't disagree, because they are the same curve. Each interior corner is nudged by up to 8% of a cell so the grid looks hand-cut, and each tab varies a little in size and position. The neck is narrower than the bulb, so the pieces look locked together.

There is a catch. If I ever change those percentages, old rooms would cut into different shapes while their saved boards describe the old ones. Each room therefore records the version of the geometry rules it was made with. If the version doesn't match, the app explains the problem and refuses to open the room.

### Drawing 500 pieces

Clipping a photo to hundreds of curved outlines on every frame would be wasteful, so the app does it once. It cuts all the pieces onto large texture sheets when the board loads. From then on, each piece is a plain sprite.

The catch with that approach is seams. Two neighbouring pieces have soft, antialiased edges, and side by side they let a hairline of background show through. I fixed it by painting each piece one texture pixel past its true outline, using the photo itself. Neighbours now overlap slightly with identical pixels, and the line disappears.

## The one idea that simplified everything

Pieces don't store a position. They belong to groups, and each group stores a single offset, which is how far the whole group sits from where it belongs in the finished picture. A loose piece is a group of one.

A lot falls out of that choice:

- Moving 200 joined pieces means changing one offset.
- A group is in the right place when its offset is zero.
- Two groups fit together if they contain neighbouring pieces and their offsets are nearly equal.
- The puzzle is finished when one group is left.

![Two groups with offsets that differ by 8.6 pixels, under the 11.8 pixel tolerance, merge into one group with one offset.](./images/merging.svg)

*Checking for a join is a subtraction and a comparison. No curves are involved.*

After a join, the pieces line up exactly, because they now share one offset. Small errors can't build up as the puzzle grows.

It also keeps the state small. The full board for 494 loose pieces is about 40 KB of JSON, which is cheap enough to resend whenever something looks wrong. I rely on that a lot.

## What happens when you drag a piece

Dragging needs two different kinds of message, and WebRTC lets me have both. Each connection opens two channels.

The **control channel** is reliable and ordered. It carries things that must arrive: joining, grabbing, dropping, merge results.

The **movement channel** is neither. It carries positions during a drag. If one goes missing, the next is already on its way, and resending an old position would only add delay. Each update is numbered, so a late one gets thrown away.

![Sequence diagram. Guest A grabs a group and the host locks it. Guest B's grab is refused and B fetches the board. A's movement is relayed over an unreliable channel. On drop, the host merges and broadcasts the result.](./images/drag-sequence.svg)

*Solid lines must arrive. Dotted lines may be lost, and that's fine.*

If you had to wait for the host's permission before a piece moved, every grab would feel sticky. So your browser moves it straight away and tells the host at the same time. Usually the host agrees. If it doesn't, your browser fetches the real board and corrects itself.

Other people's pieces glide towards their latest known position over roughly a tenth of a second, which hides uneven network timing. The piece in your own hand is never smoothed.

The host plays through the same grab, move and drop rules as everybody else. It just skips the network. I didn't want a second code path for the host, because the two would have drifted apart.

## The outage

It all worked in testing. Then I sent the link to several people, and they sat on the connecting screen for 15 seconds before seeing this:

> Couldn't connect - this can happen on some mobile networks

They switched networks. It still failed. That message was a guess I had written in advance, and it sent everyone after the wrong problem.

I had tested with two browser windows on one machine. There, the browsers find each other over the local network and never have to cross a router. The hard part of WebRTC had never run.

There were several faults, stacked on top of each other.

**There was no relay.** Browsers behind home routers use a STUN server to learn their public address, then try to reach each other. Some networks, including a lot of mobile ones, assign a different external port for every destination. The address STUN reports is then useless to anybody else. In a star, one host on such a network can be unreachable for every guest, so guests changing their own Wi-Fi made no difference. The fix is a TURN relay, which both sides can reach.

**I was throwing away addresses.** Browsers discover possible addresses one at a time and send each as soon as they find it. These often arrive before the other side has finished processing the connection offer, and the browser rejects anything that comes too early. My code ignored the rejection. On one machine that costs nothing. Across the internet, the lost address might be the only one that works. Both sides now hold early addresses and replay them when ready.

![Sequence diagram. The guest's offer is followed at once by possible addresses. The host holds them until the offer is applied, then answers. The guest does the same in return.](./images/connection-sequence.svg)

*The highlighted steps are the fix.*

**"Try again" did nothing.** Each device keeps the same player ID, so the host saw a retry as a duplicate and ignored it until its own timer ran out. A new offer now replaces the old attempt.

**Every failure had the same message.** The app now distinguishes a host who never answered, a device with no way out to the network, a failed route, a dropped channel, and a plain timeout. Each gets its own explanation and advice. A missing host is reported after 8 seconds, while a slow connection gets the full 30.

With the relay live and those fixes in place, players on different networks can join each other.

### Why my tests were green

All 273 tests passed throughout. My fake WebRTC connection accepted addresses in any order, so the bug couldn't exist inside the test suite. The fake had the right methods and the wrong behaviour.

I rewrote it to reject early addresses as a browser does, then ran the real host and guest code against each other through it. Undoing the address or retry fix now turns the tests red. If I keep one lesson from this project, it's that a fake has to copy the rules about when you may call something, as well as what you may call.

### Keeping the relay password private

A relay costs money to run, and anything in a static site's code is public. A fixed relay password would be a free relay for whoever looked. The edge function keeps the real key and hands out credentials that expire after 12 hours. If it's down, the app waits up to five seconds and carries on without a relay, which still works for many players.

The endpoint is open, since the game has no accounts. Expiry limits the damage from a leaked password. It doesn't stop somebody from requesting a new one, so usage needs watching.

## Who is the host?

With no server, any player can take over hosting when nobody else is. That creates a problem. Suppose my laptop is hosting and goes to sleep. You take over on yours. An hour later mine wakes up, still believes it's in charge, and saves its old board over your progress.

"Is a host online?" isn't a safe test. Two people can both see that nobody is there and both start hosting. The online indicator can also be out of date.

So the database keeps a counter for each room. To become host, you ask to raise it from the value you last saw. Only one request can succeed. Every save carries the counter the host was given, and the database refuses the save if the number has moved on.

![Sequence diagram. Laptop A hosts with counter 1 and sleeps. Laptop B claims the role and the counter becomes 2. When A wakes, its save with counter 1 is rejected and it steps down.](./images/host-epoch.svg)

*This is a fencing token, a standard distributed systems pattern, in a single database column.*

The online indicator still decides which screen you see. It never decides who is allowed to write.

Taking over also requires pressing a button. I didn't want a link preview or a forgotten background tab to become the host by accident.

There is a delay in this design. An old host finds out only when it next tries to save, about ten seconds after a change. Saved data is protected the whole time, but for a short while two browsers can both think they're in charge.

## The link is the password

There are no accounts. A room's code is ten random characters, and knowing it gets you in. That is only secure if nobody can list the codes.

The app's database key ships to every visitor, so I assume everybody has it. If that key could read the rooms table, one query would expose every puzzle. The key therefore has no access to the table at all. All it can do in the database is call four functions: create a room, open a room, claim hosting, and save. The last three only work on a room whose code you already have.

The same thinking applies to photos, and it caught me out. I wanted people to be able to change their photo before starting, so uploads overwrote the previous file. Overwriting needs permission to look up existing files, and that same permission would let anyone list the folders, which are named after room codes. I gave up overwriting. Every upload gets a new random name, and I accept some orphaned files as the cost.

Anyone with the link can play, and could also cause trouble. For a puzzle among friends, I think that's the right trade.

## Edge cases

| Situation | What happens |
| --- | --- |
| Two people grab the same piece | The first request to reach the host wins. The other player's browser refetches the board. |
| You drop a piece next to one somebody is holding | Nothing joins yet. The check runs again when they let go, so pieces never jump into a moving hand. |
| One drop connects two separate groups | The host checks for joins a second time after merging, so all three become one. |
| A player disconnects mid-drag | The host releases their piece where it last saw it. |
| Movement updates arrive late or out of order | Each carries a number, and older ones are dropped. |
| A guest's board drifts from the host's | Guests check for gaps in the control messages and ask for the full board. The host also resends it every 30 seconds. |
| A ninth player opens the link | They're told the table is full and aren't offered a pointless retry. |
| The host switches tabs | The board saves at once, because browsers slow down timers in background tabs. |
| Someone drags a piece off the table | Pieces and camera are both kept inside the area used for the starting scatter. |
| The photo is in a format the browser can't read | The app tries to decode it and suggests exporting as JPEG if that fails. It doesn't judge by file extension, since support varies by browser. |
| The photo is huge | Files over 20 MB are refused before decoding. The rest are scaled to at most 2048 pixels on the longest side. |

Photos are converted once, at upload. Every player then downloads the same ordinary WebP or JPEG, whatever the original was.

## Would I use a server next time?

After the outage I sat down and worked out what a server would cost. Compute is almost nothing. A room needs under 1 MB of memory by my estimate, and one core could handle several hundred of them. Bandwidth is the real expense, and peer-to-peer hides it by putting it on a player's home connection.

I compared a few options:

| Option | Verdict |
| --- | --- |
| Supabase Edge Functions | They have time limits measured in minutes and no way to send all eight players to the same instance. Good for issuing passwords, wrong for a game session. |
| Sending moves through the realtime service | One busy room would use up the free monthly allowance in under 24 minutes. |
| A small always-on server | Works, but I'd be maintaining a machine, or using a free tier that sleeps when players pause to think. |
| Cloudflare Durable Objects | The best match. One addressable object per room, handling one message at a time, is the host model I had already built by hand. |

A server would delete the trickiest parts of this project: the connection setup, the relay, and the host handover. It would also fix something no relay can. When the host closes their laptop, the session stops until somebody takes over.

If the goal were a product, I'd use Durable Objects. The goal was to learn WebRTC, and a server would have removed the thing I was there to learn.

## Where it stands

I've paused the project with multiplayer working and a few things unfinished:

- **Restoring a saved board.** The host saves the board safely, but taking over a room doesn't load that save yet. It starts again from the original scatter.
- **Limiting movement updates.** 25 a second is the rate I designed around. The app currently sends one for every pointer event, which can be more.
- **Measuring large puzzles.** I haven't profiled the 500-piece setting for a steady 60 frames a second. Finding the piece under the pointer checks every piece in turn, so I'd look there first.

I came to learn WebRTC, and I expected the hard part to be sending data. That part was easy. The work was in everything around it: finding a route between two strangers' networks, deciding who is right when they disagree, and noticing when somebody has quietly gone away.
