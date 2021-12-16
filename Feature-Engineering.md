To make a predictive model for my response variable (home_team_win), I generate a ton of features which might be able to help determine the value of the response variable. The features are generally baseball statistics which play an important role in evaluating the progress of a team. In this study, I select and calculate the features based on the info from Wikipedia (Baseball Statistics). 

# Basic Baseball Statistics

Some features can be directly extracted from the baseball database such as Plate Appearance, atBat, Hit, and Walk. They require minimal efforts when coming up with my feature list as they are already available. 

# Advanced Baseball Statistics

Due to the limited number of features existed in the database, I calculate some new features in hopes of enhancing the predictive power of my ML model. (e.g. Batting average, slugging percentage, and home runs per hit)

# Data Conversions

* Data length: 16188 observations from 2007-02-26 to 2012-06-28 
* Take difference between home team and away team
* Rolling over last 60 days and 200 days separately (so two versions of dataset to try)
* Any missing value?
  * “Home_Run” and “Strikeout” (replace it with the mean)
* Lose some observations during table joining
  * 10913 observations from 200-day
  * 10852 observations from 60-day
  * 16188 observations from original

# Feature List

|   Features  |  Full Name of Feature    |  Description |
| ----------- | ------------------------ |  ----------- |
| P_diff      |   plateAppearance        | number of completed batting appearances|
| B_diff      |	atBat	                 | plate appearances, not including bases on balls, being hit by pitch, sacrifices, interference, or obstruction|
| H_diff      | Hit                      | reaching base because of a batted, fair ball without error by the defense |
| W_diff | Walk	| A walk (or base on balls) occurs when a pitcher throws four pitches out of the strike zone, none of which are swung at by the hitter. |
| S_diff | Strikeout | number of times that a third strike is taken or swung at and missed, or bunted foul. Catcher must catch the third strike or batter may attempt to run to first base. |
| HBP_diff | Hit_By_Pitch | times touched by a pitch and awarded first base as a result |
| Double_Play_diff | Double_Play | one for each double play during which the fielder recorded a putout or an assist. |
| Triple_Play_diff | Triple_Play | one for each triple play during which the fielder recorded a putout or an assist |
| BA_diff   | batting average | hits divided by at bats (H/AB) |
| slug_diff | slugging percentage | total bases achieved on hits divided by at-bats (TB/AB) |
| TB_diff   | Total bases | one for each single, two for each double, three for each triple, and four for each home run [H + 2B + (2 × 3B) + (3 × HR)] or [1B + (2 × 2B) + (3 × 3B) + (4 × HR)] |
| TOB_diff | Times on base | times reaching base as a result of hits, walks, and hit-by-pitches (H + BB + HBP) |
| OBP_diff | On-base percentage | times reached base (H + BB + HBP) divided by at bats plus walks plus hit by pitch plus sacrifice flies (AB + BB + HBP + SF) |
| OPS_diff | On-base plus slugging | on-base percentage plus slugging average |
| PA_per_SO_diff | Plate appearances per strikeout | number of times a batter strikes out to their plate appearance |
| BB_to_K_diff | Walk-to-strikeout ratio | number of bases on balls divided by number of strikeouts |
| HR_per_H_diff	| Home runs per hit | home runs divided by total hits |
| AB_per_HR_diff | At bats per home run	| at bats divided by home runs |
| GPA_diff | Gross production average | 1.8 times on-base percentage plus slugging percentage, divided by four |
| BABIP_diff | Batting average on balls in play	| frequency at which a batter reaches a base after putting the ball in the field of play. Also a pitching category. |
| GO_AO_diff | Ground ball fly ball ratio | number of ground ball outs divided by number of fly ball outs |
| ISO_diff | Isolated power | a hitter's ability to hit for extra bases, calculated by subtracting batting average from slugging percentage |
| RC_diff | Runs created | an attempt to measure how many runs a player has contributed to their team |
| diff_streak | Streak | It's any consecutive number of victories by a single team or player. |
| p_plateAppearance_diff | plateAppearance | Same as before, but here refer to pitching team |
| p_atBat_diff |atBat | Same as before, but here refer to pitching team | 
| p_Hit_diff | Hit | Same as before, but here refer to pitching team |
| p_Strikeout_diff | Strikeout | Same as before, but here refer to pitching team |
| p_HBP_diff | Hit_By_Pitch | Same as before, but here refer to pitching team |
| p_Double_Play_diff | Double_Play | Same as before, but here refer to pitching team |
| p_Triple_Play_diff | Triple_Play | Same as before, but here refer to pitching team |
| p_bull_diff | bullpenWalk|  |	 
| p_Fly_Out_diff | Fly_Out | A fly out is the term given to when an outfielder on the defensive team catches a ball on the fly before it hits the ground or fence, causing the hitter to be put out. |
| p_Field_Error_diff | Field_Error | A fielder is given an error if, in the judgment of the official scorer, he fails to convert an out on a play that an average fielder should have made. |
| p_Pop_Out_diff | Pop_Out | ball that is hit high in the air, but not far, and is caught while on a fly. |
| p_Line_Out_diff | Line_Out | a type of play in baseball when a player catches a line drive. |
| p_Walk_diff | Walk | Same as before, but here refer to pitching team |
| p_pitchesThrown_diff | pitchesThrown | the number of pitches thrown by a pitcher in a game. |
| p_day_diff | avg_DaysSinceLastPitch | the average days since last pitch |
| p_WHIP_diff | Walks plus hits per inning pitched | a sabermetric measurement of the number of baserunners a pitcher has allowed per inning pitched. |

Please refer to [baseball statistic](https://en.wikipedia.org/wiki/Baseball_statistics) for more detailed explanation
