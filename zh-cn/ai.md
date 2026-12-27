# AI 与机器学习

已有训练脚本或模型时，先根据模型格式和部署环境选择接入方式。

| 已有资源 | 接入方式 | 部署依赖 |
| --- | --- | --- |
| scikit-learn、NumPy 或 PyTorch 的 Python 代码 | 通过 [Python 互调用](python.md)直接使用模块和对象 | 启用 phpy 的 PHP 运行时、CPython 和对应的包 |
| ONNX 模型 | 用 [ONNX Runtime Python API](https://onnxruntime.ai/docs/api/python/api_summary.html) 验证输入输出，或通过 [C++ API](https://onnxruntime.ai/docs/get-started/with-cpp.html) 部署 | 选择 Python 包或原生运行库，并提供模型文件 |
| 已有 PyTorch C++ 推理代码 | 用 PHPX 封装 [LibTorch](https://docs.pytorch.org/cppdocs/installing.html) 调用 | 匹配的 LibTorch 库和模型所需的算子 |

## 用 scikit-learn 训练并预测

下面的示例只需要四条样本，无需下载模型。先通过 [Composer](composer.md) 安装 TypePHP，在应用使用的 PHP 运行时中启用 `phpy`。确认 `python3` 对应 phpy 使用的 Python 环境后，安装 [scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html)。

```bash
python3 -m pip install scikit-learn
python3 -c "from sklearn.linear_model import LinearRegression"
```

在 `main.php` 中拟合 `y = 2x + 1`。特征矩阵的每一行代表一个样本，每一列代表一个特征。预测一个样本时也要保留两层数组，所以输入是 `[[4.0]]`。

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

预期输出 `9`。`lm\LinearRegression()` 调用 Python 类创建模型。`predict()` 返回 NumPy 数组，本例只有一个结果，可以用 `item()` 取出标量。预测多个样本时，用 `$model->predict([[4.0], [5.0]])` 一次传入整个批次，再用 `python\print()` 查看结果，或用 `tolist()` 和 `toArray()` 转成 TypePHP 数组。

## 加载已有的 ONNX 模型

在同一 Python 环境中运行 `python3 -m pip install onnxruntime`。下面的示例假设你有一个 `model.onnx` 文件，模型有一个名为 `features` 的 `float32` 输入，每条样本有两个特征。将模型放在程序运行目录，用以下内容替换 `main.php`，重新编译并运行。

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

先看 `get_inputs()` 输出的名称、类型和形状。按模型要求修改 `features`、`dtype` 和数据布局。`run()` 的第一个参数为 `null` 时返回全部输出，结果的含义由模型决定。图像模型还需要沿用训练时的缩放、通道顺序和归一化规则。

## 用 C++ 接入推理库

部署环境不包含 Python 时，可使用 ONNX Runtime C++ API，或复用已经封装好的 LibTorch 推理代码。以分类模型为例，先在 `api.stub.php` 中定义应用需要的接口。

```php
<?php
function classifier_open(string $modelPath): mixed {}
function classifier_predict(mixed $model, array $features): array {}
```

这两个函数需要在 [C++ 桥接文件](cxx.md)中实现。下面是一种组织方式。

1. 在 `php_classifier_open()` 中加载模型，用 [php::Box](box.md) 管理会话的生命周期。多次预测复用同一个会话。
2. 在 `php_classifier_predict()` 中检查特征数量和类型，按模型要求组成批次，执行推理并返回分类结果。输入缓冲区需要在推理使用期间保持有效。
3. 将声明和实现加入 [project.yml](project-yml.md) 的 `sources`。配置头文件路径、库目录和链接库，部署时带上运行库和模型文件。

验证两种实现时，给 Python 和 C++ 版本输入相同的样本，逐项比较预处理后的张量和输出值。测量性能时，分别记录模型加载、首次推理和重复推理的耗时。
