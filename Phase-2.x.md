# Phase 2.0
## CLI Commands and Help
This will be my first experience with the new C# 10 console template. ... Learning ... Learning ... Done ... 8910ms

Interesting idea. I have no strong opinions one way or the other at the moment. I may have opinions after. We are not going to go full Joshua. We'll save that to just before the robot revolution.

Projected time to work on this: 3-4 hours.

Actual time: 3 hours.

We are going to build:
* LOGON
  * List Games
  * Authorization
* Unauthorized Screen
* GLOBAL THERMONUCLEAR WAR
  * Basic commands to select a player.
  * We will have to extend the GameManager to account for a single player experience.
  * It will only display the top 100 targets based on population.
  * We will only allow 2 primary targets, 3 secondary targets and 4 tertiary targets.
    * _If you've ever had to fill out by hand +20000 lines, you'll understand the need to limit the number of entries._

### Comments
Off hand I'm not seeing a way for the new Console templates to switch to an async Main. I'll need to dig a little deeper.

The UI doesn't indicate if it's a primary, secondary or tertiary target. Not sure we care at this point since we are not really using those concepts in our target assignments yet.

## CLI Graphics
Actual: 3 hours.

I've been looking into it. ASCII graphics won't be very useful since it'll just be ASCII art. Instead we should do a damage readout after the impacts have resolved.

### Comments
We reduced scope in this area. The original estimate of 5 points is no longer valid.

# Pre-Phase 2.1
We introduced a lot of new ideas, but we didn't extend any of the unit tests. Let's slow down and take the time to get more coverage.

I also see some cheap refactors (such as TargetingEngine should be called TargetingCalculator)

# Phase 2.1
