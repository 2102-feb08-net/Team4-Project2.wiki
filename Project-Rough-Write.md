# Wiki Racing
https://en.wikipedia.org/wiki/Wikiracing 

The objective of WikiRacing is to use the hyperlinks provided in a particular or randomly set Wikipedia.org
web page and navigate to the desired goal Wikipedia page. The game is designed to either be time based, or
the least amount of links necessary to get to the page. 


***

## Minimum Viable Product

### Functionality:
* User Creation
* User Login (depend on an authentication library?)
* Browse Users
* View User Race History/Stats
* Browse Races
* Leaderboards
* Race Creation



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

***

## Stretch Goals

### Functionality:
* Add Users as Friends
* Write Comments on Races


### Database:

**1. Friends**
> * Friend ID
> * User (FK -> Users)
> * Friend (FK -> Users)

**2. Comments**
> * Comment ID
> * User (FK -> Users)
> * Race (FK -> Races)
> * Body

