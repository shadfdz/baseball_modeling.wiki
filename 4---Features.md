### Feature Engineering

All Features were created as a difference between the opposing teams. The rolling data is calculated over a **25 preceding game** window unless stated. 

##### The difference between the stats of the starting pitcher and the 
* [WHIP](https://en.wikipedia.org/wiki/Walks_plus_hits_per_inning_pitched) - a [sabermetric](https://en.wikipedia.org/wiki/Sabermetrics) which is the walks + hits / innings pitched. This metric would indicate how often a pitcher gets a batter on to a plate. The lower the number, the better.

* [K/BB](https://en.wikipedia.org/wiki/Strikeout-to-walk_ratio) - strike to walkout ratio. An established stat which shows how often a pitcher gets to strikeout a batter vs how often the pitcher lets a batter walk to a plate. 
 
* [FIP](https://www.mlb.com/glossary/advanced-stats/fielding-independent-pitching) - Fielding Independent Pitch. An established stat for a pitcher which indicates how in control a pitcher is over the game. 

* SDT_PT - single + double + triple / pitches thrown. This would indicate how often the pitcher allows the batter to get to a plate.

* A_INN - average innings played

* hit_pt - hits over pitches thrown

* tb_pt - to base over pitches thrown

* a_days_since - average days since played

* so_50 - average strikeouts over 50 games 

#### Team Pitching Features
* HitWalks - hits over walks

* atBat_strikeout - abBat over total strikeouts

* hit_outs - hits over total strikeouts

* a_so_10 - average strikeouts over 50 preceding games

* sdt_fo - single + double + tripe / strikeouts

* score_fo - total score / strikouts

* a_fe - average field error

* hr_so - homeruns / strikouts

#### Team Batting Features
* a_hr - average home runs for last 10 games 

* hrHits - homeruns / hits

* BA - batting average. hits / atBat

* strike_AB - strikeouts / atBat

* Sachits - sacrificial Hits / Hits

* score_pa - score / plate appearances

* win_50 - total wins over last 50 games
