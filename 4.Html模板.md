## Html模板

```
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

**基本规则**

- 样式在顶部，脚本在底部
- `<!-- inject:vendor:css -->` 第三方框架库样式
- `<!-- inject:common:css -->` 项目公共样式
- `<!-- inject:page:css -->` 本页面样式
- `<!-- inject:vendor:css -->` 第三方框架库脚本
- `<!-- inject:common:css -->` 项目公共脚本
- `<!-- inject:page:css -->` 本页面脚本