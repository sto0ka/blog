---
title: "Ashen Gate, One Month On: Before and Now"
date: 2026-12-27 12:00:00 +0800
categories: [GameDev, Projects]
tags: [Godot, Vulkan, GDScript, Linux, Windows, FPS, Testing]
comments: true
media_subpath: /assets/img/ashen-gate-update
image:
  path: court.jpg
  alt: The steps down to the Sunken Court, split down the middle between the old look and the new one
---

A month ago I [wrote about Ashen Gate](/posts/ashen-gate/), my first-person dark fantasy in Godot. It had three chapters then. It has eighteen now, plus a walk around a Spanish monastery, and there's a free build on [itch.io](https://sto0ka.itch.io/ashen-gate) for Linux and Windows.

The first public build went up on 24 December. This post is about what has changed since. I rebuilt the look of every chapter and gave each one something new to find. All the pictures below were taken from the same spot in both builds.

## The look

### Everything was made of the same bricks

The old walls used one brick pattern nearly everywhere. A cathedral, a customs house and a buried alien city all looked as if the same builder had done them in one weekend.

![The nave at Bonaval, brick on the left and dressed stone on the right](bonaval.jpg)
_Bonaval. The columns are stone now, the window has leaded glass and somebody has put a carpet down._

Stone, wood and metal all have new surfaces. Each chapter also got its own pass for windows, plants, fittings and lamps, so a place looks like somebody lives or works there.

![The Glass Basin, with ringed brick towers on the left and carved towers on the right](glass-basin.jpg)
_The Black Expedition. The towers used to be brick tubes with glowing hoops._

![The garden above the Register, before and after](register-garden.jpg)
_The garden above the Register. The trees have leaves, and the fruit has stopped being cubes._

### The people didn't belong

The monsters were always painted. The townspeople were simple 3D figures, and next to the monsters they looked like they'd wandered in from another game.

![A street in Merrow. Above, a plain grey figure. Below, a painted fisherman in a worn coat](merrow-street.jpg)
_Merrow. Same man, same spot._

So eighty of them are now painted, in the same dark style as everything that wants to kill you. The light in the scene still falls on them, which is what stops them looking like cardboard. I make the art with AI tools and keep sending it back until it fits. Seraphina is the exception for now and keeps her 3D model.

![The night market, before and after](glass-parish.jpg)
_The Glass Parish. The kneeling figure on the right was already painted. Now the traders match._

### Some rooms were barely finished

The Fleshworks is a chapter about living machinery. One of its main rooms was mostly white boxes.

![The nerve loom. Above, blank white walls. Below, ribs and red tissue](nerve-loom.jpg)
_The nerve loom. The white boxes were meant to be ivory screens._

![The reed village, before and after](reed-village.jpg)
_The Isle of Two Blades. Thatch, paper windows and reeds that look like reeds._

### And it runs better

There are now **Low**, **Medium** and **High** presets. On the integrated Intel graphics in my test machine, a frame at 720p used to take 57 to 102 ms, depending on the chapter. On Low, even the heaviest view I measured now takes under 40 ms, and nine in ten take under 30. If the first build crawled on your laptop, try this one.

## What you do

Every chapter has at least one new thing to discover. You can walk past nearly all of it, and the main route hasn't changed. A few that don't spoil much:

- **The Bell Tower.** Jam one bell, and the thing hunting you follows the other.
- **The Long Relay.** Teach the girl on the night shift which handle to pull. When a pipe bursts, you can send her and see to someone else.
- **The Grey Reach.** Two callers are on the wire, and only one is alive. Compare the sounders and work out which before you answer.
- **The Glass Parish.** Get past two guards with a copied seal. One looks at the seal. The other looks at you.
- **The Crown of Briars.** Watch a knight through a hole in a hedge before you fight him. You can answer his moves through the gap.

There are no new weapons or enemy types. I wanted more reasons to listen, look and wait.

## What comes back

This is the part I care about most. More of what you do now turns up again later.

Cut a small mistake into a brass plate in the House of Yesterday and you'll meet it again two chapters later, somewhere you won't expect. If a certain person tells you the truth in Chapter III, you can decide what to do with it in Chapter XV, and Chapter XVIII remembers. Give someone your turn at a crossing in Chapter IV and look out for their help in Chapter V.

If you miss one of these, the game won't mention it.

## Testing it

The first post had four automated test suites. There are 160 now. They play through chapters without a screen, check that old saves still load, and look for holes in the floor. The last full run found a crash in the Long Relay that I'd have shipped otherwise.

The tests can't tell me whether any of this is fun, though. Nobody has played the new version from start to finish yet, so I don't know if people will notice the new scenes or walk straight past them.

## Try it

**[Ashen Gate on itch.io](https://sto0ka.itch.io/ashen-gate)**, free, for Linux and Windows. The source is on [GitHub](https://github.com/sto0ka/ashen-gate) to read.

If you play it, I'd love to know three things:

1. Where did you stop, and why?
2. What did you find that wasn't on the main route?
3. Did anything you did earlier come back?

Thanks again to [javierb507](https://github.com/javierb507), whose [reconstruction of Bonaval](https://javierb507.github.io/Bonaval/) is the monastery you walk through in the game.
