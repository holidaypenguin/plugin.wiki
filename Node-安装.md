### 一、Linux 安装
> nodejs的安装通常有两种方式，不少人在使用编译好的文件安装nodejs的时候出现了不少问题，下面小编就给大家介绍下Linux安装nodejs的三种方法，感兴趣的朋友可以来了解下。


　　首先去官网下载代码，这里一定要注意安装分两种，一种是Source Code源码，一种是编译后的文件。我就是按照网上源码的安装方式去操作编译后的文件，结果坑了好久好久。
　　注意看好你下载的是什么文件！！！对应的安装方式不同。下载地址如下：
https://nodejs.org/en/
http://nodejs.cn/
####Linux安装Nodejs的三大方法
#####　　（一） 编译好的文件
>　　简单说就是解压后，在bin文件夹中已经存在node以及npm，如果你进入到对应文件的中执行命令行一点问题都没有，不过不是全局的，所以将这个设置为全局就好了。

    cd node-v0.10.28-linux-x64/bin
    ls
    ./node -v
　　这就妥妥的了，node文件夹具体放在哪，叫什么名字随你怎么定。然后设置全局：

    ln -s /home/kun/mysofltware/node-v0.10.28-linux-x64/bin/node /usr/local/bin/node
    ln -s /home/kun/mysofltware/node-v0.10.28-linux-x64/bin/npm /usr/local/bin/npm
　　这里`/home/kun/mysofltware/`这个路径是你自己放的，你将node文件解压到哪里就是哪里。
#####　　（二）通过源码编译
>　　这种方式你下载的文件是Source code，较为麻烦。

    # tar xvf node-v0.10.28.tar.gz
    # cd node-v0.10.28
    # ./configure
    # make
    # make install
    # cp /usr/local/bin/node /usr/sbin/
　　查看当前安装的Node的版本
    # node -v
    v0.10.28
#####　　（三）apt-get
　　还有一种就是shell提示的apt-get方式，强烈不推荐。
    sudo apt-get install nodejs
    sudo apt-get install npm
　　上面就是Linux安装Nodejs的方法介绍了，三种方法都能够安装Nodejs，使用源码安装是最简单的方法，而后面两种较为麻烦，不是很推荐。


下载地址
https://nodejs.org/dist/v4.2.0/
https://nodejs.org/dist/v4.2.1/
https://nodejs.org/dist/v4.2.2/
https://nodejs.org/dist/v4.2.3/
https://nodejs.org/dist/v4.2.4/
https://nodejs.org/dist/v4.2.5/
https://nodejs.org/dist/v4.2.6/

https://nodejs.org/dist/v4.3.0/
https://nodejs.org/dist/v4.3.1/
https://nodejs.org/dist/v4.3.2/

https://nodejs.org/dist/v4.4.0/
https://nodejs.org/dist/v4.4.1/
https://nodejs.org/dist/v4.4.2/
https://nodejs.org/dist/v4.4.3/

https://nodejs.org/dist/v0.12.13/


### 二、Mac 安装
暂无

### 三、Windows 安装


#### 通过官网安装包安装
>直接登录[Node.js官网](https://nodejs.org/)点击“install”下载安装。（这种安装方式虽然简单，但不够灵活，如果你打算长期研究node，推荐使用第二种安装方式） 

*安装过程中node将自动创建环境变量，可直接在终端中执行node命令操作，输入node -v，打印node版本号即代表安装成功。*

#### 通过安装工具nvmw安装
>nvm，它是Linux下的一个Node版本管理工具，我们可以使用它来方便的安装/切换node版本，nvwm相当于nvm的Windows移植版。
>当我们想尝鲜新版本或在其他版本（例如io,js）间切换时，通过nvwm就显得非常方便了。

1. 首先我们需要从GitHub上获取[nvmw](https://github.com/cnpm/nvmw)

        git clone https://github.com/cnpm/nvmw.git

  设置nvmw环境变量手动将`nvmw目录`加入到你的`PATH`环境变量中，下面我们可以直接在cmd中使用nvmw了 。

2. 安装node
>由于网络原因，从原始地址下载node会比较缓慢，可以通过设置nvmw环境变量为国内镜像节点加快下载速度。通过设置阿里镜像，整个下载安装过程是十分迅速的。

        set "NVMW_NODEJS_ORG_MIRROR=https://npm.taobao.org/mirrors/node"     :: 设置node镜像
        set "NVMW_IOJS_ORG_MIRROR=https://npm.taobao.org/mirrors/iojs"     :: 设置iojs镜像
        set "NVMW_NPM_MIRROR=https://npm.taobao.org/mirrors/npm"     :: 设置npm镜像

  安装最新版本node `nvmw install node`出现如下情况

![图1](http://upload-images.jianshu.io/upload_images/2530160-795cdfc7b15bcaa3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

  解决办法如下：
![图2](http://upload-images.jianshu.io/upload_images/2530160-bdbb71c66b663dcf.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)




有时出现302错误，解决方法nvmw.bat做图3和图4切换。

![图3](http://upload-images.jianshu.io/upload_images/2530160-d3cbbd900834a21e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![图4](http://upload-images.jianshu.io/upload_images/2530160-53b884a2ade206bf.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


安装其他版本：`nvmw install v0.10.21`
安装其他版本：`nvmw install v0.12.6`
查看当前node版本：`nvmw ls`
切换node版本：
![Paste_Image.png](http://upload-images.jianshu.io/upload_images/2530160-6bf182f5054d6f44.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


##### 配置

> node安装成功后nvmw虽然会自动为新版本创建环境变量，但仅针对当前命令窗口有效，因此我们依然需要去手动配置node环境变量。

#### nvm-window
https://github.com/coreybutler/nvm-windows
https://github.com/coreybutler/nvm-windows/releases
可以exe文件安装，方便使用（**推荐方法**）


#### NPM

> NPM是随同NodeJS一起安装的包管理工具，能解决NodeJS代码部署上的很多问题，常见的使用场景有以下几种：

* 允许用户从NPM服务器下载别人编写的第三方包到本地使用。
* 允许用户从NPM服务器下载并安装别人编写的命令行程序到本地使用。
* 允许用户将自己编写的包或命令行程序上传到NPM服务器供别人使用。

>由于新版的nodejs已经集成了npm，所以之前npm也一并安装好了。同样可以使用cmd命令行输入”npm -v”来测试是否成功安装。


##### CNPM
> 淘宝 NPM 镜像，你可以用此代替官方版本(只读)，同步频率目前为 **10分钟** 一次以保证尽量与官方服务同步。
[CNPM](https://npm.taobao.org/)


1. 使用我们定制的 [cnpm](https://github.com/cnpm/cnpm) (gzip 压缩支持) 命令行工具代替默认的 npm
        npm install -g cnpm --registry=https://registry.npm.taobao.org

2. 直接通过添加 npm参数 alias 一个新命令 
        alias cnpm="npm --registry=https://registry.npm.taobao.org \
                    --cache=$HOME/.npm/.cache/cnpm \
                    --disturl=https://npm.taobao.org/dist \
                    --userconfig=$HOME/.cnpmrc"
        # Or alias it in .bashrc or .zshrc
        $ echo '\n#alias for cnpm\nalias cnpm="npm --registry=https://registry.npm.taobao.org \
            --cache=$HOME/.npm/.cache/cnpm \ 
            --disturl=https://npm.taobao.org/dist \ 
            --userconfig=$HOME/.cnpmrc"' >> ~/.zshrc && source ~/.zsh