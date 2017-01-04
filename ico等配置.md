- 修改站点图标

站点图标存放在主题的`Source`目录下，已经默认为您准备了两张图片。您也可以自己设计站点LOGO。
您需要准备一张ico格式并命名为 *favicon.ico* ，请将其放入hexo目录的`source`文件夹，建议大小：32px X 32px。
您需要为苹果设备添加网站徽标，请命名为 *apple-touch-icon.png* 的图像放入hexo目录的“source”文件夹中，建议大小为：114px X 114px。
(有很多网站都可以在线生成ico格式的图片。)

- 显示分类下的文章数

打开主题配置文件themes/BlueLake/_config.yml，添加：
``` yml
show_category_count: true 
```

- 小屏幕显示侧边栏

`widgets_on_small_screens`——是否在小屏显示侧边栏，若`true`,则侧边栏挂件将显示在底部，`false`则不显示。

打开主题配置文件themes/BlueLake/_config.yml，添加：
``` yml
widgets_on_small_screens: true 
```

- 卜算子阅读次数统计

打开主题配置文件themes/BlueLake/_config.yml，添加：
``` yml
busuanzi: true
```
若设置为`true`将计算文章的阅读量(Hits)，并显示在文章标题下的`小手图标`旁。