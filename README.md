# Happy Feet — Does Scoring Streakiness Exist in Football?

## Question
Basketball has the "hot hand" — the idea that a player who has 
just scored is more likely to score again. Does football have a 
version of this — call it "happy feet" — where one goal makes the 
next one more likely?

## Hypothesis
Before collecting any data, I predicted the effect would be weaker 
or absent in football compared to basketball, because goals are a 
much rarer event (~15% conversion vs basketball's ~45-50%), leaving 
far less signal to detect streakiness against.

## Data
Understat shot-level data, 11 EPL seasons (2014-2024), 32 high-volume 
forwards (minimum 30 shots in at least 6 qualifying seasons).
18,987 shots pulled · 18,189 after season filtering · 11,320 used in 
final regression (after removing each player's first shot per match, 
which has no prior shot to compare to).

## Methodology
Adapted directly from basketball hot hand research methodology:

1. Calculated each player's career shooting average (average_hit)
2. Calculated prediction error: how much each shot's outcome 
   deviated from the player's own average (error)
3. Created a lag variable: the previous shot's error within the 
   same match (lagerror)
4. Regressed error ~ lagerror — does the previous shot's deviation 
   predict this shot's deviation?
5. Added controls for shot situation (open play, penalty, corner, 
   set piece) and shot type (foot, head)
6. Ran the same regression separately for each of the 32 players
7. Applied a Bonferroni correction to account for running 32 
   separate hypothesis tests

## Key Findings
- No pooled "happy feet" effect: lagerror coefficient = 0.0107, 
  p = 0.276 (not significant)
- Adding situation and shot type controls increased R² from 0.000 
  to 0.063, but lagerror remained non-significant (p = 0.393) — 
  confirming the model is sensitive enough to detect real effects, 
  and still finds nothing for streakiness specifically
- At individual player level, 2 of 32 players showed p < 0.05 
  (Son Heung-Min, Roberto Firmino) — close to the ~1.6 false 
  positives expected by chance alone when running 32 tests
- After Bonferroni correction (adjusted threshold = 0.0016), only 
  Roberto Firmino's result survived (p = 0.000105)

## Conclusion
No evidence of a generalisable "happy feet" effect in EPL shooting 
across 11 seasons and over 11,000 shots. The single significant 
individual result, after correcting for multiple comparisons, is 
consistent with the broader academic literature on hot hand effects 
— where they exist at all, they are rare and do not generalise 
across players. The original hypothesis — that football's low 
scoring frequency would make any streakiness effect harder to 
detect than in basketball — held up under proper statistical testing.

## A Note on Data Quality
During this project I identified and fixed a bug where the `minute` 
column was stored as text rather than a number, causing incorrect 
sort order (e.g. '10' sorting before '2') and breaking the lag 
variable. This was caught by manually inspecting individual player 
match logs before trusting the regression output — a reminder that 
checking intermediate steps matters as much as the final model.

## Tools Used
Python · Pandas · NumPy · Statsmodels · Understat API (understatapi)
Jupyter Notebook

## Author
Rafiz Rayhan
linkedin.com/in/rafiz-rayhan
github.com/rafizrayhan
