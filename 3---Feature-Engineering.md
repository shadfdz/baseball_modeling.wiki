### Feature Engineering

All Features were created as a difference between opposing teams. The rolling data is calculated over a 25 preceding game window unless stated.

#### Starting Pitch Features
* [WHIP](https://en.wikipedia.org/wiki/Walks_plus_hits_per_inning_pitched) - a [sabermetric](https://en.wikipedia.org/wiki/Sabermetrics) which is the walks + hits / innings pitched. This metric would indicate how often a pitcher gets a batter on to a plate. The lower the number, the better.

* [K/BB](https://en.wikipedia.org/wiki/Strikeout-to-walk_ratio) - strike to walkout ratio. An established stat which shows how often a pitcher gets to strikeout a batter vs how often the pitcher lets a batter walk to a plate. 
 
* [FIP](https://www.mlb.com/glossary/advanced-stats/fielding-independent-pitching) - Fielding Independent Pitch. An established stat for a pitcher which indicates how in control a pitcher is over the game. 

* SDT_PT - single + double + triple / pitches thrown. This would indicate how often the pitcher allows the batter to get to a plate.

* A_INN - average innings played for 