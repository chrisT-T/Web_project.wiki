将 Monaco Editor 的 ESM 组件版本封装成了 Vue 组件，代码位于 `src/components/MonacoEditor/MonacoEditor.vue` 中。

## 引入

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

## 设置断点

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
