
# 本地机器环境准备

## windows 系统下基础环境

1. 安装docker desktop
下载Docker Desktop Installer，安装最新版docker desktop。 windows 10 版本需要启用 Hyper-V ，安装配置流程可参考在线文档https://zhuanlan.zhihu.com/p/441965046

2. 安装 Power Shell
之后的脚本需要在Power Shell 中执行

3. 安装python = 3.9.16

4. git 要配置一下不要进行换行符修改

`git config --global core.autocrlf false`

## mac系统基础环境

1. 安装docker desktop

## linux系统基础环境

1、安装docker/docker-compose


# 本地调试

参考视频：https://cube-studio.oss-cn-hangzhou.aliyuncs.com/video/dev.mp4

## 镜像构建（可忽略）

```
构建基础镜像（包含基础环境）
docker build --network=host -t ccr.ccs.tencentyun.com/cube-studio/kubeflow-dashboard:base-python3.9 -f install/docker/Dockerfile-base .

使用基础镜像构建生产镜像
docker build --network=host -t ccr.ccs.tencentyun.com/cube-studio/kubeflow-dashboard:2026.11.01 -f install/docker/Dockerfile .

构建frontend镜像
docker build --network=host -t ccr.ccs.tencentyun.com/cube-studio/kubeflow-dashboard-frontend:2026.11.01 -f install/docker/dockerFrontend/Dockerfile .
```

## 镜像拉取(如果你不参与开发可以直接使用线上镜像)
```
docker pull ccr.ccs.tencentyun.com/cube-studio/kubeflow-dashboard:2026.11.01
docker pull ccr.ccs.tencentyun.com/cube-studio/kubeflow-dashboard-frontend:2026.11.01
```

## deploy myapp (docker-compose)

注意：前后端代码生产环境均在容器中运行。

后端开发调试：代码通过挂载，在本机ide中修改，在docker-compose中运行调试，debug模式自动热更新。
前端调试：大部分功能在本机ide开发调试即可，支持热更新。完整的平台前端调试需要本地ide开发完成后打包编译为静态文件，也可以在docker中编译成静态文件，在docker-compose中运行验证，不同于后端，这种docker中调试的话前端不支持热更新。
后端调试：只调后端也需要先构建前端静态文件，否则本地通过页面登录和调试接口会白屏/404，具体见下文"构建前端静态文件（后端开发也需要）"。

#### 本地后端python代码开发

需要安装下面的环境包, python 3.9.16

```bash
pip3 install --upgrade setuptools pip 
pip3 install -r requirements.txt
```
或者使用conda
```bash
conda create -y -n cube-studio python=3.9
source activate cube-studio
conda config --append channels conda-forge
conda install --file requirements.txt
```
本地安装python包，避免本地打开代码时大量包缺失报错


#### 本地后端代码调试

需要在docker-compose运行调试，通过日志进行debug，建议学习下pysnooper包的使用

docker-compose.yaml文件在install/docker目录下，这里提供了mac和linux版本的docker-compose.yaml。

本地开发的配置文件为`myapp/config.py`（平台配置）和`myapp/project.py`（消息推送、登录等可定制逻辑）。docker-compose已经把整个`myapp`目录挂载进容器的`/home/myapp/myapp/`，所以直接在本机ide中修改这两个文件即可生效，不需要单独挂载。

注意：线上k8s部署使用的是`install/kubernetes/cube/overlays/config/`下的config.py和project.py（通过kubeflow-dashboard-config这个configmap挂载覆盖容器内的同名文件），本地调试的配置修改不会影响线上，需要线上生效时记得同步修改。

1) debug backend
```
STAGE: 'dev'
docker-compose -f docker-compose.yml  up
```

部署以后，登录首页 会自动创建用户，绑定角色（Gamma）。

可根据自己的需求为角色授权。

注意：一种比较快捷的本地调试方式，是在后端的启动命令前加上sleep 1000000，然后docker-compose up -d起来以后，再`docker exec -it docker-myapp-1 bash`进入到后端命令行进行调试。

首次调试需要创建数据库和初始化。执行`/entrypoint.sh`

后续的调试可以直接执行`python myapp/run.py`

#### 构建前端静态文件（后端开发也需要）

