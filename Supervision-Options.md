QPM has 3 supervision models: One For One, MultiGroupOneForOne and TaskFactory. They're different ways to maintain processes. Every mode has its own factory method. For example, the OneForOne supervisor could be create by Comos\Qpm\Supervision\Supervisor::oneForOne($options).

# Common Options

### worker
* Type callable or Comos\Qpm\Process\Runnable
* The worker would run in child process.

### quantity
* Type integer
* Default 1
* The quantity of parallel children.

### timeout
* Type float
* The max lifetime of child processes, unit is second.
* Default －1.0. It means no time limitation.

### termTimeout
* Type float
* The max waiting time after a term signal has been sent to the child process. The unit is second.
* Default －1.0. It means no time limitation.

# OneForOne 模式下

## 调用方法

```php
Comos\Qpm\Supervision\Supervisor::oneForOne($config);
```

##使用场景
所有的子进程都使用同一个回调函数或Runnable类。



##配置字段

### maxRestartTimes
* 类型 integer
* 最大重启次数, 和withInSeconds配合使用。

### withInSeconds
* 类型 integer
* 和maxRestartTimes，指示master进程在约定的时间内最大的重启次数。

**例子1**
```php
    <?php
    //保持3个子进程并发，在子进程中执行justDoIt 函数
    $config = ['worker' => 'justDoIt', 'quantity' => 3];
    $sup = Comos\Qpm\Supervision\Supervisor::oneForOne($config);
    $sup->start();
```
**例子2**
```php
    <?php
    //保持5个子进程并发，在子进程中执行 Foo::run()
    //10秒内最多允许重启100次，否则主进程将异常退出
    $config = ['worker' => 'Foo', 'quantity' => 5, 'maxRestartTimes'=>100, 'withInSeconds'=>10];
    $sup = Comos\Qpm\Supervision\Supervisor::oneForOne($config);
    $sup->start();
```
# MultiGroupOneForOne 模式下
##方法
qpm\supervisor\Supervisor::oneForOne($config)
##使用场景
MultiGroupOneForOne是OneForOne的升级版，可管理多组OneForOne的进程。
MultiGroupOneForOne的配置是一个内嵌了若干OneForOne配置的数组。

# TaskFactoryMode 模式下
任务工厂模式，任务由指定的工厂方法产生。

##调用方法
Comos\Qpm\Supervision\Supervisor::taskFactoryMode($config)

##使用场景
每次子进程执行的任务各不相同，须要不同的参数、类或Run函数，因此每次的任务都由任务工厂生成。

##配置字段

### factory callable 用于生成任务对象 或 callable的工厂方法。
factory 返回值可以是 Comos\Qpm\Process\Runnable 或 callable
