Developing flusight involves two main steps:

1. [Backend parsing](#backend-parsing)

  Collecting real time data and parsing CSV submission files to generate data
  files for visualization. These data files become part of the static web
  application.

2. [Visualization](#visualization)

  The actual application visualizing the data assets generated in previous step.

Here is a quick rundown of directory structure, read on to know more:

- `./build` and `./config` contains [webpack](https://webpack.github.io/) and
  related development configuration.
- `./data` contains submission files to be used by the backend parsing step.
- `./scripts` has backend node scripts for generating data files to be used by
  the applications.
- `./src` contains the main application code.
- `./test` contains tests.
- `./dist` contains the built application after running `yarn run build`.

## Backend parsing

The aim of this step is to generate data files in `./src/assets/data`. This is
done via helper scripts present in `./scripts`. This step can be skipped if you
are creating these data files on your own, in which case you should check if the
files are alright by running the test `yarn run test`. Following sub steps are
involved in this step.

- `yarn run get-baseline`

  Collects CDC baseline data for seasons. Stores the file in
  `./scripts/assets/wILI_Baseline.csv`. Needs to run annually, after updates to
  the baseline information (or in the case when the file is missing). Flusight
  repository already has this *collected* file covering season up to 2016-2017.

- `yarn run get-history`

  Downloads historical data for seasons before year 2015 (this year is selected
  based on the current deployments) and saves it to
  `./scripts/assets/history.json`. Needs to run only when the file is missing.
  Flusight repository already has this *collected* file.

- `yarn run get-actual`

  Downloads actual data (with lags) for the working seasons (the seasons for
  which CSV files are kept in the `./data` directory) using
  [delpi-epidata](https://github.com/cmu-delphi/delphi-epidata) API and keep the
  data files for each season as `./scripts/assets/xxxx-xxxx-actual.json`.

- `yarn run parse`

  This steps reads the CSVs from `./data`, finds the appropriate information
  needed for visualization (for time series and distribution charts) and writes
  the output for each season in separate files as
  `./src/assets/data/season-xxxx-xxxx.json`. It also write a `metadata.json` and
  `history.json` to the same directory (`./src/assets/data`). The latest season
  file is named `season-latest.json` and is bundled with the application so that
  it loads directly. Every other season data is loaded on demand.

- `yarn run separate-distribution-data`

  `Not Implemented`. This step is planned to separate the distribution data from
  the season data files in separate files so that loading of season data gets
  faster. Once tested and done, this would be merged with `parse` script.

- `yarn run test`

  Runs tests to check if the data files are okay.

## Visualization

The main application is written using [Vue.js](https://vuejs.org/) +
[Vuex](https://vuex.vuejs.org/en/). More specifically, it uses vue `v1` and vuex
`v2`. [Bulma](http://bulma.io/) is used as the CSS framework. Visualizations use
[D3](https://d3js.org/) and [datamaps](https://datamaps.github.io/). Check the
version of packages in `./package.json` for getting the exact package
documentation.

Except the interactive map, all other visualization code is moved to a separate
package, [d3-foresight](https://github.com/reichlab/d3-foresight). The
directory structure for the main application is explained below:

- `./src/assets`

  Static assets.

- `./src/components`

  Vue components.

- `./src/store`

  Vuex store.

- `./src/modules`

  Imperative plotting components and helper modules.

Running `yarn run dev` will open the app locally with hot reload at
[localhost:8810](http://localhost:8810). Use `yarn run build` for minified
production build.
