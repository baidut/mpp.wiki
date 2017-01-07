# 设计主旨

Easy-to-use 将常用的操作简化，减少重复代码，更易使用，提高效率。

# 通用格式 

* 终端命令形式  ezXXX var1 var2 var3 ...
* 函数形式     h = ezXXX(var1, var2, var3, ___)
* 带配置形式   config.param1 = value1; config.param2 = value2; h = ezXXX(config, var1, var2, var3, ___)

# ezFig

```matlab
    subplot(131); imshow('peppers.png');   title('peppers.png');
    subplot(132); imshow('cameraman.tif'); title('cameraman.tif');
    subplot(133); imshow('football.jpg');   title('football.jpg');
```

可以简化为一行代码 `ezFig('peppers.png', 'cameraman.tif', 'football.jpg');`
ezFig 可以完成自适应布局，显示图像名称类型等繁杂工作，你只需要将待显示的图像的信息（可以是图像数据，文件名，或者其他带imshow接口的对象）交给 ezFig 即可。

此外，你可以调整布局，通过一个矩阵说明各个图像的位置。矩阵中的 0 代表此处空着，1 代表第一张图像的位置，2 代表第二张。。。

```matlab
    cfg.layout = [1 1 0
                  2 2 3
                  4 4 4];
    ezFig(cfg, 'peppers.png', 'cameraman.tif', 'pout.tif', 'football.jpg');
```

# ezAxes

如果你需要显示紧凑的图像，可以试试把ezFig 换成 ezAxes， 它将把图像数据放在一个坐标轴中。同样地，它也支持 layout 的设置。
此外，你可以将ezAxes的结果放到 ezFig 中： `ezFig('peppers.png', ezAxes('cameraman.tif', 'football.jpg'));`

# ezTitle

有时候，你可能对默认显示的 title 不满意，你可以用 ezTitle 修改它们。你只需要依次填写每个图像的 title 即可，
`ezTitle Peppers Cameraman football` 或者 `ezTitle('Peppers', Cameraman', 'football')`。

* 如果某个标题你不想修改，则留空即可 `ezTitle('change', [], 'title')`。
* 如果需要设置格式，可以填写到config结构体中：`cfg.Color = 'b'; ezTitle(cfg, 'Add', 'some', 'configuration');`

# ezDump

如果你需要将一些结果图像保存起来，你没必要一个一个地写 imwrite 函数了，只要告诉 ezDump 要输出那些图像即可。
ezDump 可以保存
* 图像数据
* Figure 的 handle （打印整张图）
* ezFig 的结果
* 任何含有 imwrite 接口的对象

```matlab
    raw = imread('peppers.png');
    gray = rgb2gray(raw);
    bw = im2bw(raw);
    fig = ezFig(raw,gray);
    ezDump raw gray bw fig
```

# ezInput

## 简洁性

ezInput 帮你处理函数的输入 

`function foo (a, b, [opt1], [opt2], param1, value1, param2, value2, ...) `

* 加载可选参数的默认值
* 检查可选参数的类型 
* 解析附加参数

通常函数可选参数的处理方式有两类：

第一类通过 `nargin` 实现 （也可以采用 switch 结构， 见[Advanced MATLAB: Varargin and Nargin- variable inputs to a function](http://blogs.mathworks.com/pick/2008/01/08/advanced-matlab-varargin-and-nargin-variable-inputs-to-a-function/)）

```matlab
if nargin < 3, opt3 = default3;
     if nargin < 2, opt2 = default2;
          if nargin < 1, opt1 = default1;
          end
     end
end
```

第二类更直观些

```matlab
if ~exist('opt1', 'var'), opt1 = default1; end
if ~exist('opt2', 'var'), opt2 = default2; end
if ~exist('opt3', 'var'), opt3 = default3; end
```

当然也有更高级的写法，见 [Nice Way to Set Function Defaults](http://blogs.mathworks.com/loren/2009/05/05/nice-way-to-set-function-defaults/)

而使用 ezInput 只需一行代码 ：

`[opt1, opt2, opt3] = ezInput(varargin, default1, default2, default3);`



另一方面，有时候我们需要处理附加参数， 使用 `inputParser` 类似乎有些麻烦， [官方文档](https://cn.mathworks.com/help/matlab/ref/inputparser-class.html)

```matlab 
function a = findArea(width,varargin)
   p = inputParser;
   defaultHeight = 1;
   defaultUnits = 'inches';
   defaultShape = 'rectangle';
   expectedShapes = {'square','rectangle','parallelogram'};

   addRequired(p,'width',@isnumeric);
   addOptional(p,'height',defaultHeight,@isnumeric);
   addParameter(p,'units',defaultUnits);
   addParameter(p,'shape',defaultShape,...
                 @(x) any(validatestring(x,expectedShapes)));

   parse(p,width,varargin{:});
   a = p.Results.width .* p.Results.height;
```

相比inputParser， ezInput 提供了一种更加简洁直观的使用方式 

```matlab
input = ezInput(varargin, 'param1', value1, 'parm2', value2);

input.param1, input,param2
```

语法：

处理函数 `function foo (a, b, varargin)` 的输入

```
[opt1, opt2, ... , input, varargin] = ezInput(cfg, varargin, default1, default2, ..., 'param1', value1, 'parm2', value2, ...);
```

其中 cfg 为配置项，可以缺省；

输出项：

* opt1, opt2... 为提取出的可选参数
* input 为附加参数 input.param1, input.param2, ...
* varargin 为未识别的附加参数，附加参数中没有给出默认值的



注：ezInput 不支持终端命令形式（没必要支持）

## 速度和功能

ezInput 和 inputParser 的对比

* 只需一行代码
* 对于字符串型的可选参数不会出错
* 速度更快 （带 cfg 时速度相当）
* ezInput 也支持参数检查
* ezInput 也支持不区分大小写
* ezInput 暂不支持 PartialMatching
* ezInput 暂不支持 StructExpand

差别

* ezInput  默认允许无法识别的参数 

测试代码：

```matlab
clear;
% pcode ezInput
inputs = {1, 2, 3, 'param1', 1, 'param2', 2, 'param3', 3};
%inputs = {1,'2',3, 'param1', 1, 'param2', 2, 'param3', 3}; 
% inputParser donot allow optional parameter whose class is char 
% since it will take it as parameter name

nRepeat = 1000;

tic
for n = 1:nRepeat
    [opt1, opt2, opt3, input, varargin] = ezInput(inputs, 100, 200, 300, 'param1', 100, 'param2', 200, 'param4', 400);
end
toc

tic
for n = 1:nRepeat
    p = inputParser;
    addOptional(p,'opt1',100);
    addOptional(p,'opt2',200);
    addOptional(p,'opt3',300);
    addParameter(p,'param1',100);
    addParameter(p,'param2',200);
    addParameter(p,'param3',300); % inputParser donot allow unknown parameters
    addParameter(p,'param4',400);
    parse(p, inputs{:});
    %p.Results
end
toc
```

测试结果（执行 1000 次耗时）：

时间已过 0.161057 秒。（ezInput）
时间已过 0.214489 秒。（inputParser）

时间已过 0.156475 秒。（ezInput-pcode）

