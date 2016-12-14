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
 