# 环境要求
1. *nix系统。由于QPM的核心功能是基于pcntl扩展的，无法用于windows系统。
2. PHP 5.4.x及以上版本，并且开启pcntl, posix。

# 安装并使用QPM

## 使用 Composer 安装QPM(推荐)

### 1) 安装Composer

    Composer 是PHP用来管理软件包依赖关系的工具。使用Composer可以非常便利的实现依赖包的快速下载和安装。
    使用以下命令，可以快速安装Composer：
    ```
    curl -sS https://getcomposer.org/installer | php
    mv composer.phar /usr/local/bin/composer
    ```
    
    也可参考：[Composer安装指南](http://docs.phpcomposer.com/00-intro.md)。

### 2) 在Composer配置文件中配置QPM

    使用Composer的项目，在项目目录下通常有composer.json文件。
    可参考如下配置。
    ```
    { 
    "require": {
        "monolog/monolog": "1.0.*",
        "comos/qpm":"0.3.*"
    }
    }
    ```
    其中 
    ```"comos/qpm":"0.3.*"```
    表示依赖 comos/qpm 0.3.x版本。
### 3) 安装QPM

    准备好composer.json, 执行 composer install 后，即可在 vendor/comos 找到qpm

### 4) 运行
    运行前，脚本须先加载compser autoload.php文件。
    例 test.php：
    ```php
    <?php
    require __DIR__.'/vendor/autoload.php';
    $pid = qpm\process\Process::current()->getPid();
    echo "PID: $pid\n";
    ```
    执行 php test.php，终端输出 PID: 11210 (进程号)。


## 直接下载QPM

### 1) 从github releases 下载最新稳定版本。

    例如 [0.3.0版本](https://github.com/Comos/qpm/archive/0.3.0.tar.gz)。

### 2) 解压到项目目录。

    tar zxvf 0.3.0.tar.gz

### 3) 注册自己编写的autoloader并运行。

    由于qpm遵循psr-4，需要依赖autoloading机制加载类，如果项目没有注册适合的autoloader，用户需要自行实现autoloader。
    例如 test1.php：
    ```php
    <?php
    spl_autoload_register(function ($class) {
        $prefix = 'qpm\\';
        $baseDir = __DIR__ . '/qpm-0.3.0/library';
        $len = strlen($prefix);
        if (strncmp($prefix, $class, $len) !== 0) {
            return;
        }
        $relativeClass = substr($class, $len);
        $file = $baseDir . str_replace('\\', '/', $relativeClass) . '.php';
        if (file_exists($file)) {
            require $file;
        }
    });
    
    $pid = qpm\process\Process::current()->getPid();
    echo "PID: $pid\n";
    ```
    执行 php test1.php，终端输出 PID: 11210 (进程号)。