# 安装淘宝镜像
```
npm install -g cnpm --registry=https://registry.npm.taobao.org
cnpm install [name]
```

# package.json详解
|字段|类型|描述|用法|其他
|-|-|-|-|-|
|name|string|包名|||
|version|string|包的版本|||
|keywords|string|包的关键词更利于npm search|||
|homepage|string|项目网址|||
|bugs|object|问题追踪|{url: "", email: ""}|eg:git的issue模块|
|files|string,array|忽略的文件和(.npmignore or .gitignore)一样|||
|main|string|出口文件|||
|bin|object|cli|{ "myapp" : "./cli.js" }  /usr/local/bin/myapp||
|repository|object|仓库地址|{"type": "git", "url" : "https://github.com/npm/npm.git"}||
|scripts|object|npm-scripts|npm run xxx||
|dependencies|object|生产依赖|npm install xxx --save|项目生产所依赖的包|
|devDependencies|object|开发环境依赖|npm install xxx --save-dev|构建工具，编译工具，服务等依赖|
|optionalDependencies|object|可选依赖|npm install xxx --save-optional|安装失败不影响npm继续安装|
|peerDependencies|object|对等的依赖||兼容性依赖|
|bundledDependencies|object|发布包时同时打包的其他依赖||
|config|object|环境配置|{ "port" : "8080" }|process.env.npm_package_config_port|

# npm包发布
npm官网注册账号[https://www.npmjs.com/](https://www.npmjs.com/)
##### npm 注册  
```
npm adduser
```
##### 查询或者登陆别的用户命令
```
$ npm whoami
$ npm login
```
##### npm module 发布
```
npm publish
```
这里有时候会遇到几个问题,问题1：
```
npm ERR! no_perms Private mode enable, only admin can publish this module:
```
设为淘宝镜像的小伙伴把镜像 设置成原来的镜像
```
npm config set registry=http://registry.npmjs.org
```

# 版本格式

```
{ "dependencies" :
  { "foo" : "1.0.0 - 2.9999.9999"
  , "bar" : ">=1.0.2 <2.1.2"
  , "baz" : ">1.0.2 <=2.3.4"
  , "boo" : "2.0.1"
  , "qux" : "<1.0.0 || >=2.3.1 <2.4.5 || >=2.5.2 <3.0.0"
  , "asd" : "http://asdf.com/asdf.tar.gz"
  , "til" : "~1.2"
  , "elf" : "~1.2.3"
  , "two" : "2.x"
  , "thr" : "3.3.x"
  }
}
```
```
* version 完全匹配
* > version 大于这个版本
* >=version 大于或等于这个版本
* <version
* <=version
* ~version 非常接近这个版本
* ^version 与当前版本兼容
* 1.2.x X代表任意数字，因此1.2.1, 1.2.3等都可以
* http://... Unix系统下使用的tarball的URL。
* 任何版本都可以
* ""任何版本都可以
* version1 - version2  等价于 >=version1 <=version2.
* range1 || range2 满足任意一个即可
* git... Git地址
* user/repo
```
