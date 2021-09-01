[TensorFlow.js](https://www.tensorflow.org/js/demos) is a JavaScript Library for training and deploying machine learning models in the browser and in Node.js.


* [Features](https://github.com/DonJayamanne/typescript-notebook/wiki/Tensorflow.js#features)
* [Notes](https://github.com/DonJayamanne/typescript-notebook/wiki/Tensorflow.js#notes)
* [Samples](https://github.com/DonJayamanne/typescript-notebook/wiki/Tensorflow.js#samples)
    1. [Try the sample notebook and view visualizations in the notebook](https://github.com/DonJayamanne/typescript-notebook/wiki/Tensorflow.js#1-try-the-sample-notebook-and-view-visualizations-in-the-notebook)
    2. [Train a model in Tensorflow.js and view the](https://github.com/DonJayamanne/typescript-notebook/wiki/Tensorflow.js#2-train-a-model-in-tensorflowjs-and-view-the-tensorboard-in-vs-code) [Tensorboard](https://www.tensorflow.org/tensorboard) in VS Code
    3. [Train MNIST in Tensorflow.js](https://github.com/DonJayamanne/typescript-notebook/wiki/Tensorflow.js#3-train-mnist-in-tensorflowjs)
    4. [Tensorflow Visualizations using](https://github.com/DonJayamanne/typescript-notebook/wiki/Tensorflow.js#4-tensorflow-visualizations-using-tensorflowtfjs-vis) [@tensorflow/tfjs-vis](https://www.npmjs.com/package/@tensorflow/tfjs-vis)
# Features
* Render plots/tables using the [tfjs-vis](https://www.npmjs.com/package/@tensorflow/tfjs-vis) API (from within node.js)

## Notes:
* Not all of the [tfjs-vis](https://www.npmjs.com/package/@tensorflow/tfjs-vis) is supported.
    * E.g. embedding images into the [tfjs-vis Visor](https://www.npmjs.com/package/@tensorflow/tfjs-vis) is not yet supported.
* Please file issues for missing/broken features.

## Samples
### 1. Try the sample notebook and view visualizations in the notebook
* Please download this notebook to get started. Notice how the plots and model summary is displayed in the notebook (this is something that currently works only when using Tensorflow.js in the browser).

https://github.com/DonJayamanne/typescript-notebook/blob/main/resources/docs/tensorflow/sample.nnb

**Scatter plot**  
<img width="627" alt="Screen Shot 2021-08-24 at 22 06 33" src="https://user-images.githubusercontent.com/1948812/130729890-8aee39c8-af47-4489-a5a4-c57631bb4cde.png">   

**Model Summary**  
<img width="628" alt="Screen Shot 2021-08-24 at 22 08 42" src="https://user-images.githubusercontent.com/1948812/130730102-154c962c-a926-456f-a6db-1f28e970a816.png">  

**Scatter plot**  
<img width="533" alt="Screen Shot 2021-08-24 at 22 11 45" src="https://user-images.githubusercontent.com/1948812/130730332-581bfb01-f088-42c6-85b8-69df73f8e4e7.png">

### 2. Train a model in Tensorflow.js and view the [Tensorboard](https://www.tensorflow.org/tensorboard) in VS Code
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


### 3. Train MNIST in Tensorflow.js

![mnist](https://user-images.githubusercontent.com/1948812/131627777-3044a3b0-11a5-4e9a-ba5c-e5c315047bdb.gif)

### 4. Tensorflow Visualizations using [@tensorflow/tfjs-vis](https://www.npmjs.com/package/@tensorflow/tfjs-vis)

![tfvis](https://user-images.githubusercontent.com/1948812/131628510-05ae28cf-7466-43f0-b0ca-5387ff058b21.gif)
