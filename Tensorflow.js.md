[TensorFlow.js](https://www.tensorflow.org/js/demos) is a JavaScript Library for training and deploying machine learning models in the browser and in Node.js.


* [Features](https://github.com/DonJayamanne/typescript-notebook/wiki/Tensorflow.js#features)
* [Notes](https://github.com/DonJayamanne/typescript-notebook/wiki/Tensorflow.js#notes)
* [Samples](https://github.com/DonJayamanne/typescript-notebook/wiki/Tensorflow.js#samples)

# Features
* Render plots/tables using the [tfjs-vis](https://www.npmjs.com/package/@tensorflow/tfjs-vis) API (from within node.js)

## Notes:
* Not all of the [tfjs-vis](https://www.npmjs.com/package/@tensorflow/tfjs-vis) is supported.
    * E.g. embedding images into the [tfjs-vis Visor](https://www.npmjs.com/package/@tensorflow/tfjs-vis) is not yet supported.
* Please file issues for missing/broken features.

## Samples
#### 1. Try the sample notebook and view visualizations in the notebook
* Please download this notebook to get started. Notice how the plots and model summary is displayed in the notebook (this is something that currently works only when using Tensorflow.js in the browser).

https://github.com/DonJayamanne/typescript-notebook/blob/main/resources/docs/tensorflow/sample.nnb

![Scatter Plot](https://raw.githubusercontent.com/DonJayamanne/typescript-notebook/main/resources/docs/tensorflow/scatterPlot.png)
![Model Summary](https://raw.githubusercontent.com/DonJayamanne/typescript-notebook/main/resources/docs/tensorflow/modelSummary.png)
![Scatter Plot2](https://raw.githubusercontent.com/DonJayamanne/typescript-notebook/main/resources/docs/tensorflow/scatterPlot2.png)

#### 2. Train a model in Tensorflow.js and view the [Tensorboard](https://www.tensorflow.org/tensorboard) in VS Code
1. Train a model and generate data using the sample provided [here](https://js.tensorflow.org/api_node/1.0.2/#node.tensorBoard)
2. Create two cell as follows
```javascript
import * as tf from '@tensorflow/tfjs-node'
import * as path from 'path';
```

```javascript
// Constructor a toy multilayer-perceptron regressor for demo purpose.
const model = tf.sequential();
model.add(
    tf.layers.dense({ units: 100, activation: 'relu', inputShape: [200] }));
model.add(tf.layers.dense({ units: 1 }));
model.compile({
    loss: 'meanSquaredError',
    optimizer: 'sgd',
    metrics: ['MAE']
});

// Generate some random fake data for demo purpose.
const xs = tf.randomUniform([10000, 200]);
const ys = tf.randomUniform([10000, 1]);
const valXs = tf.randomUniform([1000, 200]);
const valYs = tf.randomUniform([1000, 1]);

// Start model training process.
await model.fit(xs, ys, {
    epochs: 10,
    validationData: [valXs, valYs],
    // Add the tensorBoard callback here.
    callbacks: tf.node.tensorBoard(path.join(__dirname, 'tmp/fit_logs_1'))
});
```
3. Train the model (by running the two code cells).
4. Use the command `Python: Launch TensorBoard` to launch the tensorboard

![Tensorboard](https://raw.githubusercontent.com/DonJayamanne/typescript-notebook/main/resources/docs/tensorflow/tensorboard.png)