前端容器 nginx 挂载的是宿主机 `myapp/static/appbuilder/frontend`（见 `docker-compose.yml` 中 frontend 服务的 volumes），而 `myapp/static/appbuilder/frontend`、`vison`、`visonPlus` 都在 `.gitignore` 中被忽略，新克隆的代码里没有这些静态文件。不构建的话，访问 `http://localhost/frontend/` 会白屏/404，后端开发无法通过页面登录和调试接口。`docker-compose up` 默认 `STAGE: 'dev'` 不会自动构建前端，需要手动执行一次。

首次 `docker-compose up` 启动后，进入后端容器执行（后端容器内已包含前端编译所需环境）：

```sh
# 容器名可通过 docker ps 查看，一般为 docker-myapp-1
docker exec -it docker-myapp-1 bash
# 构建前端主体
cd /home/myapp/myapp/frontend && npm install --force && npm run build
# 构建机器学习pipeline
cd /home/myapp/myapp/vision && npm install && npm run build
# 构建数据ETL pipeline
cd /home/myapp/myapp/visionPlus && yarn && npm run build
```

构建产物会直接输出到宿主机的 `myapp/static/appbuilder/{frontend,vison,visonPlus}`，前端 nginx 容器通过挂载立即可见，刷新页面访问 `http://localhost/frontend/` 即可。


2）本地连接k8s开发集群

需要先在k8s开发集群部署一遍CubeStudio，然后才能在本地连接并调度

![k8s配置](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/docs/image/localk8s.jpg)

3) 修改minio地址

将远端k8s上的kubeflow命名空间下的minio服务改为nodeport类型，然后修改myapp/config.py中的MINIO_HOST为minio服务的ip:nodeport

#### 前端页面本机开发和构建

前端代码可以在本机上开发调试  也 可以在容器内编译。如果你不是前端开发人员，建议使用容器内编译，这样你的电脑就不需要配置前端环境。

window 电脑前端开发：https://cube-studio.oss-cn-hangzhou.aliyuncs.com/video/window-frontend-dev.mp4

#### 前端代码目录

- `myapp/frontend` 主要前端项目文件
- `myapp/vision` 流程图（AI pipeline）
- `myapp/visionPlus` 流程图（数据ETL pipeline）

项目资源打包：
```
开发环境要求：
node: 16.15.0+
npm: 6.14.8+

包管理（建议使用yarn）：
yarn: npm install yarn -g

```

#### 纯前端开发（本地）

注意：本地前端开发，需要docker-compose先在本地启动cube前后端。

##### 环境准备

- https://nodejs.org/en/download/ 进入nodejs官网，选择下载LTS长期支持版本
- 然后在官网下载安装好LTS版本之后，输入`npm install -g n`安装node版本管理器（ https://www.npmjs.com/package/n ），最后输入`n 16.15.0`将node版本切换至16.x
- https://github.com/nodejs/Release 这里可以找到16.x等往期版本


### frontend 主体前端

代码目录 `myapp/frontend`

1、 前端配置代理

在前端目录下的`src`里都有一个`setupProxy.js`文件，这个就是用来配置代理转发的，将`target`字段的内容改成已有服务的地址，改完之后重新启动一下前端项目即可生效

2、前端启动

 -  `cd myapp/frontend` 进入目录
 - `npm run start` 进入调试模式。
 - - 首次进入  http://localhost:3000/login?username=admin&login_url=http://localhost:3000/frontend/  跳转后页面可直接关闭
 - - 后面可直接进入 前端 http://localhost:3000/frontend/

### vision 任务流编排

代码目录 `myapp/vision`

1、 前端配置代理

在前端目录下的`src`里都有一个`setupProxy.js`文件，这个就是用来配置代理转发的，将`target`字段的内容改成已有服务的地址，改完之后重新启动一下前端项目即可生效

2、前端启动
 -  `cd myapp/vision` 进入目录
 - `npm run dev` 进入调试模式。
 - - 首次进入  http://localhost:3000/login?username=admin&login_url=http://localhost:3000/frontend/  跳转后页面可直接关闭
 - - vision启动 首页访问地址：http://localhost:3000/#/home/   或者某个pipeline的id， http://localhost:3000/?pipeline_id=1#/

### visionPlus 任务流编排

代码目录 `myapp/visionPlus`

1、 前端配置代理

在前端目录下的`src`里都有一个`setupProxy.js`文件，这个就是用来配置代理转发的，将`target`字段的内容改成已有服务的地址，改完之后重新启动一下前端项目即可生效

