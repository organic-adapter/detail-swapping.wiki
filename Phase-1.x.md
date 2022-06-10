# Reflections
## Design and Estimations
This is why precision vs accuracy matters
* Point estimate accuracy: Spot on.
* Projected time accuracy: Off by 3.5 hours.

Overruns in time estimates came from a design miss. Granted this was not an exercise in design a critical feature was missed. __Geography__.

## Comments on Current implementation
One of the knowns going into the project was, as you scale up the number of cities (Settlements) and Missile Delivery Systems (MDS) it takes longer to calculate distances and the best arrangement of MDS firing against what City. At minimum it would be some sort of O(n^2) or close to it O(n * m).

The Simulator Unit test takes 2 minutes to do a rudimentary calculation of +43000 cities and +43000 Silo's firing SRMs with a range of 1800km.

__Onto phase 2__

# Phase 1.0
## Create opposing sides and selection commands
Starting Day 2022-05-30. 

Projected time to work on this: 2 hours. 

Actual: 1.5 hours.

Notes:
No real surprises here.

## Create a basic "world"
Starting Day 2022-05-30. 

Projected time to work on this: 2 hours.

Actual: 2 hours.

Notes:
I decided to make an abstract InMemoryRepository. This took some extra time that could have been spent when I first spun up the repositories for Competitors.

I also refactored the name WarManager to GameManager.

There is an engine smell so far in the country assignments. We might be able to put country assignments into an engine (since it's calculating versus coordinating).

## Create missile types, subs and bombers
Starting Day 2022-06-01.

Projected time to work on this: 3-4 hours. This will be split across multiple days. I am accounting for context switching and cold starts. (during the weekday I can sometimes squeeze in 30 minutes-60 minutes per day)

Under Estimated: 1 hour in prior task.

Actual so far: 5 hours.

Notes 2022-06-02:
*1 hour in, coding coding coding, happy as a clam* Wait a minute.......... I forgot geometry exists. How do I calculate distance without coordinates?
I need to back track slightly to what SHOULD have been in the basic "world" designs was basic coordinates.

Fun Fact: It is rather difficult to find a good algorithm to calculate distance. They all have slightly different rounding issues.

I chose to sacrifice historical accuracy (reduction in research) to craft the general idea. We can always go back and adjust the numbers once we have everything in place. This will be a good place to also test persisting missile stats and loading them rather than having hard coded C# definitions.

PUNTING: the hour of missile research into the future.

Basic Movement Assumptions:
Missiles and Air moving vehicles can move freely anywhere.

We are going to assume all countries are approximately 50km in radius.

We are going to ignore land moving vehicles, though they can fundamentally move. The purpose of these vehicles is to avoid getting taken out by conventional means. We are going to assume they are doing their jobs superbly.

Water moving vehicles are going to only be able to move between "loitering" positions within the ocean and within 100km of a settlement of an ocean adjacent country.

## Creating Country Stats and Targeting Commands
For us to get any flavor, we need to have the concept of statistics and values based on those statistics.

We will only prioritize the following:
* Civilian Population
* Military Power
* Industrial Output
* Food Output

# Phase 1.1 & 1.2
Starting Day 2022-06-07.

Projected time to work on this: 3-4 hours.

Actual: 6 hours

The scale of testing allowed me to create xUnit and MSTest equivalents in minutes. Most of the work will be going to the file resources/repositories.

I have decided to focus on JsonFile resources. We will only have a RootPath in the configuration for now.

I found a csv of city lat & lng from Pareto Software, LLC, the owner of Simplemaps.com. Easy enough to convert to JSON.

I will use AutoMapper to map between that version and the contract for the business layer.

An important copyright note _The Customer may not publicly redistribute the Database without prior written permission. Customers can transfer their license to a third-party, at the sole discretion of the Provider, by submitting a request via email._

As such I will be adding the file in the .gitignore to prevent it from getting checked in (even though this is the free version) best to keep our nose clean 😄.

Some design changes:
* I did an AutoMapper no-no by not setting up a default constructor. Created a resolver instead.
* It ended up being easier to set up Moq + Dependency Injection in the simulator unit test to set up the AutoMapper profiles.
* Created a WorldFactory to inject into the GameManager so we could control how we create worlds.