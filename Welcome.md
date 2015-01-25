Xgame 是一个 SLG 类型的游戏服务器框架。消息层使用 MINA 进行处理，为了提高服务器吞吐量采用多线程的方式。而 Xgame 游戏场景采用单线程方式，以此来避免并发操作带来的数据脏读写问题。IO 层使用的是自定义的异步方式，这里又是一个多线程方式。用一张图来总结一下：

![线程架构](https://github.com/hjj2017/xgame-code_server-java8/blob/master/doc/imgs/thread_summary.png)

Xgame 框架来源于“人人游戏”的服务器框架。当然，仅限于思路而不是源码。并且 Xgame 在代码和思路上已经做了很多调整，比原始代码更加严谨且更加简洁！