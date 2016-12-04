doc/parameter.md 中有 xgboost 的参数的文档

### 回归模型

xgboost 支持以下回归模型:

- reg:linear
- reg:logistic
- count:poisson
- reg:gamma
- reg:tweedie

[Tweedie分布](https://en.wikipedia.org/wiki/Tweedie_distribution)是
gamma分布和Poisson分布的结合，由参数p指定不同形式的分布，xgboost中默认
p=1.5.

在此问题中，实验中使用 reg:tweedie 可以做到比其他回归模型更好的效果。

### 决策树参数

xgboost 中有 ``subsample`` 和 ``colsample_bytree`` 两个参数，它们指定
在生成新决策树的时候对样本和特征采样的比例。为了提高 boosting 中树的多
样性，可以设置这两个参数，它们也可以提高训练时的计算速度。

在设置了这两个参数后，在实验中发现适当增加树的深度可以得到更好的拟合效果。

在此基础上调整 eta 参数和树的个数，可以得到几组拟合效果较好的参数。

### 修改目标值

实验中发现训练出的模型对测试集进行拟合时，结果主要分布在 3,4,5 上，但
测试集的目标值在 1 上最多，因此再做一个实验测试修改目标值后进行训练，
再进行拟合的效果。

xgboost 中的 DMatrix 数据结构不容易调整，因此这个实验中选择
scikit-learn 中的 Gradient Boosting 回归器，Gradient Boosting 是
xgboost 所使用的算法。scikit-learn 中进行拟合需要参数矩阵 X 和目标值向
量 y,比较容易进行修改。

为了让训练的模型拟合数据目标值更集中在 1 上，实验中对目标值进行平方。
训练出的模型拟合后，得到的目标值开方，若目标值小于 0,则最终结果设定为
1.

最终新的模型并不能更好地拟合数据，而且得到的目标值也没有更多地分布在 1
上。

### 其他算法

scikit-learn 中有 AdaBoost 回归算法，AdaBoost 参数较少，调整后拟合效果
不好(RMSE>4.0).
