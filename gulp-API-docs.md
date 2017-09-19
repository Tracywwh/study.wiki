

### gulp.src(globs[,options])
src方法是指定需要处理的源文件的路径。
globs:需要处理的源文件匹配符路径。类型(必填)：String or StringArray;
通配符路径匹配示例：
    “src/a.js":指定具体文件；
    "*":匹配所有文件  例：src/*.js (包含src下的所有js文件)
    “**”:匹配0个或多个子文件夹   例：src/**/*.js （包含src的0个或多个子文件夹下的js文件）
    "{}":匹配多个属性  例：src/{a,b}.js (包含a.js和b.js文件)  src/*.{jpg,png,gif} （src下的所有jpg/png/gif文件）
[![](https://github.com/Tracywwh/study/blob/master/images/gulp_api_01.png)](https://github.com/Tracywwh/study/blob/master/images/gulp_api_01.png)
