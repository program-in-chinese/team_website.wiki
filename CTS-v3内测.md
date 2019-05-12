# 开发环境准备

VS Code 1.33.1下, 安装以下插件(搜索"htwx"):

@htwx 建议后两个插件名称改为中文
- [CtsScript 语言支持](https://marketplace.visualstudio.com/items?itemName=Htwx.ctsscript)
- [VsCode-code-Translation](https://marketplace.visualstudio.com/items?itemName=Htwx.code-translation)
- [VsCode-PinyinInputMethod](https://marketplace.visualstudio.com/items?itemName=Htwx.vscpinyin)

# 第一个项目
新建项目文件夹`0511_测试`，用VS Code打开此文件夹.

在命令行中，在`0511_测试`下，输入：
```
tsc - init
```

生成文件`tsconfig.json`, 在文件中的`compilerOptions`部分添加选项：
"cts": true

创建`问好.cts`文件. 输入以下内容：

**@htwx 这里无法调出内置输入法, 直接粘贴了**
```
函数 问好(那谁) {
  返回 "吃了么, " + 那谁;
}

变量 路人 = "打酱油的";

控制台.日志(路人);
文档.体.内部HTML = 问好(路人);
```

运行vsc命令"cts:构建"

@htwx 构建时报错:
```
> Executing task: cts -p /Users/xuanwu/work/cts-apps/0511_测试/tsconfig.json <

tsconfig.json(4,5): error TS5023: Unknown compiler option 'cts'.
../../../node_modules/@types/node/index.d.ts(6752,88): error TS2304: Cannot find name 'Symbol'.
问好.cts(1,7): error TS7006: Parameter '那谁' implicitly has an 'any' type.
问好.cts(7,1): error TS2304: Cannot find name '控制台'.
问好.cts(8,1): error TS2304: Cannot find name '文档'.
The terminal process terminated with exit code: 2
```
生成`问好.js`文件如下:
```
"use strict";
function 问好(那谁) {
    return "吃了么, " + 那谁;
}
var 路人 = "打酱油的";
控制台.日志(路人);
文档.体.内部HTML = 问好(路人);
```

