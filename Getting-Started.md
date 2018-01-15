<div align="center">
    <img src="https://github.com/iExpr/iExpr.Core/blob/master/resources/images/core.png?raw=true" width = "20%"/>
</div>

## 依赖项

- .Net Standard 2.0
- System.Tuple

## 安装

iExpr.Core 发布到 NuGet.

```
PM> Install-Package iExpr.Core
```

## 使用

> 关于 iExpr.Core 的类库结构请见 [API接口](https://github.com/iExpr/iExpr.Core/wiki/API)

### 定义运算符和预定义函数

实现可参见 iExpr.Exprs 中数学表达式部分的实现。 [Link](https://github.com/iExpr/iExpr.Exprs/blob/master/Math/Operators.cs)

### 构建解析环境

实现 iExpr.Parsers.ParseEnvironment 作为自定义的解析环境。一般步骤是将自己定义的运算符和函数等添加到环境中。

实现可参见 iExpr.Exprs 中数学表达式部分的实现，其包含了常用的数学运算符，函数以及数学常数。 [Link](https://github.com/iExpr/iExpr.Exprs/blob/master/Math/EParse.cs)

### 构建运算环境

实现 iExpr.Evaluators.EvalEnvironment 作为自定义的解析环境。最简单的情况是直接使用 iExpr.Core 自带的运算器进行运算（[Link](https://github.com/iExpr/iExpr.Exprs/blob/master/Logic/EEval.cs)），当需要更深层次的定制时，需要重写一些函数，如数学表达式部分的[实现](https://github.com/iExpr/iExpr.Exprs/blob/master/Math/EEval.cs)

### 解析并运算

使用以下代码：
```cs
ParseEnvironment ep = new YourParseEnvironment();
EvalEnvironment ep = new YourEvalEnvironment();

//iExpr.Core 自带的解析器，根据ParseEnvironment进行解析
ExprBuilder eb = new ExprBuilder(ep);

var buildedExpr = eb.GetExpr(exprString);
var context = ev.CreateContext().GetChild();
var evaluatedExpr=context.Evaluate(buildedExpr);
```

最后得到的 `evaluatedExpr` 是一个 `IExpr` 对象作为计算结果。

## Other

### Future of Kingfisher

I want to keep Kingfisher slim. This framework will focus on providing a simple solution for image downloading and caching. But that does not mean the framework will not be improved. Kingfisher is far away from perfect, and necessary and useful features will be added later to make it better.

### About the logo

The logo of Kingfisher is inspired by [Tangram (七巧板)](http://en.wikipedia.org/wiki/Tangram), a dissection puzzle consisting of seven flat shapes from China. I believe she's a kingfisher bird instead of a swift, but someone insists that she is a pigeon. I guess I should give her a name. Hi, guys, do you have any suggestion?

### Contact

Follow and contact me on [Twitter](http://twitter.com/onevcat) or [Sina Weibo](http://weibo.com/onevcat). If you find an issue, just [open a ticket](https://github.com/onevcat/Kingfisher/issues/new) on it. Pull requests are warmly welcome as well.

### License

Kingfisher is released under the MIT license. See [LICENSE](https://github.com/onevcat/Kingfisher/blob/master/LICENSE) for details.


