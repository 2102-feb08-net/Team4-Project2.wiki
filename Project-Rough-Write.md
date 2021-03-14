# Wiki Racing aa
https://en.wikipedia.org/wiki/Wikiracing 

The objective of WikiRacing is to use the hyperlinks provided in a particular or randomly set Wikipedia.org
web page and navigate to the desired goal Wikipedia page. The game is designed to either be time based, or
the least amount of links necessary to get to the page. 

A race consists of a start page every player who plays the race will begin on, and an end page the user is attempting to navigate to. The app tracks the player's navigation and time taken to complete the race. After the user finishes playing the race, their score is added to a leaderboard unique to the race. Races occur asynchronously. Two players may run the same race at completely different dates and times. 



***

## Minimum Viable Product

### Functionality:
* User Creation
* User Login (depend on an authentication library?)
* View User Race History/Stats
* Fixed-Start Race Creation
* Browse Races
* Leaderboards
* Browse Users
* Add Users as Friends
* Compare User Stats



### Database:

**1. Users**
> * User ID
> * Username
> * Password


**2. Races**
> * Race ID
> * Author (FK -> Users)
> * Title
> * Race Type
> * Time Limit
> * Step Limit
> * Start page
> * End page


**3. LeaderboardLine**
> * LeaderboardLine ID
> * Race (FK -> Races)
> * User (FK -> Users)
> * Score
> * Time Elapsed
> * Steps Taken
> * DateTime When Race Was Completed


**4. PathStep**
> * PathStep ID
> * LeaderboardLine (FK -> LeaderboardLine)
> * Current Page
> * Step Number
> * Time Spent


**5. Friends**
> * Friend ID
> * User (FK -> Users)
> * Friend (FK -> Users)

***

## Stretch Goals

### Functionality:
* Write Comments on Races
* Random Race Creation
* Send Race Challenges To Other Users
* Bot protection


### Database:


**Comments**
> * Comment ID
> * User (FK -> Users)
> * Race (FK -> Races)
> * Body

