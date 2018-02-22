此页面主要叙述如何在Linux x86/x64系统中使用SGUClient进行韶关学院校园网拨号认证。本文以Deepin系统(x64)作为举例。理论上其他发行版的Linux只要稍改变步骤，亦可使用。请注意Linux版本的SGUClient拨号器目前是没有GUI的。

###  一. 获取SGUClient最新源代码或二进制文件
你可以通过源代码自行编译得到SGUClient的可执行文件（推荐），也可以**直接**在SGUClient的Linux版本源代码目录下（sguclient/sguclient-linux）找到已经编译好的SGUClient二进制文件（该二进制文件使用Deepin x64系统编译）。注意直接得到的编译好的二进制文件，只能在Ubuntu i686平台上使用。如果你使用其他平台，请通过源代码编译的方式得到SGUClient的二进制文件。<br>
无论如何，你需要先获取SGUClient的最新源代码。推荐使用Git：<br>
```Bash
git clone https://github.com/dafeiyoung/sguclient.git
```

### 二. 安装依赖
SGUClient只有2个依赖：`libpcap`和`pthread`，并且对它们的版本没有特殊要求。<br>
一般来说，Ubuntu里已经安装了pthread，你只需要安装libpcap即可。
```Bash
sudo apt-get update
sudo apt-get install libpcap-dev
```

### 三. 编译SGUClient（可选）
cd进入SGUClient Linux版本的目录
```Bash
cd sguclient-linux
```
此时目录结构应该如下图所示：<br>
![SGUClient Linux源代码目录结构](https://raw.githubusercontent.com/wiki/dafeiyoung/sguclient/wiki-pictures/ls.png)
<br>然后使用`sudo make install`即可完成编译并安装。<br>
```Bash
sudo make install
```
编译过程如下图所示：<br>
![SGUClient编译](https://raw.githubusercontent.com/wiki/dafeiyoung/sguclient/wiki-pictures/make.png)

### 四. 查看有线网卡名
准备步骤：请事先给你电脑的 `有线网卡` 填好韶关学院学校分配的内网IPv4地址（一般是192.168开头）。具体步骤请自行百度。并且插好网线（指的是学校宿舍墙上的网线），确保网络物理连接已经完备。**`请注意：若不填或错填IP地址，SGUClient将无法工作！`**<br>
然后查看你的有线网卡名。可以使用`ifconfig`命令。<br>
如下图，`enp8s0`就是我的有线网卡名（你的不一定是这个，请不要照抄）。
![查看有线网卡名](https://raw.githubusercontent.com/wiki/dafeiyoung/sguclient/wiki-pictures/ifconfig.png)
<br>P.S. 看准IP地址就不会认错！


### 五. 运行
在任意位置打开终端，输入`sudo sguclient`（如果是直接使用二进制文件，则先切换到二进制文件所在目录sguclient/sguclient-linux，然后输入`sudo ./sguclient`命令）可看到`Error: NO Username or Password promoted.`，则表示SGUClient已经成功安装。<br>
接下来调用SGUClient进行校园网拨号认证。使用以下命令调用SGUClient：
```Bash
sudo sguclient -u 内网账号 -p 内网密码 -i 运营商类型 --device 有线网卡名 --ip 内网IPv4地址 --random
```
具体说明：