# 安装 orcle11g2 遇到的一些问题
[DOCTOC]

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

## <span id="安装 oracle">安装 oracle</span>
### 1. 以 root 身份登录
### 2. 确定硬件需求
### 3. 确定软件需求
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

### 5. 确定内核参数需求


  