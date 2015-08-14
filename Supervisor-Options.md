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

# OneForOne Mode

## Usage

```php
Comos\Qpm\Supervision\Supervisor::oneForOne($options);
```

## Scenario
All the child processes use a same callback function or a Runnable class.

## Options

### maxRestartTimes
* Type integer
* The max restarting times, often be used in conjunction with ```withInSeconds```

### withInSeconds
* Type integer
* Often be used in conjunction with maxRestartTimes. Indicates that the child processes could restart specified times in the specified seconds.

**Example 1**
```php
    <?php
    //保持3个子进程并发，在子进程中执行justDoIt 函数
    $config = ['worker' => 'justDoIt', 'quantity' => 3];
    $sup = Comos\Qpm\Supervision\Supervisor::oneForOne($config);
    $sup->start();
```
**Example 2**
```php
    <?php
    //保持5个子进程并发，在子进程中执行 Foo::run()
    //10秒内最多允许重启100次，否则主进程将异常退出
    $config = ['worker' => 'Foo', 'quantity' => 5, 'maxRestartTimes'=>100, 'withInSeconds'=>10];
    $sup = Comos\Qpm\Supervision\Supervisor::oneForOne($config);
    $sup->start();
```
# MultiGroupOneForOne Mode
## Useage
qpm\supervisor\Supervisor::oneForOne($options)
## Scenario
Under MultiGroupOneForOne mode, you can manage one or more ways of OneForOne.
The parameter of MultiGroupOneForOne is an array which contains one or more OneForOne options.

# TaskFactoryMode Mode
任务工厂模式，任务由指定的工厂方法产生。

##调用方法
Comos\Qpm\Supervision\Supervisor::taskFactoryMode($config)

##使用场景
每次子进程执行的任务各不相同，须要不同的参数、类或Run函数，因此每次的任务都由任务工厂生成。

##配置字段

### factory callable 用于生成任务对象 或 callable的工厂方法。
factory 返回值可以是 Comos\Qpm\Process\Runnable 或 callable
