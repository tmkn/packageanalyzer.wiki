# Introduction
The `reports` command enables you to customize and extend the behavior of the package analyzer.
In fact all provided commands of the CLI are `Reports` themselves, just that they are hardcoded to just do exactly this 1 thing.

So you can either use it to write completely new logic or reuse existing commands or mix and match.

The JavaScript file that the `reports` command expects must look like this:
```javascript
module.exports = {
    reports: [] //array of reports that you want to have run
}
```
# Analyze a package and print its dependency tree
For the sake of this tutorial we want to run the `analyze` command and `tree` command in 1 go:
```
pkga analyze --package react
pkga tree --package react
```
```javascript
//customReports.js

const { AnalyzeReport, TreeReport } = require("@tmkn/packageanalyzer"); //import built in reports

//configure analyze report
const analyzeReport = new AnalyzeReport({
    package: [`react`], //defaults to latest otherwise use [`name`, `version`]
    type: `dependencies`, //or `devDependencies`
    full: false, //only want a basic summary
});

//configure tree report
const treeReport = new TreeReport({
    package: [`react`],
    type: `dependencies`,
});

module.exports = {
    reports: [analyzeReport, treeReport],
};

```
Then when you run:
```
pkga report --config ./customReport.js
```
It will print a summary of the package as well as its dependency tree

# Custom Logic
todo