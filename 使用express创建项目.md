由于NodeJS环境的安装比较简单，就不在多赘述。并且网上的教程也很多，可以多多参考一下教程。因为语言嘛，就是拿来使用的，不需要你去开发这个语言。
下面的所有操作都是假设你已经安装好了NodeJS环境了。

Express是NodeJs的一个好伙伴，Express是一个MVC框架。

当然，在使用NodeJs进行Web服务开发的时候，你完全可以自己使用NodeJs写一个Web Server，然后实现各种Http的相关协议。但是，古语说的好啊“不要重复造轮子”，既然已经有了Express这么好轮子，你为什么还要自己在造一个新的轮子呢，难道Express不能满足你的需求，比如功能上或者性能上等，如果真的这样的话，你就有必要自己写一个框架了。但是我认为对于咱们一般的码农来说，写一个这样的框架成本肯定太高了，而且Express几乎能够满足咱们的需求的。

所以，不扯淡了，开始写Express搭建Web项目的过程吧~毕竟咱是一个普通的码农。

# 1. 安装npm Express

在命令行中使用下面的命令安装Express模块（安装为全局的 -g）：

`npm install -g express`

执行命令结果如下图，npm会自动去网上下载express，然后进行安装,本来列出来结果的，可是感觉影响美观，没有化妆漂亮，所以，就不要了，这叫宁缺毋滥，哈哈。你自己安装以后，可以看看打印出来的东西。

# 2. 安装express-generator

要想使用express自动创建项目，还需要安装express-generator，使用如下命令进行安装：

`npm install -g express-generator`

结果与上面类似，不再列出来喽

# 3. 创建项目

## 1. 新建项目目录

`mkdir brotherservice`

`cd brotherservice`

## 2. 生成项目
使用下面的命令创建项目，express默认使用jade模板，咱们这里选择用ejs，这个好像更加仅仅jsp语法，并且看网上说如果仅仅是数据填充的话，ejs也足够满足了。

`express --ejs --css stylus`

其执行结果如下：

`create : .`

`create : ./package.json`

`create : ./app.js`

`create : ./public`

`create : ./public/javascripts`

`create : ./public/images`

`create : ./public/stylesheets`

`create : ./public/stylesheets/style.styl`

`create : ./views`

`create : ./views/index.ejs`

`create : ./views/error.ejs`

`create : ./routes`

`create : ./routes/index.js`

`create : ./routes/users.js`

`create : ./bin`

`create : ./bin/www`

`install dependencies:`

`  $ cd . && npm install`


`run the app:`

`  $ DEBUG=test ./bin/www`

express会直接创建一个完整的项目模板，当然，需要哪些东西是自己定制的。

## 3. 安装项目

目录结构不再一一介绍，自己可以去网上查一下，单独说一下package.json这个文件，这个相当于一个配置文件，可以在这里面配置自己需要的模块。
配置完成后，在本项目根目录下执行 `npm install` 这个命令，npm会安装本项目，其实是去网上下载在package.json中配置的模块。执行结果又省略了吧

## 4. 执行项目

此时，一个基本的web项目已经搭建完毕了，项目可以运行一下项目。执行 `npm start`这个命令就直接可以运行这个项目，记住**是不需要再向java一样有个汤姆猫那样的web server了，因为nodejs自己搞定了，关于服务器的设置在./bin/www文件中**，在浏览器中输入http://localhost:3000/ 便可以看到 **Express Welcome to Express** 这样的提示了，说明已经安装成功了，一个项目就这样就ok了。

**提示：**
这样运行项目，当进行修改以后，项目是不会自动加载的，这在进行开发的时候是很不方便的，这时候就要清楚来nodemon兄弟了，首先就是使用下面的命令来进行安装nodemon：

`npm install -g nodemon`

然后直接使用 `nodemon app.js` 来运行项目就可以了，这样当你进行改动的时候，server会自动重启，加载新的修改。

好了，整个也就到此为止了，希望小伙伴们可以理解，如果有什么不对的或者不理解的地方可以提出来，咱么一起进行BrainStorm。

