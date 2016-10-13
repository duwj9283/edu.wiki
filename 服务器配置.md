## 服务器环境基础配置

操作系统: 服务环境以 debian 8.5 操作系统为基础

系统要求: 
    
    1. CPU: 双核 2.0 Ghz 以上
    2. RAM: 8G 以上
    3. 硬盘空间: 500G 以上

排版约定: 以`$`开头的为命令

### 1. 更换软件源

删除老的软件源缓存

```bash
$ sudo rm -rf /var/lib/apt/lists/*
```

编辑 `/etc/apt/sources.list`

```bash
$ sudo bash -c 'echo "deb http://mirrors.ustc.edu.cn/debian/ jessie main contrib non-free
deb-src http://mirrors.ustc.edu.cn/debian/ jessie main contrib non-free

deb http://mirrors.ustc.edu.cn/debian/ jessie-updates main contrib non-free
deb-src http://mirrors.ustc.edu.cn/debian/ jessie-updates main contrib non-free

deb http://mirrors.ustc.edu.cn/debian/ jessie-backports main contrib non-free
deb-src http://mirrors.ustc.edu.cn/debian/ jessie-backports main contrib non-free

deb http://mirrors.ustc.edu.cn/debian-security/ jessie/updates main contrib non-free
deb-src http://mirrors.ustc.edu.cn/debian-security/ jessie/updates main contrib non-free" > /etc/apt/sources.list'
```

编辑 `/etc/apt/sources.list.d/dotdeb.list`

```bash
$ sudo bash -c 'echo "deb http://mirrors.ustc.edu.cn/dotdeb jessie all
deb-src http://mirrors.ustc.edu.cn/dotdeb jessie all" > /etc/apt/sources.list.d/dotdeb.list'
```

导入公钥

```bash
$ wget -q -O - https://www.dotdeb.org/dotdeb.gpg | sudo apt-key add -
```

配置 nodejs 官方源

```bash
$ curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
```

配置 MySQL 官方源

```bash
$ wget -c http://dev.mysql.com/get/mysql-apt-config_0.7.3-1_all.deb

$ sudo dpkg -i mysql-apt-config_0.7.3-1_all.deb
```

### 2. 刷新软件源

```bash
$ sudo apt-get update
```

### 3. 安装 nginx, php-fpm, php扩展, mysql 数据库, nodejs, npm, redis缓存
```bash
$ sudo apt-get install php-fpm nginx-extras nodejs mysql-server php-curl php-mysql php-gd php-mbstring php-xml php-bz2 php-zip unzip redis-server
```

处理 node 软链 ( 使用 nodejs 官方源不需要这一步骤 )

```bash
$ sudo update-alternatives --install /usr/bin/node nodejs /usr/bin/nodejs 100
```

mysql 安全加固 ( 移除匿名用户，删除测试数据库，禁止 root 远程登录 )

```bash
$ sudo mysql_secure_installation
```

mysql 配置 utf8

修改 `/etc/mysql/my.cnf`,`[mysqld]` 字段下面加入下面三行

```
collation-server = utf8_unicode_ci
init-connect='SET NAMES utf8'
character-set-server = utf8
```

禁用 sql_mode  `ONLY_FULL_GROUP_BY`，修改 `/etc/mysql/my.cnf`，`[mysqld]` 字段下面加入一行

```
sql_mode = "STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION"
```

封堵[远程代理漏洞](https://linux.cn/article-7593-1.html)，在`/etc/nginx/fastcgi.conf` 文件加入下面一行

```
fastcgi_param HTTP_PROXY "";
```

加固 php，修改`/etc/php/7.0/fpm/php.ini` 文件中配置

```
cgi.fix_pathinfo=0
```

设置 php 时区，修改 `/etc/php/7.0/fpm/php.ini` 下面一行

```
date.timezone = Asia/Shanghai
```

### 4. 全局安装 composer 

```bash
$ wget -c https://getcomposer.org/composer.phar

$ sudo mv composer.phar /usr/local/bin/composer

$ sudo chmod +x /usr/local/bin/composer
```

### 5. golang

```bash
$ wget -c https://storage.googleapis.com/golang/go1.6.3.linux-amd64.tar.gz \
    && sudo tar xvf go1.6.3.linux-amd64.tar.gz -C /opt

$ mkdir $HOME/work
```

add these three lines to profile/rc

```bash
export GOROOT=/opt/go
export PATH=$PATH:$GOROOT/bin
export GOPATH=$HOME/work
```

### 6. Ocacle JDK

[下载地址](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

```bash
$ wget -c --no-cookies \
--no-check-certificate \
--header "Cookie: oraclelicense=accept-securebackup-cookie" \
"http://download.oracle.com/otn-pub/java/jdk/8u101-b13/jdk-8u101-linux-x64.tar.gz" \
-O jdk-8u101-linux-x64.tar.gz

$ sudo mkdir /opt/jdk && sudo tar xvf jdk-8u101-linux-x64.tar.gz -C /opt/jdk
```

将 jdk 添加到系统

```bash
$ sudo update-alternatives --install /usr/bin/java java /opt/jdk/jdk1.8.0_101/bin/java 100

$ sudo update-alternatives --install /usr/bin/javac javac /opt/jdk/jdk1.8.0_101/bin/javac 100
```

验证 jdk 安装

```bash
$ update-alternatives --display java

$ update-alternatives --display javac

$ java -version
```