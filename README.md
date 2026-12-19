# Strike Percentage Calculator

In baseball and softball, strike percentage shows how often a pitcher throws strikes rather than balls. A pitcher who throws 65 strikes in 95 total pitches has a strike percentage of 68.42%, with the other 30 pitches recorded as balls. Coaches use the figure to judge command, efficiency and whether a pitcher is working ahead in the count. This repository explains the calculation and includes a simple calculator built with HTML, CSS and JavaScript. For a quick check during a game or training session, use this [strike percentage calculator](https://percentagedecreasecalculator.com/strike-percentage-calculator/) by entering total strikes and total pitches.

## What is strike percentage?

Strike percentage is the share of all pitches that are strikes. Depending on the scoring method, strikes can include called strikes, swinging strikes and foul balls, because each is recorded as a strike in the pitch count. The statistic helps pitchers, catchers and coaches see whether the pitcher is challenging hitters or falling behind. A higher percentage often means fewer free bases and shorter at-bats, but it should be read with care. Throwing predictable strikes over the middle of the plate may produce hard contact, while a pitcher working carefully on the edges may accept more balls. Context such as level, opponent, pitch type and game situation matters.

## Strike percentage formula

The formula is:

**Strike percentage = total strikes / total pitches x 100**

Count every strike, count every pitch thrown, divide strikes by total pitches, and multiply by 100. Balls can be found by subtracting strikes from total pitches:

**Balls = total pitches - total strikes**

Make sure the strike count and pitch count cover the same outing, inning or period. Do not add warm-up pitches unless your team deliberately tracks them separately. If a pitch is recorded as a ball in play, scoring conventions may treat the pitch according to the count before contact; be consistent when comparing outings.

## Worked examples

### Example 1: 65 strikes from 95 pitches

Divide 65 by 95 to get 0.684210..., then multiply by 100. The strike percentage is **68.42%**. Balls equal 95 - 65 = **30 balls**, which is 31.58% of the pitches.

### Example 2: 42 strikes from 70 pitches

Calculate 42 / 70 = 0.60. The strike percentage is **60.00%**, and the pitcher threw 28 balls.

### Example 3: 88 strikes from 121 pitches

Here, 88 / 121 = 0.727272..., giving **72.73%** strikes. The remaining 33 pitches were balls. A percentage at this level shows strong strike-throwing over a substantial workload, although pitch quality still needs separate judgement.

## How to use the calculator

Open `index.html` in a browser. Enter the total number of strikes in the first field and the total number of pitches in the second field. Select calculate and the page shows the strike percentage together with the number of balls. Check that strikes do not exceed total pitches; if they do, one of the counts is wrong or the figures cover different periods. For training, record each bullpen session separately so trends are visible. For games, a single total is useful, but inning-by-inning figures can reveal fatigue or a loss of command late in an outing.

## Common mistakes

The most common mistake is dividing strikes by balls instead of by total pitches. That produces a ratio, not a percentage of pitches. Another error is leaving foul balls out of the strike count even though they were strikes in the count. Teams may define tracked strikes differently for drills, so state the definition. Do not confuse strike percentage with strikeout percentage: the first concerns pitches, while the second concerns batters faced or plate appearances. Small samples also mislead. Throwing eight strikes from ten pitches is 80%, but it proves far less than maintaining a similar rate over one hundred pitches. Finally, chasing a percentage by throwing hittable pitches can harm results.

## Frequently asked questions

### How do I calculate a pitcher's strike percentage?

Divide total strikes by total pitches and multiply by 100. For example, 65 / 95 x 100 = 68.42%.

### How many balls did the pitcher throw?

Subtract strikes from total pitches. In the example, 95 - 65 = 30 balls.

### What is a good strike percentage?

Targets vary by age, level and role. Many coaches look for roughly six strikes in every ten pitches or better, while also judging location, movement and contact quality.

### Do foul balls count as strikes?

For pitch-count purposes, a foul ball is generally recorded as a strike, except that it cannot by itself produce a strikeout in most situations. Follow your league's scoring guidance.

### Is strike percentage the same as first-pitch strike percentage?

No. Strike percentage covers all pitches. First-pitch strike percentage looks only at the first pitch to each batter and measures how often the pitcher starts ahead.

## About this project

This small, dependency-free project demonstrates accessible form labels, basic validation and sports percentage arithmetic in plain JavaScript. It can be opened offline and adapted for baseball or softball training logs.
