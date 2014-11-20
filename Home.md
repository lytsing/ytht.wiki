# Ubuntu 13.10　安装 ytht指南


## ssh/telnent　主程序安装

### 新增 bbs　用户

    sudo useradd bbs

### 安装编译环境

    sudo apt-get install  automake git gcc g++

### 安装图形库 gd

    sudo apt-get install libgd-dev

### libghthash

    wget http://www.ipd.bth.se/ska/sim_home/filer/libghthash-0.6.2.tar.gz
    tar zxvf libghthash-0.6.2.tar.gz
    cd libghthash-0.6.2/
    ./configure
    make
    sudo make install

### 下载安装代码

    git clone https://github.com/lytsing/ytht.git ythtsrc
    cd ythtsrc
    ./makedist.sh
    ./configure

./configure 可能会遇到这些问题：

    checking for forkpty... no
    checking for forkpty in -lutil... no
    configure: error: You don't have forkpty

看情况，是在x86-64装的，目前不支持。


## 设置 mysql和文章评价

    apt-get install mysql-server libmysqlclient15-dev

创建数据库 bbseva，创建表 articlevote，创建 mysql 用户 bbs，将 password4bbsmysql 换成想要的数据库密码。

    mysql -u root -p
    mysql> create database bbseva;
    mysql> use bbseva;
    mysql> create table articlevote (
        -> filename char(16) not null,
        -> board char(24) not null,
        -> id char(13) not null,
        -> class int);
    mysql> grant select,insert,update,delete on bbseva.* to bbsmysql@localhost identified by "password4bbsmysql";
    mysql> \q

以 bbs 用户，回到 ytht bbs 的代码目录，编辑 site 目录下的 bbsconfig.sitename 文件，

    cd ythtsrc
    vim site/bbsconfig.sitename
修改以下几项内容，

    LAST_BBS_SQLDB=bbseva
    LAST_BBS_SQLUSER=bbsmysql
    LAST_BBS_SQLPASSWD=passowrd4bbsmysql

然后重新编译安装代码，

    ./configure —with-site=sitename —with-mysql=/usr make update

启动 bbsevad，

    ~/bin/bbsevad

这时重新登录 bbs 就可以对文章进行评价了。