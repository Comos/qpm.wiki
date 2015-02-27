Daemon程序又称为守护进程，特点是在后台持续运行，不与控制台、GUI交互。PHP中，Daemon 程序是以CLI模式运行的，与我们通常做网页开发的CGI模式有所不同。PHP CGI 程序的生命周期通常是一个HTTP请求，守护进程则是长期运行的。

例如 foo.php

    <?php
    while(true) {
      file_put_contents('foo.log', date('Y-m-d H:i:s')."\n", FILE_APPEND);
      sleep(10);
    };
    ?>

以上程序就是一个长期运行的例子，每个10秒，程序会向foo.log文件追加一行时间信息。在CGI模式下，进程会收到PHP最大运行时间的限制，超时后自动退出，在CLI模式下，程序则持续运行，知道接收到终止信号。

