![juicy_demo_0](https://github.com/LIONisaQT/LIONisaQT.github.io/blob/master/static/img/1_minshmup/juicy_demo_0.gif)

Welcome to the Juicy Shmup wiki!

I document/blog my progress here, hopefully somewhat consistently.

Juicy Shmup is, at its core, a top-down shoot 'em up. Taking inspiration from [Juicy Breakout](http://grapefrukt.com/f/games/juicy-breakout/), I wanted to build a simple game that felt satisfying to play. That means crisp sounds, particle effects, screen shake, and all that good stuff--all while keeping the core loop the same.

## Hit list of things I want

| **Feature** | **Completion** | **Notes** |
| :--- | :--- | :--- |
| Box2DLights | 100% | All current entities done, will need to reduce this percentage when I'm adding more enemies. |
| Screen shake | 90% | Might need to tweak values when more space entities are added. Right now uses Math.random, I want to use Perlin noise instead. Inspired by [this GDC talk](https://www.youtube.com/watch?v=tu-Qe66AvtY). |
| Game speed controls | 80% | Implementation done for the most part, but I want a quadratic decrease in game speed after an enemy dies, as the current linear function doesn't look that good. |
| Particle effects | 62.5% | Most particle effects are done. Right now a point light plays during bullet death, and I'm not sure if I really need one. |
| Enemy logic | 16.6% | Kamikaze enemy sort of done, just need a sprite for it. Dogfighters can shoot and track the player, but needs a bit more logic, and currently uses a flipped player sprite for now. A couple enemies would be nice, anything extra is a stretch goal. |
| Weapons | 7.6% | Nothing yet on what different bullet logic, just have a simple bullet for now. Like enemies, a couple weapons should be good, any extras are nice stretch goals. |
| Scoring | 1% | I have an idea in mind, but haven't gotten around to implementing it at all yet. Might be a stretch goal, depends on how fast I can do enemies. |
| Power-ups | 0% | I have a bunch of ideas, but other things are priority. Mostly stretch goal. |

## [Trello board](https://trello.com/b/2u73k5l1)
Click the title for a link to the Trello board to watch my progress.

## [Dev blog](https://github.com/LIONisaQT/juicy-shmup/wiki/Dev-Blog)
Click the title for a link to my dev blog for this project.