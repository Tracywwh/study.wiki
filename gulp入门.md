[参考文档](http://www.ydcss.com/archives/18)

安装过程：安装nodejs -> 全局安装gulp -> 项目安装gulp以及gulp插件 -> 配置gulpfile.js -> 运行任务

### 安装gulp
    1. npm install gulp -g --save
    (如果npm安装插件经常下载缓慢或出现异常的情况，我们可安装淘宝团队出得npmjs.org镜像来替换npm操作。
    npm install cnpm -g --registry=https://registry.npm.taobao.org)

    2.npm init 命令行新建配置文件，对应输入相应内容(可留白) ； 手动新建package.json文件可存放在项目根目录下。

### 安装gulp插件(gulp-less为例)
    1. 本地安装gulp：npm install gulp --save-dev(使用gulp -v 查看版本号)
    2. 进入到项目文件下，安装npm install gulp-less --save-dev
    (全局安装gulp是为了执行gulp任务，本地安装gulp是为了调用gulp插件的功能)
    3. 新建gulpfile.js(放置于nodel_module同级)
    4. 执行
       说明：gulp 任务名称; 
       编译less：gulp testLess;
       当执行gulp default 或 gulp 将会调用default任务里的所有任务['testLess']

> 手动新建gulpfile.js的内容如下：<br>
> //导入工具包 require('node_modules里对应模块')<br>
> var gulp = require('gulp'), //本地安装gulp所用到的地方<br>
> &nbsp; &nbsp; &nbsp; &nbsp;less = require('gulp-less');<br>
>  
> //定义一个testLess任务（自定义任务名称）<br>
> gulp.task('testLess', function () {<br>
>  &nbsp; &nbsp; &nbsp; &nbsp;gulp.src('src/less/index.less') //该任务针对的文件<br>
>  &nbsp; &nbsp; &nbsp; &nbsp;.pipe(less()) //该任务调用的模块<br>
>   &nbsp; &nbsp; &nbsp; &nbsp;.pipe(gulp.dest('src/css')); //将会在src/css下生成index.css，路径需谨慎<br>
> });<br>
>  
> gulp.task('default',['testLess']); //定义默认任
>
> //gulp.task(name[, deps], fn) 定义任务  name：任务名称 deps：依赖任务名称 fn：回调函数<br>
> //gulp.src(globs[, options]) 执行任务处理的文件  globs：处理的文件路径(字符串或者字符串数组) <br>
> //gulp.dest(path[, options]) 处理完后文件生成路径<br>