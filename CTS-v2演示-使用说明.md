源码网站在https://github.com/program-in-chinese/CTS. CTS全名"Chinese TypeScript".

### 1. 首先安装`ctsscript`:
```
$ npm install -g ctsscript
```
![111](https://user-images.githubusercontent.com/392497/50936353-2d209900-1424-11e9-80fa-a96a19b852d0.gif)

### 2. 安装两个vscode插件
@htwx 建议直接使用中文命名和说明, 比如"vscode拼音输入法"

- [CtsScript support for VSCode](https://marketplace.visualstudio.com/items?itemName=Htwx.ctsscript)
- [VsCode-PinyinInputMethod](https://marketplace.visualstudio.com/items?itemName=Htwx.vscpinyin)
@htwx 这个输入法插件是否可以单独运行? 它只能用在编辑`.cts`文件时吗?

可在vscode插件视图搜索"cts:
![222](https://user-images.githubusercontent.com/392497/50936534-e97a5f00-1424-11e9-9b5a-2d22fbc43426.gif)

### 3. 初始化项目
#### 创建配置文件
```
$ cts --init
```
生成`ctsconfig.json`配置文件. 可将"outDir"改为需要的输出目录, 如"./输出"
@htwx 这里提示信息仍为"Successfully created a **tsconfig**.json file", 应改为"ctsconfig.json"

创建一个"源码"目录, 可放置自己编写的cts源码文件

#### 安装专用类型文件
```
$ npm install @types-zh-cn/node
```

@htwx 此步骤是否必须? 目的是什么?

![3333](https://user-images.githubusercontent.com/392497/50937064-10d22b80-1427-11e9-8ce5-d35fbfad1f0b.gif)
