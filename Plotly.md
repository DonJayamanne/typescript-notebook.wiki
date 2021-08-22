<img align="right" width="548" alt="Plotly" src="https://user-images.githubusercontent.com/1948812/130344752-8c8432c1-17b9-4ad7-a147-0190443941bb.png">

See here (https://plotly.com/javascript/) for more information about [Plotly](https://plotly.com/javascript/)

* [Features](https://github.com/DonJayamanne/typescript-notebook/wiki/Plotly#features)
* [node.js](https://github.com/DonJayamanne/typescript-notebook/wiki/Plotly#node.js)
* [Notes](https://github.com/DonJayamanne/typescript-notebook/wiki/Plotly#notes)
* [API](https://github.com/DonJayamanne/typescript-notebook/wiki/Plotly#api)
* [Samples](https://github.com/DonJayamanne/typescript-notebook/wiki/Plotly#samples)


# Features
* Ability to render plots (from within node.js)
* Ability to render plots and get a base64 encoded string of the image  (you no longer need to manually render a plot to get the base64 encoded version)
* Ability to render plots and save it to a file (you no longer need to manully render a plot to save it).

# node.js
* You can try plotly from within a node.js environment and get the exact same output you'd get when using Plotly in a browser.
* Currently Plotly requires an internet connection to inject the plotly script into the output renderer.
* To render plots using plotly merely import `plotly` from `node-kernel` using any of the following import styles:
```javascript
const { Plotly } = require('node-kernel');
import { Plotly } from 'node-kernel';
```

## Notes:
* installation of the package `node-kernel` is only recommended if you need code completion for Plotly.
* This package is build into the notebook kernel (hence does not need to be installed)

## API:
```javascript
/**
 * Renders a plotly plot.
 * See detailed documentation here https://plotly.com/javascript/plotlyjs-function-reference/#plotlynewplot
 */
export function newPlot(
    root: plotly.Root,
    data: plotly.Data[],
    layout?: Partial<plotly.Layout>,
    config?: Partial<plotly.Config>
): Promise<void>;
/**
 * Returns a base64 encoded string representation of the generated plot.
 * @param {plotly.Data[]} data See detailed documentation here https://plotly.com/javascript/plotlyjs-function-reference/#plotlynewplot
 * @param {plotly.Layout} layout See detailed documentation here https://plotly.com/javascript/plotlyjs-function-reference/#plotlynewplot
 * @param {('png' | 'svg' | 'jpeg')} [format] Defaults to 'png' if not specified.
 */
export function toBase64(
    data: plotly.Data[],
    layout: plotly.Layout,
    format?: 'png' | 'svg' | 'jpeg'
): Promise<string>;
/**
 * Saves the generated plot into a file.
 * Return the path to the file name (if a file path is not provided a temporary image file is created and returned).
 * @param {plotly.Data[]} data See detailed documentation here https://plotly.com/javascript/plotlyjs-function-reference/#plotlynewplot
 * @param {plotly.Layout} layout See detailed documentation here https://plotly.com/javascript/plotlyjs-function-reference/#plotlynewplot
 * @param {('png' | 'svg' | 'jpeg')} [format] Defaults to 'png' if not specified.
 * @param {string} [file] Destination file path for the image to be downloaded.
 * If not specified, the image is downloaded into a temporary file and that path is returned.
 * @return {*}  {Promise<string>}
 */
export function toFile(
    data: plotly.Data[],
    layout: plotly.Layout,
    format?: 'png' | 'svg' | 'jpeg',
    file?: string
): Promise<string>;
```

## Samples

#### 1. Generating a simple plot
```javascript
const { Plotly } = require('node-kernel');
var data = [{
    values: [19, 26, 55],
    labels: ['Residential', 'Non-Residential', 'Utility'],
    type: 'pie'
}];

var layout = {
    height: 400,
    width: 500
};

Plotly.newPlot('myDiv', data, layout);
```

#### 2. Generating a base64 string of the image
```javascript
const { Plotly } = require('node-kernel');
var data = [{
    values: [19, 26, 55],
    labels: ['Residential', 'Non-Residential', 'Utility'],
    type: 'pie'
}];

var layout = {
    height: 400,
    width: 500
};

const outputBase64 = Plotly.toBase64(data, layout);
console.log(outputBase64);
```
**Note**, the image will be displayed, but you can switch the mime type and view the `base64` version as follows:
![seebase64](https://user-images.githubusercontent.com/1948812/130344324-fb62fb6d-0b90-41d4-8351-688fcf3b5e63.gif)


#### 3. Generating a plot to a file
```javascript
const { Plotly } = require('node-kernel');
var data = [{
    values: [19, 26, 55],
    labels: ['Residential', 'Non-Residential', 'Utility'],
    type: 'pie'
}];

var layout = {
    height: 400,
    width: 500
};

const outputFileName = Plotly.toFile(data, layout);
console.log(outputFileName);
```

