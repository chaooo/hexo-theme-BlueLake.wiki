# 安装与使用
## 1. 安装
您可以直接到[BlueLake发布页](https://github.com/chaooo/hexo-theme-BlueLake)下载，然后解压拷贝到`themes`目录下，修改配置即可。
不过我还是推荐使用`GIT`来checkout代码，之后也可以通过`git pull`来快速更新。

将主题安装到`/themes`目录下
``` bash
git clone https://github.com/chaooo/hexo-theme-BlueLake.git themes/BlueLake
```
BlueLake是基于`jade`和`stylus`写的，所以需要安装`hexo-renderer-jade`和`hexo-renderer-stylus`插件来渲染。
``` bash
$ npm install hexo-renderer-jade --save
$ npm install hexo-renderer-stylus --save
```

## 2. 启用

打开`根_config.yml`配置文件，找到theme字段，将其值改为`BlueLake`(先确认主题文件夹名称是否为BlueLake)。
``` yml
theme: BlueLake
```

## 3. 验证

首先启动 Hexo 本地站点，并开启调试模式：
``` bash
$ hexo s --debug
```
在服务启动的过程，注意观察命令行输出是否有任何异常信息，如果你碰到问题，这些信息将帮助他人更好的定位错误。 当命令行输出中提示出：`INFO  Hexo is running at http://0.0.0.0:4000/. Press Ctrl+C to stop.`
此时即可使用浏览器访问 `http://localhost:4000`，检查站点是否正确运行。

## 4. 更新

您可以直接`git pull`来更新主题。
``` bash
cd themes/BlueLake
git pull
```