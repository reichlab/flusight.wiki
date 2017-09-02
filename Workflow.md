Flusight is a static flu prediction visualizer that works by using submission files for CDC FluSight Challenge. The application takes submission files arranged in the directory `./data` as *season* → *model* → *epidemic week* files.

> Submission files in old (wide) format should have an additional trailing '.wide' extension to the file names. These will be converted to newer format automatically.

Additionally each *model* directory should have a `meta.yaml` file with details about the submission. The yaml should contain the following fields.

```yaml
name: 'Name of the model'
description: 'Short description'
url: 'Team url'
```

The model `id` used for legend and tooltip display is taken from the directory name itself. A sample metadata file `./data/2015-2016/sent/meta.yaml` (`sent` is its display id) could be like this:

```yaml
title: 'Sentinel Model'
description: 'Baseline model from University of Cybertron'
url: 'http://tfwiki.net/wiki/Cybertron_(planet)'
```

Here is a sample structure for `./data`:

```
.
|-- 2014-2015
|   |-- model-a
|   |   |-- 201441.csv
|   |   |-- 201444.csv
|   |   |-- 201501.csv
|   |   `-- meta.yaml
|   |-- model-b
|   |   |-- 201440.csv
|   |   |-- 201441.csv
|   |   `-- meta.yaml
|   `-- model-c
|       |-- 201440.csv
|       |-- 201441.csv
|       `-- meta.yaml
`-- 2015-2016
    |-- model-a
    |   |-- 201501.csv
    |   |-- 201502.csv
    |   `-- meta.yaml
    |-- model-b
    |   |-- 201501.csv
    |   |-- 201502.csv
    |   `-- meta.yaml
    `-- model-c
        |-- 201501.csv
        |-- 201502.csv
        `-- meta.yaml
```

Running `yarn run parse` (see the project's
[README](https://github.com/reichlab/flusight/blob/master/README.md)) will parse
visualization data from these files along with the actual flu data using the
[delphi-epidata](https://github.com/cmu-delphi/delphi-epidata) API to make a
final json file (`data.json`) in `./src/assets`. This will be used by the
application for charting. Some other metadata is also injected in `data.json`
from `./config.yaml`. Follow this by `yarn run test` and `yarn run build` to
generate the static website in `./dist`

In case you are going to develop your own data ingestion backend for generating
`data.json`, look over the schema file `./schema/schema.json`. Also see the
development wiki [here](https://github.com/reichlab/flusight/wiki/Development).
