## 基本目录结构

``` bash
project
├── package.json             # 项目package文件，可以自行安装扩展npm功能包
├── cyb.config.js            # cyb功能配置文件
├── .babelrc                 # babel配置文件（可自行安装插件扩展配置）
├── webpack.config.js        # webpack配置文件（可选）
└── src                     
    ├── static               #（建议将静态资源部署到此目录）
    │   ├── fonts            
    │   ├── images           
    │   └── styles      
    │       └── 页面名称.{css,less,sass,styl}   # 必须在styles根目录入口样式才会被编译(可选的样式部署方式)
    └── views               
        ├── 页面名称          # 页面目录名
        │   ├── index.html   # 必须以index命名
        │   ├── index.js     # 必须以index命名
        │   ├── index.{css,less,sass,styl}     # 必须以index命名（可选的样式部署方式）
        │   └── folder       #可以自定义创建目录（用于存放模块级别的js/样式/字体/图片等，通过webpack的import方式引入）             
        └── public           # 公共文件目录（可选）
            └── folder       # 可以自定义创建目录（可选）
```

> 为了提高项目的功能扩展和可维护性，以上是工程框架建议的文件开发结构，每个项目团队可以根据团队情况，自行规划统一的详细的目录结构。

::: tip 目录规则
- `src` 源码目录（必须）
- `src/views` 逻辑代码存放目录（必须）
- `src/views/页面名称` 存放以页面为单位的前端资源
- `src/views/页面名称/index.html` 页面html（必须以index命名）
- `src/views/页面名称/index.js` 页面脚本（必须以index命名）
:::

## HTML模板

``` html
<!DOCTYPE HTML>
<html>

<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
  <meta name="renderer" content="webkit">
  <meta name="viewport" content="initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="apple-mobile-web-app-capable" content="no" />
  <meta name="format-detection" content="telephone=no">
  <title>页面标题</title>
  <meta name="keywords" content="" />
  <meta name="description" content="" />
  <meta name="author" content="" />
  <!-- inject:vendor:css -->
  <!-- endinject -->
  <!-- inject:common:css -->
  <!-- endinject -->
  <!-- inject:page:css -->
  <!-- endinject -->
</head>

<body>
  <!--  html代码-start  -->

  <!--  html代码-end/  -->
  <!-- inject:vendor:js -->
  <!-- endinject -->
  <!-- inject:common:js -->
  <!-- endinject -->
  <!-- inject:page:js -->
  <!-- endinject -->
</body>

</html>
```

::: tip HTML模板规则
- 样式在顶部，脚本在底部
- `<!-- inject:vendor:css -->` 第三方框架库样式
- `<!-- inject:common:css -->` 项目公共样式
- `<!-- inject:page:css -->` 本页面样式
- `<!-- inject:vendor:css -->` 第三方框架库脚本
- `<!-- inject:common:css -->` 项目公共脚本
- `<!-- inject:page:css -->` 本页面脚本
:::
