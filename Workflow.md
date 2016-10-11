# Workflow and Usage Instructions

> Many of the specifications listed here are not implemented and are *just* planned as of now so can change as the development proceeds.

Flusight is a static flu prediction visualizer that works by using submission files for *[link the competition here]*. Once built, the initial application will take submission files arranged in the directory `./data` as *season* → *model* → *epidemic week*. Submission files in old (wide) format should be kept at the same place as newer ones but with a trailing '.old' to the file names. These will be converted to newer format automatically. Here is a sample structure for `./data`:

```
.
|-- 2014-2015
|   |-- model-a
|   |   |-- 201441.csv.old
|   |   |-- 201444.csv
|   |   `-- 201445.csv
|   |-- model-b
|   |   |-- 201440.csv
|   |   `-- 201441.csv
|   `-- model-c
|       |-- 201440.csv
|       `-- 201441.csv
`-- 2015-2016
    |-- model-a
    |   |-- 201501.csv
    |   `-- 201502.csv
    |-- model-b
    |   |-- 201501.csv
    |   `-- 201502.csv
    `-- model-c
        |-- 201501.csv
        `-- 201502.csv
```

Running `npm run parse` (see the project's [README](https://github.com/reichlab/flusight/blob/master/README.md)) will parse visualization data from these files along with the actual flu data using the [delphi-epidata](https://github.com/undefx/delphi-epidata) API to make a final json file in `./src/assets`. This will be used by the application for charting.

Tentative schema for the final json object built is present [here](https://github.com/reichlab/flusight/blob/master/src/assets/schema.json). A sample file is [here](https://github.com/reichlab/flusight/blob/master/src/assets/data.json).