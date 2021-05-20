# inlets作用
inlets 的目标是将局域网内部的本地服务（器）暴露到 Internet 上面去。

# 基本概念
1. 出口服务器(Server)：该服务器可以访问互联网，并且具有公网IP。可以通过公网IP访问该服务器。
2. 本地客户端(Client)：局域网内部的本地服务器。

# 需要的材料清单：
1. 出口服务器(Server)及公网IP
2. 本地客户端(Client)
3. inlets安装包（分为Windows、Linux、macOS，下载地址：[inlets开源地址](https://github.com/inlets/inlets/releases)）

# 安装
## Linux
> 方式一（Install to /usr/local/bin/ (recommended) ）：
>
> curl -sLS https://get.inlets.dev | sudo sh

> 方式二（Install to local directory）：
>
> curl -sLS https://get.inlets.dev | sh

使用以上命令安装时可能会报如下错误
> [root@wutl inlets]# curl -sLS https://get.inlets.dev | sudo sh <br/>
> curl: (7) Failed connect to raw.githubusercontent.com:443; 拒绝连接

可以通过修改/etc/hosts解决此问题
> 1. 查询真实IP，在https://www.ipaddress.com/ 查询raw.githubusercontent.com的真实IP。<br/>
> 2. 199.232.28.133 raw.githubusercontent.com

修改完成后再执行一次自动安装命令


使用以上办法如果安装还有问题的，则可以改为手动安装
### Linux手动安装inlets
1. 下载inlets
> curl -sSLf https://github.com/inlets/inlets/releases/download/3.0.1/inlets  --output ./inlets <br/>
或者 <br/>
> curl -sSLf https://github.com.cnpmjs.org/inlets/inlets/releases/download/3.0.1/inlets  --output ./inlets
>
> https://github.com.cnpmjs.org ，是github的加速地址，国内访问速度还是可以的，比raw.githubusercontent.com要快

然后加执行权限，移到bin目录下，方便其他用户直接使用
> chmod +x inlets <br/>
> mv inlets /usr/local/bin <br/>
> 以上均在root用户下执行，如不是root用户，需要用sudo命令执行

## macOS
> brew install inlets

## Windows
> Windows不用安装，直接去下载 [inlets.exe](https://github.com/inlets/inlets/releases)，拖入命令行就能使用
>
>类似于：C:\Users\wutl> C:\Users\wutl\Desktop\ [inlets.exe](https://github.com/inlets/inlets/releases)  server  ......

# 服务端开启并配置inlets（Linux）
> 1. export token=$(head -c 16 /dev/urandom | shasum | cut -d" " -f1)
>
> 如果提示没有tag shasum，可执行第2步，否则直接进行第3步
>
> 2. yum install perl-Digest-SHA
>
> 3. echo $token
>
> 4. inlets server --port=8888 --token="$token"
> 
> --port，端口号可根据需求指定，该端口号是用于后续公网访问用的。例如：http://公网IP:port
>
> --token，可随意指定(数字+字母)，例如--token=123456abcd，也可用上述步骤1生成随机码。主要是用于客户端和服务端出口节点进行身份验证，防止未经授权的访问 

> 上面的命令只能在前台运行，若想在后台运行，可使用如下命令：
>
> nohup inlets server --port=8888 --token=$token > nohup.log 2>&1 &

# 客户端开启并配置inlets（Linux）
> V3.0.0之前：
>
> inlets client  --**remote**=ws://**公网IP**:**公网port**  --upstream=http://**127.0.0.1**:**本地服务port**  --token=上文生成的token
>
> V3.0.0之后
>
> inlets client  --**url**=ws://**公网IP**:**公网port**  --upstream=http://**127.0.0.1**:**本地服务port**  --token 上文生成的token
>
> 如果上述命令执行报错，并且你对安全性要求不高的话，在结尾添加：**--insecure**。
> 
> 例如：inlets client  --**url**=ws://**234.19.91.110**:**18080**  --upstream=http://**127.0.0.1**:**80**  --token thisistoken --insecure

> 上面的命令只能在前台运行，若想在后台运行，可使用如下命令：
>
> nohup inlets client  --**url**=ws://**公网IP**:**公网port**  --upstream=http://**127.0.0.1**:**本地服务port**  --token 上文生成的token --insecure > nohup.log 2>&1 &

## Windows如何隐藏窗口
> 使用bat脚本
>
> 在bat脚本开头添加如下内容<br/>
> @echo off <br/>
> if "%1" == "h" goto begin <br/>
> mshta vbscript:createobject("wscript.shell").run("%~nx0 h",0)(window.close)&&exit <br/>
> :begin <br/>
> 你自己的脚本（C:\inlets\inlets.exe client --url=ws://234.19.91.110:18080 --upstream=http://127.0.0.1:80 --token=thisistoken --insecure） <br/>

# 扩展
### 1. 如果你本地有多个域名和多个服务需要代理,只需要更改--upstream参数即可，比如：
> inlets client \
>    --remote ws://**公网IP**:**公网port** \
>    --upstream=test1.example.com=http://127.0.0.1:8080,test2.example.com=http://127.0.0.1:9090

### 2. 注意防火墙和端口
所有机器都要允许inlets通过防火墙，否则会提示超时；
涉及到的端口号也都要在各自机器上放行。
### 3. TTL
默认情况下，inlets 是被配置为使用非加密隧道，这样的话就很容易受到攻击，我们可以启用 HTTPS 来进行通信，比如使用 Caddy。

# 其他相关文章
[inlets官方文档](https://github.com/inlets/inlets/blob/master/README_CN.md)

[「工具推荐」inlets —— 利用 WebSocket 隧道实现内网穿透](https://learnku.com/articles/39464)

[内网穿透工具ngrok和inlets，轻松将本地服务暴露到公网](https://dxysun.com/2021/01/31/nginxForInlets/)