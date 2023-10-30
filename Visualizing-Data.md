This markdown was exported from [Data-Forge Notebook](http://www.data-forge-notebook.com)

[Click here to see the HTML version of this notebook](https://data-forge-notebook.github.io/visualization-examples/).

# Examples of visualization

There's many ways to visualize your data in Data-Forge Notebook, lets look at a few here.
## Plain ole' console logging

Use `console.log` to output whatever you want:

```javascript
const data = "Whatever you want to log!";
console.log(data);
```
```
Whatever you want to log!

```
## JavaScript array

We can use the `display` function for formatted data visualization. 

We can use it to visualize JavaScript arrays:


```javascript
const data = [1, 2, 3, 4];
display(data);
```

![Data](images/visualizing-data/cell_5_output_1.png)

## JavaScript object

We can also use the `display` function to visualize JavaScript objects:


```javascript
const data = { A: 1, B: "hello" };
display(data);
```

![Data](images/visualizing-data/cell_7_output_1.png)

## JavaScript object as table

We can use `display.table` to visualize a JavaScript object as tabular data:


```javascript
const data = { A: 1, B: "hello" };
display.table(data);
```

| Property | Value |
| -------- | ----- |
| A        | 1     |
| B        | hello |

## JavaScript array as table

We can also use `display.table` to visualize a JavaScript array as tabular data.


```javascript
const data = [{ A: 1, B: "Hello" }, { A: 2, B: "Computer!" }];
display.table(data);
```

| __index__ | A   | B         |
| --------- | --- | --------- |
| 0         | 1   | Hello     |
| 1         | 2   | Computer! |

## JSON data

Use `display.json` to render textual JSON data without having to parse it.


```javascript
const data = '[ { "A": 1, "B": "Hello" }, { "A": 2, "B": "Computer!" } ]';
display.json(data);
```

![Data](images/visualizing-data/cell_13_output_1.png)

## HTML!

Then there's `display.html` that we can use to render formatted HTML:


```javascript
const data = "<h1>This is HTML</h1>";
display.html(data);
```

<h1>This is HTML</h1>

## Markdown!

Use `display.markdown` to render formatted markdown to cell output.


```javascript
const data = "## Markdown baby ;)\nSome great markdown right here.";
display.markdown(data);
```

---
## Markdown baby ;)
Some great markdown right here.

## Preformatted text

Use `display.text` to print pre-formatted text to cell output.


```javascript
const someText = "Hello!\nThis is some preformatted text with newlines baked in :)";
display.text(someText);
```

```
Hello!
This is some preformatted text with newlines baked in :)
```

## Preview data from CSV file

Use the [datakit](https://www.npmjs.com/package/datakit) library to read CSV and preview with the `display.table` function.


```javascript
const datakit = require('datakit');
const data = await datakit.readCsv("./example.csv");
display.table(data.slice(0, 5));
```

| __index__ | Name | Sex | Age | Height (in) | Weight (lbs) |
| --------- | ---- | --- | --- | ----------- | ------------ |
| 0         | Alex | M   | 41  | 74          | 170          |
| 1         | Bert | M   | 42  | 68          | 166          |
| 2         | Carl | M   | 32  | 70          | 155          |
| 3         | Dave | M   | 39  | 72          | 167          |
| 4         | Elly | F   | 30  | 66          | 124          |

## Preview data from JSON file

Use the [datakit](https://www.npmjs.com/package/datakit) library to read JSON and preview with the `display.table` function.


```javascript
const datakit = require('datakit');
const data = await datakit.readJson("./example.json");
display.table(data.slice(0, 3));
```

| __index__ | Name | Sex | Age | Height (in) | Weight (lbs) |
| --------- | ---- | --- | --- | ----------- | ------------ |
| 0         | Alex | M   | 41  | 74          | 170          |
| 1         | Bert | M   | 42  | 68          | 166          |
| 2         | Carl | M   | 32  | 70          | 155          |

## Charts: Plot any ole JavaScript data!

Easily create charts from JavaScript data using the function `display.plot`.

### Plot arrays of numbers


```javascript
const data = [50, 20, 10, 40, 15, 25];
display.plot(data);
```

![Chart](images/visualizing-data/cell_25_output_1.png)

### Plot arrays of JavaScript objects


```javascript
const data = [{ D1: 50, D2: 30 }, { D1: 20, D2: 200 }, { D1: 10, D2: 100 }, { D1: 40, D2: 400 }];
display.plot(data);
```
![Chart](images/visualizing-data/cell_27_output_1.png)
## Plot by column!

```javascript
const data = {
    D1: [30, 10, 50, 15],
    D2: [300, 20, 10, 150],
};
display.plot(data);
```

![Chart](images\cell_29_output_1.png)

## Load and plot CSV and JSON data!

Easily load and plot CSV and JSON data with help of [datakit](https://www.npmjs.com/package/daki) on npm.


```javascript
const datakit = require('datakit');
const data = await datakit.readCsv("./example.csv");
display.plot(data);
```

![Chart](images/visualizing-data/cell_31_output_1.png)


```javascript
const datakit = require('datakit');
const data = await datakit.readJson("./example.json");
display.plot(data);
```

![Chart](images/visualizing-data/cell_32_output_1.png)

## Visualize geographic data

Use the `display.geo` function to plot geographic coordinates and GeoJSON!


```javascript
display.geo({
    location: [51.505, -0.10],
    zoom: 13,
    markers: [
        [51.505, -0.10],
        [51.5, -0.09],
        [51.51, -0.08]
    ],
});
```

![geo](images/visualizing-data/cell_34_output_1.png)

## More coming soon!

More visualization are coming in future editions of Data-Forge Notebook, for example:

- Images
- Node.js buffers
- Vectors, matrices and maths formulas
- Colors

[Email](mailto:support@data-forge-notebook.com) and let me know what else could be added!



This markdown was exported from [Data-Forge Notebook](http://www.data-forge-notebook.com)