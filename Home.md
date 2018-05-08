
花生技术部 > 平台简介 > 1_login.jpeg花生技术部 > 平台简介 > thispwd.jpeg花生技术部 > 平台简介 > applypermission.jpeg花生技术部 > 平台简介 > thispwdmail.jpeg花生技术部 > 平台简介 > admindopermission.jpeg
Hasan(哈桑)

自动化运维集成平台(初定)

date:  2018/2/24

author:  xiaofangliu

version:  v1.0

status:  未发布测试环境，未上线.

当前因还没有申请资源，可通过.

http://10.253.0.108:8080 查看平台设计（支持IE8以上浏览器版本）

 

前端设计（已设计，业务开发中）：

       前端代码独立运行如：http://127.0.0.1:8080；

       应用json API；

       前端使用es5以上js语法，应用vuejs2框架支持；

       应用ElementUI UI支持；目前设计如下：
   左侧目录树与浏览器URL及住页面标签联动，运维工具及平台化页面都可集成在hasan web中。

 

后台设计（已设计，业务开发中）：

       后台代码独立运行如：http://0.0.0.0:8000/；

       目前后端为Python 应用django框架；pep8语法及面向对象规范；

       后端可使用多种语言，提供json API 与前端交互即可。。。

 

运行环境：

       普通Linux服务器即可，运行后端需支持Python2.7以上语言环境；

       前台 、后台需独立的运行端口，可放置在一台服务器，只需要区分端口即可；

              前端代码运行需了解vuejs及其相关组件依赖，进行安装。并编译vue代码；

       后端Python运行在代码库中有相关依赖环境文件，按文件安装依赖环境；并需要supervisor 及 一些协程工具支持；最好需要virtualwapper 等Python 虚拟环境隔离等；

日志监控—（进行中）

目前未申请数据库使用本地文件存储；（进行中）

使用DjangoModel 表设计的数据库存储日志（未进行）

代码库使用规范（已完成）：

       使用公司内部代码库：

       1）在公司代码库中已经创建 hasan平台代码库，地址如下：

            --公司代码库地址：http://gitlab.huashenghaoche.com

    2）hasan 自动化平台地址：

    http: http://gitlab.huashenghaoche.com/devops_one/hasan.git
    ssh: git@gitlab.huashenghaoche.com:devops_one/hasan.git


    3）hasan代码库使用：

        切记不要直接修改 Master分支



        在hasan平台中提交代码，需要先创建自己的分支，并提交到hasan代码库中；

        原则上 Master为主运行分支。可根据发布情况 酌情合并分支；

        切记不要直接修改 Master分支

        切记不要直接修改 Master分支

 

运行资源申请（未进行，未设计）：

       因还未进行到此，后续还需完善。。。

       1）域名申请（未进行，未设计）

    -需要在公司dns中申请两个域名，分别用于测试及生产环境；

        

2)运行主机申请（未进行，未设计）

    -需要在公司 测试环境及线上生产环境机器中分别申请一台机器，用于运行hasan的测试及生产环境；

       3）数据库（未进行，未设计）

                     需数据库应用为两类：（未进行，未设计）

                    1）数据存储库表

                    2）日志存储库表

              使用Django Model 表设计（未进行，未设计）

              需要在公司测试机生成数据库环境中申请相应数据库；（未进行，未设计）

 

其他：

hasan（哈桑）名称-

hasan为中东地区 阿富汗 伊朗等地区的人物名称

