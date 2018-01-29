flusight's development involves two main pieces:

1. [Backend scripts](#backend-scripts)

   Scripts for collecting real time data and parsing CSV submission files to
   generate data files for visualization. These data files become part of the
   static web application.

2. [Visualization code](#visualization)

   The actual application code visualizing the data assets generated in previous
   step.

## Backend scripts

The aim of these script is to read in CSVs from `./data/` and generate json data
files in `./src/assets/data`. This is done via helper scripts present in
`./scripts`. This step can be skipped if you are creating these data files on
your own, in which case you need to generate the files listed
[here](Workflow#parse-data). Most of the heavy lifting is here is done using the
package [flusight-csv-tools](https://github.com/reichlab/flusight-csv-tools)
which provides functions to read,verify and evaluate CDC style CSVs.

The main script which weaves everything together is `./scripts/parse.js` which
is invoked via `yarn run parse`.

## Visualization

The main application code lies in `./src` and is written using
[Vue.js](https://vuejs.org/) + [Vuex](https://vuex.vuejs.org/en/). More
specifically, it uses vue `v1` and vuex `v2`. [Bulma](http://bulma.io/) is used
as the CSS framework. Visualizations use [D3](https://d3js.org/) and
[datamaps](https://datamaps.github.io/).

Except the interactive map, all other visualization code is moved to a separate
package, [d3-foresight](https://github.com/reichlab/d3-foresight). The role of
the main vue application is to request data generated from the backend scripts
and convert them to a generic time series data format as expected by
d3-foresight.
