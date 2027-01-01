# Petit Sumo

Write a sumo's character in eight rules at most, then watch it fight.

**[Play](https://point-dev.github.io/petit-sumo/)**

[![Two round sumos pushing each other on a clay ring](preview.png)](https://point-dev.github.io/petit-sumo/)

```
name "My sumo"
oyakata "Hana"
body medium

if the edge is close: go to center
if they are close: charge
else: advance
```

The oyakata is the coach who trains a sumo: that is you. The line is optional, and the name travels with your challenge links.

The first rule that applies decides, so put the important ones on top. After a defeat, the page highlights the rule your sumo was following when it left the ring.

There are five opponents to beat. **Challenge a friend** then puts your sumo in a link. The page hides its rules until your friend beats it, but anyone who decodes the link can read them.

## Good to know

- Charging and dodging cost breath. An exhausted sumo is slow.
- A charge stuns a sumo that is not holding firm.
- Hit from behind, a sumo can barely resist.
- The ring shrinks after 8 seconds.
- There is no luck: the same two sumos always give the same result.

## Is there a perfect sumo?

I don't know of one. I had a program breed sumos against each other. An early version of the game was broken: two rules won 98% of the fights. After the fix, the strongest sumos it found beat each other in circles. If you find one that beats everything, please open an issue with its link.

## How it works

Everything is in `index.html`: the language, the fight and the drawing. No dependencies, no server, no account. To run it on your machine, download the file and open it.
