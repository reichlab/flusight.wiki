Developing flusight involves two main steps:

1. [Backend parsing](#backend-parsing)

  Collecting real time data and parsing CSV submission files to generate a
  single data asset (`./src/assets/data.json`) for visualization.

2. [Visualization](#visualization)

  Actually visualizing the data from `./src/assets/data.json`.

Here is a quick rundown of directory structure, read on to know more:

- `./build` and `./config` contains [webpack](https://webpack.github.io/) and
  related development configuration.
- `./data` contains submission files to be used by the backend parsing step.
- `./scripts` has backend node scripts.
- `./src` contains the main visualization code.
- `./test` contains tests.

## Backend parsing

The aim of this step is to generate a `data.json` file in `./src/assets/`. This
is done via helper scripts present in `./scripts`. This step can be skipped if
you are creating `data.json` on your own, in which case you should validate your
file with [json-schema](http://json-schema.org/) available at
`./schema/schema.json` (`yarn run test` covers this validation). The invokable
scripts for this step are:

- `yarn run get-baseline`

  Collects CDC baseline data for seasons. Stores the file in
  `./scripts/assets/wILI_Baseline.csv`. Needs to run annually, essentially (or
  in the case when the file is missing).

- `yarn run get-history`

  Downloads historical data for seasons before year 2015 and saves it to
  `./scripts/assets/history.json`. Needs to run only when the file is missing.

- `yarn run generate-schema`

  Generates scheme file for the present data.json using
  [json-schema-generator](https://www.npmjs.com/package/json-schema-generator).
  *Using this enforces the schema which might not be what the visualizer
  expects. This is for quick bootstrapping only.*

- `yarn run parse`

  Reads CSV files and collects actual data from
  [delpi-epidata](https://github.com/cmu-delphi/delphi-epidata) API. Merges
  every other static information, calculates stats and generates `data.json`.

- `yarn run test`

  Runs tests for this step.

## Visualization
The main application is written using [Vue.js](https://vuejs.org/) +
[Vuex](https://vuex.vuejs.org/en/). More specifically, it uses vue `v1` and vuex
`v2` as of now and will most probably be ported to Vue `v2`.
[Bulma](http://bulma.io/) is used as the CSS framework. Visualizations use
[D3](https://d3js.org/) and [datamaps](https://datamaps.github.io/). Check the
version of packages in `./package.json` for getting the exact package
documentation.

event-based code using D3. Current directory structure in `./src` is described
The application, right now, is a mix of reactive Vue style code and imperative
below:

- `./src/assets`

  Static assets.

- `./src/components`

  Vue components.

- `./src/store`

  Vuex store.

- `./src/modules`

  Imperative plotting components and helper modules. *Will be eventually ported
  to reactive style components*.

Running `yarn run dev` will open the app locally with hot reload at
[localhost:8080](http://localhost:8080). Use `yarn run build` for minified
production build.
