由于NodeJS环境的安装比较简单，就不在多赘述。并且网上的教程也很多，可以多多参考一下教程。因为语言嘛，就是拿来使用的，不需要你去开发这个语言。
下面的所有操作都是假设你已经安装好了NodeJS环境了。

Express是NodeJs的一个好伙伴，Express是一个MVC框架。

当然，在使用NodeJs进行Web服务开发的时候，你完全可以自己使用NodeJs写一个Web Server，然后实现各种Http的相关协议。但是，古语说的好啊“不要重复造轮子”，既然已经有了Express这么好轮子，你为什么还要自己在造一个新的轮子呢，难道Express不能满足你的需求，比如功能上或者性能上等，如果真的这样的话，你就有必要自己写一个框架了。但是我认为对于咱们一般的码农来说，写一个这样的框架成本肯定太高了，而且Express几乎能够满足咱们的需求的。

所以，不扯淡了，开始写Express搭建Web项目的过程吧~毕竟咱是一个普通的码农。

# 首先，要使用express 命令来创建项目，就首先需要安装npm Express

在命令行中使用下面的命令安装Express模块（安装为全局的 -g）：

`npm install -g express`

执行命令结果如下图，npm会自动去网上下载express，然后进行安装：

`npm http GET https://registry.npmjs.org/express
npm http 200 https://registry.npmjs.org/express
npm http GET https://registry.npmjs.org/express/-/express-4.10.4.tgz
npm http 200 https://registry.npmjs.org/express/-/express-4.10.4.tgz
npm http GET https://registry.npmjs.org/content-disposition/0.5.0
npm http GET https://registry.npmjs.org/depd
npm http GET https://registry.npmjs.org/accepts
npm http GET https://registry.npmjs.org/finalhandler/0.3.2
npm http GET https://registry.npmjs.org/send/0.10.1
npm http GET https://registry.npmjs.org/qs/2.3.3
npm http GET https://registry.npmjs.org/range-parser
npm http GET https://registry.npmjs.org/type-is
npm http GET https://registry.npmjs.org/etag
npm http GET https://registry.npmjs.org/debug
npm http GET https://registry.npmjs.org/fresh/0.2.4
npm http GET https://registry.npmjs.org/cookie-signature/1.0.5
npm http GET https://registry.npmjs.org/cookie/0.1.2
npm http GET https://registry.npmjs.org/media-typer/0.3.0
npm http GET https://registry.npmjs.org/escape-html/1.0.1
npm http GET https://registry.npmjs.org/path-to-regexp/0.1.3
npm http GET https://registry.npmjs.org/merge-descriptors/0.0.2
npm http GET https://registry.npmjs.org/utils-merge/1.0.0
npm http GET https://registry.npmjs.org/methods/1.1.0
npm http GET https://registry.npmjs.org/vary
npm http GET https://registry.npmjs.org/on-finished
npm http GET https://registry.npmjs.org/proxy-addr
npm http GET https://registry.npmjs.org/parseurl
npm http GET https://registry.npmjs.org/serve-static
npm http 304 https://registry.npmjs.org/accepts
npm http 200 https://registry.npmjs.org/finalhandler/0.3.2
npm http 200 https://registry.npmjs.org/content-disposition/0.5.0
npm http GET https://registry.npmjs.org/finalhandler/-/finalhandler-0.3.2.tgz
npm http GET https://registry.npmjs.org/content-disposition/-/content-dispositio
n-0.5.0.tgz
npm http 200 https://registry.npmjs.org/qs/2.3.3
npm http GET https://registry.npmjs.org/qs/-/qs-2.3.3.tgz
npm http 200 https://registry.npmjs.org/depd
npm http 304 https://registry.npmjs.org/range-parser
npm http 200 https://registry.npmjs.org/send/0.10.1
npm http 304 https://registry.npmjs.org/type-is
npm http GET https://registry.npmjs.org/send/-/send-0.10.1.tgz
npm http 304 https://registry.npmjs.org/etag
npm http GET https://registry.npmjs.org/depd/-/depd-1.0.0.tgz
npm http 304 https://registry.npmjs.org/fresh/0.2.4
npm http 304 https://registry.npmjs.org/cookie-signature/1.0.5
npm http 304 https://registry.npmjs.org/cookie/0.1.2
npm http 304 https://registry.npmjs.org/media-typer/0.3.0
npm http 200 https://registry.npmjs.org/debug
npm http 304 https://registry.npmjs.org/escape-html/1.0.1
npm http GET https://registry.npmjs.org/debug/-/debug-2.1.0.tgz
npm http 304 https://registry.npmjs.org/merge-descriptors/0.0.2
npm http 304 https://registry.npmjs.org/utils-merge/1.0.0
npm http 304 https://registry.npmjs.org/methods/1.1.0
npm http 304 https://registry.npmjs.org/vary
npm http 304 https://registry.npmjs.org/on-finished
npm http 200 https://registry.npmjs.org/finalhandler/-/finalhandler-0.3.2.tgz
npm http 200 https://registry.npmjs.org/content-disposition/-/content-dispositio
n-0.5.0.tgz
npm http 304 https://registry.npmjs.org/proxy-addr
npm http 304 https://registry.npmjs.org/parseurl
npm http 304 https://registry.npmjs.org/serve-static
npm http 200 https://registry.npmjs.org/qs/-/qs-2.3.3.tgz
npm http 200 https://registry.npmjs.org/debug/-/debug-2.1.0.tgz
npm http 200 https://registry.npmjs.org/send/-/send-0.10.1.tgz
npm http 200 https://registry.npmjs.org/depd/-/depd-1.0.0.tgz
npm http GET https://registry.npmjs.org/serve-static/-/serve-static-1.7.1.tgz
npm http 304 https://registry.npmjs.org/path-to-regexp/0.1.3
npm http 200 https://registry.npmjs.org/serve-static/-/serve-static-1.7.1.tgz
npm http GET https://registry.npmjs.org/mime-types
npm http GET https://registry.npmjs.org/ee-first/1.1.0
npm http GET https://registry.npmjs.org/negotiator/0.4.9
npm http GET https://registry.npmjs.org/crc/3.2.1
npm http GET https://registry.npmjs.org/forwarded
npm http GET https://registry.npmjs.org/ipaddr.js/0.1.5
npm http GET https://registry.npmjs.org/destroy/1.0.3
npm http GET https://registry.npmjs.org/ms/0.6.2
npm http GET https://registry.npmjs.org/mime/1.2.11
npm http 304 https://registry.npmjs.org/mime-types
npm http 304 https://registry.npmjs.org/ee-first/1.1.0
npm http 304 https://registry.npmjs.org/negotiator/0.4.9
npm http 304 https://registry.npmjs.org/crc/3.2.1
npm http 304 https://registry.npmjs.org/forwarded
npm http 304 https://registry.npmjs.org/ipaddr.js/0.1.5
npm http 304 https://registry.npmjs.org/destroy/1.0.3
npm http 304 https://registry.npmjs.org/ms/0.6.2
npm http 304 https://registry.npmjs.org/mime/1.2.11
npm http GET https://registry.npmjs.org/mime-db
npm http 304 https://registry.npmjs.org/mime-db
express@4.10.4 C:\Users\Administrator\AppData\Roaming\npm\node_modules\express
├── merge-descriptors@0.0.2
├── utils-merge@1.0.0
├── escape-html@1.0.1
├── range-parser@1.0.2
├── fresh@0.2.4
├── cookie@0.1.2
├── finalhandler@0.3.2
├── cookie-signature@1.0.5
├── media-typer@0.3.0
├── vary@1.0.0
├── parseurl@1.3.0
├── serve-static@1.7.1
├── methods@1.1.0
├── content-disposition@0.5.0
├── path-to-regexp@0.1.3
├── depd@1.0.0
├── qs@2.3.3
├── on-finished@2.1.1 (ee-first@1.1.0)
├── debug@2.1.0 (ms@0.6.2)
├── proxy-addr@1.0.4 (forwarded@0.1.0, ipaddr.js@0.1.5)
├── send@0.10.1 (destroy@1.0.3, ms@0.6.2, mime@1.2.11)
├── etag@1.5.1 (crc@3.2.1)
├── type-is@1.5.3 (mime-types@2.0.3)
└── accepts@1.1.3 (negotiator@0.4.9, mime-types@2.0.3)`

# 下面再安装express-generator

要想使用express自动创建项目，还需要安装express-generator，使用如下命令进行安装：

`npm install -g express-generator`

结果与上面类似，不再列出来喽

# 好的，现在已经可以来创建项目了

## 1. 新建项目目录

`mkdir brotherservice`
`cd brotherservice`

## 2. 生成项目
使用下面的命令创建项目，express默认使用jade模板，咱们这里选择用ejs，这个好像更加仅仅jsp语法，并且看网上说如果仅仅是数据填充的话，ejs也足够满足了。

`express --ejs --css stylus`
