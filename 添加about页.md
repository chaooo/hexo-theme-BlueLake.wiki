在根目录下打开命令行窗口，生成一个about页面：
``` bash
hexo new page 'about'
```
打开打开主题配置文件`themes/BlueLake/_config.yml`，补全关于我页面的详细信息：
``` yml
# About page 
about:
  photo_url: ## 头像的链接地址
  email: ## 个人邮箱 
  weibo_url: ## 微博主页链接地址
  weibo_name: ## 微博用户名 
  github_url: ## github主页链接地址
  github_name: ## github用户名
```
- 当然您也可以自定义重新布局about页面，只需要修改`layout/page.jade`模板就好。