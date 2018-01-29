[![DOI Badge](https://zenodo.org/badge/69420249.svg)](http://doi.org/10.5281/zenodo.888171)

The instance of flusight deployed at
[http://reichlab.io/flusight](http://reichlab.io/flusight) displays live flu
predictions for U.S.A. from [Reich Lab](http://reichlab.io) at UMass Amherst.
The predictions are based on live data provided per week by [Centers for Disease
Control and Prevention](https://www.cdc.gov/flu/weekly/index.htm) in form of
[weighted ILI (wili%)](https://www.cdc.gov/flu/weekly/overview.htm). Other
efforts for predicting the season's flu trend can be seen at Epidemic Prediction
Initiative's
[website](https://predict.phiresearchlab.org/post/57f3f440123b0f563ece2576), the
[DELPHI group's forecast visualization
site](http://delphi.midas.cs.cmu.edu/forecast/), and the [Columbia Prediction of
Infectious Disease site](http://cpid.iri.columbia.edu/).

Recommended Citation: 

Tushar A, Reich NG, Ray EL. flusight: Influenza Forecasts Visualizer
(v2.0). 2017. DOI [10.5281/zenodo.888171](http://doi.org/10.5281/zenodo.888171).

## Visualization

Flusight displays interactive visualization of prediction models along with the
confidence intervals along appropriate axis (can be changed in the legend
control panel). The predictions are made weekly and each model predicts the
following targets for each region (described
[here](https://www.hhs.gov/ash/about-ash/regional-offices/)):

1. 4 weeks ahead values of weighted ILI % (wili).
2. Season onset week. _The first week in the range which reaches or exceeds the
   baseline value for three consecutive weeks_
3. Peak week. _Weak with the highest value of wili for this season_
4. Peak wili%. _The peak value for wili in this season_

More details about these targets can be found
[here](https://predict.phiresearchlab.org/post/57f3f440123b0f563ece2576).

Additionally, flusight also displays historical data for reference. While
updating, the actual flu data gets backfilled and changes the series . This can
be seen below, where the actual data (light green) is lower than the data
observed when predictions were made (dark green).

![](http://i.imgur.com/GbHZX4A.png)

## Model Evaluation

Basic information about models' mean performance in the current season is
displayed in the stats panel in top right side of charts.

![](http://i.imgur.com/14lPxcl.png)

Models are evaluated from the first prediction to the latest prediction provided
using mean log score and mean absolute error as mentioned in the FluSight
2016-17
[guidelines](https://predict.phiresearchlab.org/post/57f3f440123b0f563ece2576).
Exact details of various scoring metrics used is in the [[Scoring]] page.