2、前端启动
 -  `cd myapp/visionPlus` 进入目录
 - `npm run dev` 进入调试模式。
 - - 首次进入  http://localhost:3000/login?username=admin&login_url=http://localhost:3000/frontend/  跳转后页面可直接关闭
 - - visionPLus启动访问地址：http://localhost:3000/?scenes=etl_pipeline&pipeline_id=1




#### 前端容器内编译

docker-compose启动前后端，进入后端容器。(后端容器包含前端编译所需环境)
```sh
# 初始化安装可能会遇到依赖包的版本选择，直接回车默认即可
如果本地环境有偏差，可以在容器内进行构建，参考entrypoint.sh中的构建命令
# 构建前端主体
cd /home/myapp/myapp/frontend && npm install && npm run build
# 构建机器学习pipeline
cd /home/myapp/myapp/vision && npm install && npm run build
# 构建数据ETL pipeline
cd /home/myapp/myapp/visionPlus && yarn && npm run build
```
输出路径：`myapp/static/appbuilder/frontend`（主体前端）、`myapp/static/appbuilder/vison`（机器学习pipeline）、`myapp/static/appbuilder/visonPlus`（数据ETL pipeline）

## 前后端镜像升级

### 前端镜像升级

在项目根目录下执行下面命令：其中xx.xx.xx/xx/是你的镜像仓库地址
```
docker build --network=host -t xx.xx.xx/xx/kubeflow-dashboard-frontend:xx -f install/docker/dockerFrontend/Dockerfile .
```
然后线上infra命令空间修改kubeflow-dashboard-frontend的deployment的镜像名换为你自己构建的

![在这里插入图片描述](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/docs/csdn_image/c9c8665aba0844f088416b776b10a1d4.png)

### 后端镜像升级

在项目根目录下执行下面命令：其中xx.xx.xx/xx/是你的镜像仓库地址
```
docker build --network=host -t xx.xx.xx/xx/kubeflow-dashboard:xx -f install/docker/Dockerfile .
```
然后线上infra命令空间修改kubeflow-dashboard的deployment的镜像名换为你自己构建的

![在这里插入图片描述](https://cube-studio.oss-cn-hangzhou.aliyuncs.com/docs/csdn_image/3bbabe70cf954bb78b91331e113bf103.png)

## Q&A
1） 如果构建镜像过程中因为网络问题失败，可以通过新增pip国内镜像地址来解决。

在cube-studio/install/docker中新建pip.conf，输入以下内容: 
```
[global]
index-url = http://mirrors.aliyun.com/pypi/simple/
extra-index-url = https://mirrors.aliyun.com/pypi/simple/

[install]
trusted-host=mirrors.aliyun.com
```
然后在cube-studio/install/docker/Dockerfile-base中增加:

```
RUN pip config set global.index-url https://mirrors.aliyun.com/pypi/simple
```

2） 如果前端安装依赖失败，可以通过新增npm国内镜像来解决

npm配置镜像命令
```
npm config set registry https://registry.npmmirror.com
```

yarn配置镜像命令
```
yarn config set registry https://registry.npmmirror.com
```

3）windows 系统下执行pip3 install -r requirements.txt 失败

Power Shell 单独安装失败的部分，但要确保安装的版本号与requirements.txt保持一致，安装成功后再重新执行pip3 install -r requirements.txt

4）windows 环境，执行docker-compose报UnicodeDecodeError: 'gbk' codec问题
编码类型问题可参考 https://cloud.tencent.com/developer/article/1530430 修改本地文件 encoding.py  大概位置为：XXX\AppData\Local\Programs\Python\Python312\Lib\site-packages\pip\_internal\utils\encoding.py

5）windows 环境，执行docker-compose，报 Python——/usr/bin/env: ‘python(3)\r’: No such file or directory
原因：在Windows系统中，文本文件的行尾通常以回车符(CR)和换行符(LF)的组合表示（称为CRLF），而在Linux和Unix系统中，行尾仅以换行符(LF)表示。当你在Windows环境下编写或编辑Shell脚本，然后尝试在Linux系统上运行时，就可能会遇到这个问题。
解决方案： vscode 打开项目，全文搜索报错文本关键字，比如/usr/bin/env，打开对应文件，将VSCode 右下角的CRLF 切换为 LF 保存对应文件

6）windows 环境，打包visionPlus 编译过程报错
/myapp/visionPlus/.eslintrc 文件中 注释行："linebreak-style": ["error", "unix"]，取消注释行："linebreak-style": ["error", "windows"]
