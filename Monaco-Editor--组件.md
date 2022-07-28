将 Monaco Editor 的 ESM 组件版本封装成了 Vue 组件，代码位于 `src/components/MonacoEditor/MonacoEditor.vue` 中。

## 引入 Monaco Editor

从 npm 安装：

```bash
npm install monaco-editor monaco-editor-webpack-plugin
```

配置 Webpack Config (`vue.config.js`):

```js
const MonacoWebpackPlugin = require('monaco-editor-webpack-plugin')
module.exports = defineConfig({
  transpileDependencies: true,
  configureWebpack: {
    plugins: [
      new MonacoWebpackPlugin({
        languages: ['javascript', 'typescript', 'python']
      })
    ]
  }
})
```

随后在 vue 文件的代码块中：

```ts
import * as monaco from 'monaco-editor'
``` 

即可引入 ESM 模块，使用 `monaco.xxx` 调用 API。

## Vue 中使用

```js
import MonacoEditor from '@/components/MonacoEditor/MonacoEditor.vue'
@Options({
  components: {
    MonacoEditor
  }
})
export default class HomeView extends Vue {
  // ... 
}
```

```html
<MonacoEditor :editor-option="option" ref="myeditor"> </MonacoEditor>
```

目前只支持 editor-option 一个 props，用于传入 editor 初始化的选项。

### 原生 Monaco Editor 对象的获取

以上面的 html 中的 `ref` 为例：

```js
const myEditor = this.$refs.myeditor as MonacoEditor
const editor = myEditor.getEditor()
```

此时 `editor` 即为 `monaco.editor.IStandaloneEditor` 实例，可以参照 [API Docs](https://microsoft.github.io/monaco-editor/api/interfaces/monaco.editor.IStandaloneCodeEditor.html) 进行调用 

## 设置断点功能

### 实现方法

断点是使用了 Monaco Editor 中的 Decoration 功能；更具体地说，是使用了 GlyphMargin 的 Decoration 功能。

1. 需要在 editor 的构建中，将 `option` 中的 `glyphMargin` 选项设置为 `True` ([API Docs](https://microsoft.github.io/monaco-editor/api/interfaces/monaco.editor.IStandaloneEditorConstructionOptions.html#glyphMargin))
2. 需要使用 `getAllDecorations()` 接口来获取 Decoration 的列表。([API Docs](https://microsoft.github.io/monaco-editor/api/interfaces/monaco.editor.ITextModel.html#getAllDecorations))
3. 需要使用 `deltaDecorations()` 接口来新建/删除 Decoration。 ([API Docs](https://microsoft.github.io/monaco-editor/api/interfaces/monaco.editor.IStandaloneCodeEditor.html#deltaDecorations))

### 功能

1. 鼠标放置行号左侧位置，会有一个较暗的红色圆形（CSS 中的 `monaco-editor-breakpoint-shadow` 类），移开后消失
  + 使用 `IStandaloneEditor.onMouseMove()` 设置监听鼠标移动事件
  + 使用 `IStandaloneEditor.onMouseLeave()` 设置监听鼠标移出编辑器事件
2. 鼠标点击行号左侧位置，会有一个较亮的红色圆形（CSS 中的 `monaco-editor-breakpoint` 类），移开后不消失
  + 使用 `IStandaloneEditor.onMouseDown()` 设置监听鼠标点击事件


### 接口

1. `getAllDecorationbyClass` 获取某一个 CSS 类的所有 Decoration，可以用来获取所有断点列表
2. `clearAllDecorationbyClass` 同上，但是清除
3. `addDecoration` `removeDecroation` 在某一行增加某个类的 Decoration
4. `existDecoration` 判断在某一行是否存在某个类的 Decoration


实现参考了 [这篇文章](https://zhengrenzhe.com/posts/monaco-editor-breakpoint/)

## 语言功能

### 实现方法

语言功能采用微软的 [Language Server Protocol](https://microsoft.github.io/language-server-protocol/) 框架进行实现。LSP 是微软伴随 vscode 开发的一套协议，旨在规定 IDE/编辑器和编程语言服务之间的通信，让编程语言服务能够给 IDE/编辑器提供语言功能。

虽然下面只说明 python 的实现方法，但事实上，LSP 就是为了支持多种语言而生。

#### 后端

后端需要有 python 对应的 server，以 websocket 协议暴露接口。使用 python 实现的 [python-lsp-server](https://github.com/python-lsp/python-lsp-server) 包。

1. 安装： `pip install "python-lsp-server[pylint, websockets]"`
2. 配置：详细配置稍后再补上，TBD
3. 运行：`pylsp --ws --port [port]` （ `[port]` 需要填写为数字端口号）

#### 前端

前端需要有 client 处理网络通信信息，与编辑器沟通。使用 npm 模块 [monaco-languageclient](https://github.com/TypeFox/monaco-languageclient) 与 npm 模块 [vscode-ws-jsonrpc](https://github.com/TypeFox/monaco-languageclient/tree/main/packages/vscode-ws-jsonrpc) 提供的功能完成实现。

两者的功能是：

1. monaco-languageclient 负责与 Monaco Editor 的对接 
  + 在用户进行操作的时候，通过 vscode-ws-jsonrpc 向后台发送请求
  + 完成对 server 返回的 LSP 语言服务内容的解析，并且通过
2. vscode-ws-jsonrpc 则负责使用 `websocket` ，以 jsonrpc 的形式实现 LSP 的底层协议

这里的实现参考了 monaco-languageclient 里面的 [示例](https://github.com/TypeFox/monaco-languageclient/tree/main/packages/examples/client) 。

> ⚠️ 在后面集成时，这里可能需要单独的一个容器作为 server。


### 功能

提供丰富的语言功能:

+ 自动补全
+ 错误提示
+ Ctrl + 点击跳转
+ 等等等等，TBD

## 语法高亮

使用 [TextMate](https://github.com/textmate/textmate) 相关功能替换 Monaco Editor 自带的 [Monarch](https://microsoft.github.io/monaco-editor/monarch.html) 高亮。

参考文章：

+ https://ubug.io/blog/workpad-part-5
+ https://programs.team/teach-you-how-to-use-the-vscode-theme-in-monaco-editor.html
