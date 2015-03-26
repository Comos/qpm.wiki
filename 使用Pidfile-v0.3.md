> 本文档适用于 [0.3.x版本](https://github.com/Comos/qpm/wiki/%E6%96%87%E6%A1%A3-v0.3)，最新版本文档请访问[wiki首页](https://github.com/Comos/qpm/wiki/Home)。

编写Daemon程序时，我们可以使用一个PID文件标记进程是否已经被创建，防止进程被重复启动，PID文件同时记录了进程号，以便于向进程发送信号。QPM中的pidfile正是用来管理PID文件的模块。

例子：
 
    #pid_main.php
    <?php
    require_once 'qpm/pidfile/Manager.php';
    use qpm\pidfile\Manager;
    
    $man = new Manager(__FILE__.'.pid');
    $man->start();
    while(true) sleep(10);
    ?>

首次执行 php pid_main.php,我们能看到生成了 pid_main.php.pid文件，进程持续运行。
再次执行 php pid_main.php,脚本报错，提示进程已经存在。
Fatal error: Uncaught exception 'qpm\pidfile\Exception' with message 'process exists, no need to start a new one' in .../qpm/pidfile/Manager.php:41

此外，qpm\pid\Manager 还有getProcess 方法。

    #pid_check.php
    <?php
     $man = new Manager(__DIR__.'/pid_main.php.pid');
     echo $man->getProcess()->getPid();
    ?>

如果pid文件不存在或为空，则会抛出异常。
注意：getProcess方法获取的对象，并不100%确保是原进程。后续版本会改进这里的检测。
