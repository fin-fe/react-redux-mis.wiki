
# react-redux-mis 仅供学习参考

------
## 开发部署
### 安装nodejs
```
  jumbo install nodejs
```
### 全局安装fis3
```
 npm install -g fis3
```
###部署运行
linux命令行执行：
```javascript
git clone https://github.com/fin-fe/react-redux-mis.git
cd  react-redex-mis
npm install
npm run dev
```
##目录结构
```javascript
.
├── fis-conf.js  //fis的配置文件
├── index.html  //入口html
├── modules  //业务模块
│   ├── actions  //redux的actions
│   ├── api //与server交互的api定义
│   ├── components //木偶组件
│   ├── constants //常量，action变量以及filter的常量
│   ├── containers //容器组件
│   ├── index.jsx //入口js
│   ├── reducers //redex 的reducers
│   ├── router  //redex 的router
│   └── store   //redex 的store
├── node_modules //通过npm安装的插件及依赖库
├── package.json //npm依赖描述 当执行 npm install时，会从这个文件获取依赖
└── static  //公共的静态资源，并且不需要模块化的
    ├── index.css
    └── mod.js  //fis3进行模块化加载的js
```
##数据流
![](http://d.pcs.baidu.com/thumbnail/c3ad5c96849d18712cb36d9a57484b9e?fid=1448165658-250528-841158900739469&time=1460106000&rt=sh&sign=FDTAER-DCb740ccc5511e5e8fedcff06b081203-Cd1fNrInJB%2F9gs1ebJ4T3W0mYQA%3D&expires=8h&chkv=0&chkbd=0&chkpc=&dp-logid=2290282393724388264&dp-callid=0&size=c710_u400&quality=100)
##技术栈
![](http://d.pcs.baidu.com/thumbnail/5b0fbb6bb0bd5abe97a17509789528fd?fid=1448165658-250528-1089662372365625&time=1460106000&rt=sh&sign=FDTAER-DCb740ccc5511e5e8fedcff06b081203-KhE8N3on%2BQgX43zr0h7fe4ivyjU%3D&expires=8h&chkv=0&chkbd=0&chkpc=&dp-logid=2290290969706868844&dp-callid=0&size=c710_u400&quality=100)



