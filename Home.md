# **EPL Analysis**

## Goal
1. Find the top 11 and bench player for upcoming week in English premier league
2. To predict the score of upcoming week in English premier league

## Data
We are using the historical data of matches and player from the website - [fbref](https://fbref.com/)

## Data Type
1. Match summary of the each and every match
   * score
   * XG of both the team
   * Playing 11 and bench player
   * team stats
   * players stat in the game
     * summary
     * passing
     * pass type
     * Defensive action
     * possession
     * misc.
  * goal keeper stat
  * shot summary in the match
2. player wise (individual stat)
  * percentile vs other similar player
  * standard stat
    * playing time
    * performance
    * per 90 minute performance
    * expected performance per 90 minute

# How we can achieve the Goal
We will create two model
1. Model A
2. Model B
## Model A
Predict the match score
### Feature
1. current year performance in the league
2. current records of home/away games in the league
3. Historical performance against the upcoming opponent in Home/Away
4. Expected playing 11 and their impact against the upcoming opponent

## Model B
Predict the best 11 for upcoming match
### Team criteria to choose best 11
1. 4-5 defenders
2. 1 goalkeepers
3. 3-4 mid fielders
4. 2-3 attackers
5. Bench

### Feature
1. Past performance of player against the upcoming opponent
2. current player form
3. past performance in home/away matches


 




