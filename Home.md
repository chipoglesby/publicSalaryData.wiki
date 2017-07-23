## How to contribute:

If you would like to contribute, feel free to fork this project and take a look at [states.md](https://github.com/chipoglesby/publicSalaryData/blob/master/states.md) to see what states need to be found and documented.

You can start by adding the following fields:

1. State: The name of the state
1. Link: A link in markdown format. It should follow this format `[domain name](url link)`
1. Government: Is the website a government website? `true` or `false`
1. Year Updated: The last year the dataset was updated
1. Exportable: Is there a file that can be exported: `true` or `false`
1. Type: The type of the file that can be exported:   `NA` (if not applicable), `csv`, `pdf`, `json`, etc 
1. Complete: Is the dataset complete? `true`, `false`, `unknown`
1. Socrata: Is the data hosted in a Socrata database? `true` or `false`

## Proposed steps:

Here are the proposed steps for how this project should flow. If you want to contribute at any point, feel free to jump in.

1. Collect links for all states
2. Collect data in a repeatable process for collection and parsing
3. E.T.L data: clean, normalize, standardize columns
4. Exploratory Data Analysis of data
5. Visualize and publish