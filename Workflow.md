# Workflow and Usage Instructions

> Many of the specifications listed here are not implemented and are *just* planned as of now so can change as the development proceeds.

Flusight is a static flu prediction visualizer that works by using submission files for *[link the competition here]*. Once built, the initial application will take submission files arranged in the directory `./data` according to the model/team. Here is a sample structure:

```
.
|-- season-one
|   |-- model-a
|   |   |-- abc-yyyy-mm-dd.csv
|   |   `-- xyz-yyyy-mm-dd.csv
|   |-- model-b
|   |   |-- abc-yyyy-mm-dd.csv
|   |   `-- xyz-yyyy-mm-dd.csv
|   `-- model-c
|       |-- abc-yyyy-mm-dd.csv
|       `-- xyz-yyyy-mm-dd.csv
`-- season-two
    |-- model-a
    |   |-- abc-yyyy-mm-dd.csv
    |   `-- xyz-yyyy-mm-dd.csv
    |-- model-b
    |   |-- abc-yyyy-mm-dd.csv
    |   `-- xyz-yyyy-mm-dd.csv
    `-- model-c
        |-- abc-yyyy-mm-dd.csv
        `-- xyz-yyyy-mm-dd.csv
```

> **Old submission notes**: There are scripts for converting old submission files to new ones in `./scripts`. The preprocessing steps will be eventually automated in the `npm run parse` step of deployment.

Running `npm run parse` (see the project's [README](https://github.com/reichlab/flusight/blob/master/README.md)) will parse visualization data from these files along with the actual flu data using the [delphi-epidata](https://github.com/undefx/delphi-epidata) API to make a final json file in `./src/assets`. This will be used by the application for charting.

A tentative schema for the final json object built is present [here](https://github.com/reichlab/flusight/blob/master/data/schema.json).