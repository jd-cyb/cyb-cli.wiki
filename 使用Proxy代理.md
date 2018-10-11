# 使用Proxy代理

把请求代理转发到其他服务器，用于解决前端请求跨域，或使用其它服务器的MOCK数据。

## 开始使用

``` js
//cyb.config.js
module.exports = {
  proxy: {
    context: '/api',
    options: {
      target: 'http://www.example.org',
      changeOrigin: true
    }
  }
}
```

在使用塞伯坦CYB开发和测试过程中，当请求`http://localhost/api/foo/bar`时，会被转发到`http://www.example.org/api/foo/bar`。

## 高级使用(配置多个请求转发)

``` js
//cyb.config.js
module.exports = {
  proxy: [{
    context: '/api',
    options: {
      target: 'http://www.example.org',
      changeOrigin: true
    }
  },{
    context: '/mock',
    options: {
      target: 'http://mock.example.org:3000',
      changeOrigin: true
    }
  }]
}
```

> 塞伯坦CYB集成了`http-proxy-middleware`中间件，更多配置请参考：[https://github.com/chimurai/http-proxy-middleware/#core-concept](https://github.com/chimurai/http-proxy-middleware/#core-concept)

使用Proxy要求cyb-cli版本>=1.3.0。
