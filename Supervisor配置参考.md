截至0.2版本，QPM支持3种Supervison模式，OneForOne MultiGroupOneForOne 和 TaskFactoryMode。
不同的模式可以建立起不同的进程树组合，子进程的重启，并发控制的策略都各不相同，以适应不同的应用场景。
不同的模式对应着不同的工厂方法，例如OneForOne的创建方法是 qpm\supervisor\Supervisor::oneForOne($config);
# OneForOne
**方法** qpm\supervisor\Supervisor::oneForOne($config)

**使用场景** 所有的子进程都使用同一个回调函数或Runnable类。

**参数**
* runnableCallback 在子进程执行的回调
* quantity 并发数量

# MultiGroupOneForOne

# TaskFactoryMode