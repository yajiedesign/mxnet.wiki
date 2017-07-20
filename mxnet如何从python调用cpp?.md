发现不少人关心这个问题.简单的说一下这个基本过程吧.

1.调用C函数MXListAllOpNames.获取全部op的名字

2.遍历每一个op名字.调用C函数NNGetOpHandle得到op的Handle

3.通过Handle调用C函数MXSymbolGetAtomicSymbolInfo获取op的详细信息

4.根据op详细信息动态构造python函数.

5.1 在4中创建的函数中会调用C函数MXSymbolCreateAtomicSymbol来创建Symbol实例

5.2 然后用返回的SymbolHandle创建python类Symbol的实例.

5.3 调用Symbol._compose

5.4 _compose最后调用C函数MXSymbolCompose

6.将4中构造的函数动态注入mxnet.symbol模块(部分op注入到其他模块)

最后当你调用比如mx.symbol.FullyConnected时.就会调用FullyConnected对应的在4中创建的函数.



