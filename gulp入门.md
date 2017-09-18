[参考文档]
安装过程：安装nodejs -> 全局安装gulp -> 项目安装gulp以及gulp插件 -> 配置gulpfile.js -> 运行任务

### 安装gulp
    1. npm install gulp -g --save
    (如果npm安装插件经常下载缓慢或出现异常的情况，我们可安装淘宝团队出得npmjs.org镜像来替换npm操作。
    npm install cnpm -g --registry=https://registry.npm.taobao.org)

    2.npm init 新建配置文件，对应输入相应内容(可留白)

### 安装gulp插件(gulp-less为例)
    1. 本地安装gulp：npm install gulp --save-dev
    2. 进入到项目文件下，安装npm install gulp-less --save-dev
    (全局安装gulp是为了执行gulp任务，本地安装gulp是为了调用gulp插件的功能)
    3. 新建gulpfile.js(放置于js文件中即可)