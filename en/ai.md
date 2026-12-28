# AI and Machine Learning

Choose an integration based on the model format and the environment where the application will run.

| Existing resource | Integration | Deployment requirements |
| --- | --- | --- |
| Python code using scikit-learn, NumPy or PyTorch | Access modules and objects through [Python interop](python.md) | PHP with phpy enabled, CPython and the required packages |
| ONNX model | Check inputs and outputs with the [ONNX Runtime Python API](https://onnxruntime.ai/docs/api/python/api_summary.html) or deploy with the [C++ API](https://onnxruntime.ai/docs/get-started/with-cpp.html) | The Python package or native runtime, plus the model file |
| Existing PyTorch C++ inference code | Wrap [LibTorch](https://docs.pytorch.org/cppdocs/installing.html) calls with PHPX | Compatible LibTorch libraries and the operators required by the model |

## Train and predict with scikit-learn

This example uses four samples and needs no model download. Install TypePHP with [Composer](composer.md) and enable `phpy` in the application’s PHP runtime. Check that `python3` points to the Python environment used by phpy, then install [scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html).

```bash
python3 -m pip install scikit-learn
python3 -c "from sklearn.linear_model import LinearRegression"
```

In `main.php`, fit the relation `y = 2x + 1`. Each row of the feature matrix represents a sample and each column represents a feature. Keep both dimensions when predicting a single sample, so the input is `[[4.0]]`.

```php
<?php
use Python\sklearn\linear_model as lm;

function main(): void
{
    $model = lm\LinearRegression();
    $model->fit([[0.0], [1.0], [2.0], [3.0]], [1.0, 3.0, 5.0, 7.0]);
    $prediction = $model->predict([[4.0]]);
    $value = $prediction->item()->toValue()->toFloat();
    echo round($value, 6), "\n";
}
```

```bash
php vendor/bin/tpc.php main.php -o predict --job 1
./predict
```

Expect `9`. The call to `lm\LinearRegression()` creates a Python model instance. `predict()` returns a NumPy array with a single result, so `item()` extracts a scalar. For multiple samples, pass the batch in one call to `$model->predict([[4.0], [5.0]])`. Inspect it with `python\print()` or use `tolist()` followed by `toArray()` to obtain a TypePHP array.

## Load an existing ONNX model

Run `python3 -m pip install onnxruntime` in the same Python environment. This example assumes you have a `model.onnx` file with one `float32` input named `features` and two features per sample. Place the model in the working directory, replace `main.php` with the following code, then rebuild and run the program.

```php
<?php
use Python\numpy as np;
use Python\onnxruntime as ort;

function main(): void
{
    $session = ort\InferenceSession('model.onnx', providers: ['CPUExecutionProvider']);
    python\print($session->get_inputs());
    python\print($session->get_outputs());

    $batch = np\array([[0.2, 0.8]], dtype: 'float32');
    $inputs = python\dict(['features' => $batch]);
    $outputs = $session->run(null, $inputs);
    python\print($outputs);
}
```

Inspect the names, types and shapes printed by `get_inputs()`. Adapt `features`, `dtype` and the data layout to your model. Passing `null` as the first argument to `run()` requests all outputs. The model determines their meaning. For images, reproduce the resizing, channel order and normalization used during training.

## Integrate a C++ inference library

For a deployment without Python, use the ONNX Runtime C++ API or reuse existing LibTorch inference code. For a classifier, start by defining the application interface in `api.stub.php`.

```php
<?php
function classifier_open(string $modelPath): mixed {}
function classifier_predict(mixed $model, array $features): array {}
```

Implement these functions in a [C++ bridge](cxx.md). One way to organize it is as follows.

1. Load the model in `php_classifier_open()`. Use [php::Box](box.md) to manage the session lifetime and reuse it across predictions.
2. In `php_classifier_predict()`, check the feature count and types, assemble the batch in the model’s input format, run inference and return the classification results. Keep input buffers alive while the inference runtime uses them.
3. Add the declarations and implementation to `sources` in [project.yml](project-yml.md). Configure the include paths, library directories and link libraries. Ship the runtime libraries and model files with the application.

To validate the integration, feed identical samples to the Python and C++ implementations. Compare the preprocessed tensors and output values. Measure model loading, first inference and repeated inference separately.
