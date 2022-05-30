I'm constantly trying to prove out why we keep Data Details or UI/Web API details away from the business layer.

A quick exercise to highlight the benefits.

We are going to create a "War Games (1983)" style game "Global Thermonuclear War" We will then swap out the UI and Data Layer at various points.

See the [schedule](https://github.com/organic-adapter/detail-swapping/wiki/Schedule) for planned deliveries.

# Phase 1.x
We are going to focus on the business layer only and build out the game.

## Phase 1.0
Building out business layer of the game.
* What language am I going to Use? 
  * C# (.NET Core)
* How am I going to interact with the Business Layer? 
  * NUnit.
* How am I going to persist data? 
  * Memory Cache.
* What IDE am I going to use? 
  * I will mix it up using Visual Studio Code and Visual Studio 2022 Community.
  * _My current hypothesis is, I will be faster in VS versus VSC. The portability of VSC though I'll test in a later phase or different project._

## Phase 1.1
Since we're using unit tests, let's do a comparison between NUnit, XUnit and MSUnit. We are going to create tests in XUnit and MSUnit

## Phase 1.2
Let's add data layer that can persist information and load previous saves. 
We are going to start with the basic of basics. File centric saving.

# Phase 2.x
By this point we will have polished the Business Layer and all of the game mechanics. We will start building an actual UI.

## Phase 2.0
We'll first focus on a classic console inspired by the movie.

## Phase 2.1
Let's create a basic MVC Razor HTML classic console style.

## Phase 2.2
Let's create some APIs to interface with the business logic.
* TCP/IP
* Web API (.NET Core)
* Web Socket (SignalR)

## Phase 2.3
Let's compare some common SPA & MVVM frameworks out there. Blazor, VueJS, Angular

# Phase 3.x
Let's explore swapping out the data layer.

## Phase 3.0
Let's do ones I know have a free version MS SQL, MySQL, PostgreSQL.

## Phase 3.1
Let's try NoSQL next. MongoDB should get the job done.

# Phase 4.x
Rise of the machine. We need an AI to challenge us. Why stop at 1?

## Phase 4.0
Like in phase 1.x we are going to start with the basic business logic and interface using unit tests.

## Phase 4.1
How do we get the AIs to interact with TCP/IP, Web API and the biggest challenge a human interface?
_If we've built a good UI, our human interface should be easy to interact with._

# Phase 5.x
How could we handle Load Balancing? 

What sizes cripple the server?

What sizes cripple the network?

What are acceptable response times?

## Phase 5.0
Standard TCP/IP clients and servers. 

## Phase 5.1
Standard Web API clients and servers.

## Phase 5.2
Can an Event Bus save the day?

# Phase 6.x
See what happens when you don't do a security first application? How much harder is it to do that?

## Phase 6.0
Add security to console app. How would we detect a back door?

## Phase 6.1
Add OpenId to Web interfaces

# Bonus Phases
## How quickly can we seamlessly put this in the cloud?
## AI that can learn.
## AI that can play each other.
## AI that can beat a human.
## AI that can learn, "Not to Play"
## Add other games.