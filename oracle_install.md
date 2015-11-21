# 安装 orcle11g2 遇到的一些问题
<<<<<<< HEAD
=======
[DOCTOC]
>>>>>>> 3c9ed913c1994ba617a167d360f8491e7bf587a6

`更新时间 2015/11/20`

* [概述](#summary)
* [准备工作](#pre_work)
* [安装 wmware](#install_vmware)
* [安装 centos](#install_centos)
* [安装 oracle](#install_oracle)

## <span id="summary">概述</span>
  - 主机操作系统是 windows ， 通过 vmware 跑 linux ， 现要在 linux 中安装 oracle11g2
  
## <span id="pre_work">准备工作</span>
- wmware workstation 12
- centos 7 映像文件
- oracle11g2 

## <span id="install_vmware">安装 wmware</span>
在主从机的网络关系时，选择 host-only 模式。

## <span id="install_centos">安装 centos</span>
安装无问题, 对于 host-only 模式，在配置网络一定要记住：
1. 确认宿主机连接外网的方式：无线网卡还是有线连接。
2. 在上一步相应的网卡中设置打开共享，选择虚拟网卡 wmnet1 。
3. 查看 wmnet1 ，记下其 ip 地址。
4. 将虚拟机的 ip 地址设置为跟 wmnet1 **同一个网段**。
5. 将虚拟机的网关设置为跟 wmnet1 **相同**。
6. 设置虚拟机的 DNS1 跟 wmnet1 **相同**。
7. 重启网络服务, 在 **gnome 的 console** (centos7有关命令已改)中输入  
`service network restart`
9. 测试连通。  
`ping www.163.com`

## <span id="install_oracle">安装 oracle</span>
### 1. 以 root 身份登录
### 2. 确定硬件需求
### 3. 确定软件需求
这一阶段需要添加必要的依赖包，建议先配置一个合适的 yum 源，然后在安装阶段根据提示的错误消息安装缺失的包。
#### 3.1 配置 yum 源
* 1. 以 163 的源为例，下载其 yum 源文件，地址为
```
http://mirrors.163.com/.help/CentOS6-Base-163.repo
```
* 2. 备份原来的 yum 源文件，换上 163 的 yum 源
```
cd /etc/yum.repos.d/
mv /etc/yum.repos.d/CentOS-Base.repo /etc/yum.repos.d/CentOS-Base.repo.backup
```
* 3. 运行一下命令生成缓存
```
yum clean all
yum makecache
```
* 4. 更新 yum 
```
yum update
```

### 4. 确定操作系统需求
* 4.1 创建必要的组
  - The Oracle Inventory group (typically, oinstall)
  - The OSDBA group (typically, dba)
  - The Oracle software owner (typically, oracle)
  - The OSOPER group (optional. Typically, oper)
  - 若以上组不存在，执行以下语句：  

```
groupadd oinstall
groupadd dba
```

* 4.2 创建用户(比如 oracle)
  - 查看是否已经存在 oralce 用户
    * `# id oracle`
  - 若存在，确保 oracle 用户类似如下所示：
    * `# uid=1000(oracle) gid=2000(oinstall) groups=2001(dba),2002(oper)`
    * 若主组不是 oinstall或者辅组中没有 dba ，执行如下语句：
      - `/usr/sbin/usermod -g oinstall -G dba oracle`
  - 若不存在，执行如下语句：
    * `# /usr/sbin/useradd -g oinstall -G dba oracle`

### 5. 设置内核参数需求
```
编辑 /etc/sysctl.conf 
fs.aio-max-nr = 1048576
fs.file-max = 6815744
kernel.shmall = 2097152
kernel.shmmax = 536870912
kernel.shmmni = 4096
kernel.sem = 250 32000 100 128
net.ipv4.ip_local_port_range = 9000 65500
net.core.rmem_default = 262144
net.core.rmem_max = 4194304
net.core.wmem_default = 262144
net.core.wmem_max = 1048586

重启系统生效。
对于开启了 SUSE 模式的 linux 系统，为了使得重启时能读取 /etc/sysctl.conf ，必须先执行如下命令：
/sbin/chkconfig boot.sysctl on

```
#### 为 oracle 用户设置 shell limits
```
1. Add the following lines in the /etc/security/limits.conf file:

oracle           soft    nproc   2047
oracle           hard    nproc   16384
oracle           soft    nofile  1024
oracle           hard    nofile  65536
```

```

2. Add the following line to the /etc/pam.d/login file, if it does not already exist:

session    required     pam_limits.so
```

```
3. Depending on the oracle user's default shell, make the following changes to the default shell startup file:

For the Bourne, Bash, or Korn shell, add the following lines in the /etc/profile file (or the /etc/profile.local file on SUSE Linux Enterprise Server systems):

if [ $USER = "oracle" ]; then
        if [ $SHELL = "/bin/ksh" ]; then
              ulimit -p 16384
              ulimit -n 65536
        else
              ulimit -u 16384 -n 65536
        fi
fi
For the C shell, add the following lines in the /etc/csh.login file (or the /etc/csh.login.local file on SUSE Linux Enterprise Server systems):

if ( $USER == "oracle" ) then
        limit maxproc 16384
        limit descriptors 65536
endif
```

### 6. 创建必须的目录
```
# mkdir -p /u01/app/
# chown -R oracle:oinstall /u01/app/
# chmod -R 775 /u01/app/
```

### 7. 配置 oracle 用户的环境
* 7.1 配置 umask
```
$ su - oracle
$ vi .bash_profile
umask 022
$ . ./.bash_profile
```
* 7.2 配置 DISPLAY
```
$ vi ~/.bash_profile
---本地安装
DISPLAY=0.0
export DISPLAY
---远程安装
DISPLAY=localhost:0.0
export DISPLAY
```
* 7.3 让 **< BS >** 键回退
```
vi ~/.bash_profile
stty erase ^H
```


### 8. 进入图形界面，运行安装脚本开始安装
这一阶段会提示缺失包，运行
```
yum install package_name --nogpgcheck
```

### 9. 几个数据库管理命令
```
$ sqlplus /nolog
conn / as sysdba
startup
conn username@"192.168.0.99:1521/wilson"(远程)
DESC dba_users
SELECT username, accout_status FROM dba_users;
ALTER USER scott IDENTIFIED BY scott ACCOUNT UNLOCK
```
