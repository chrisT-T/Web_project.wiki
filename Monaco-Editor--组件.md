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

## 获取 Monaco Editor 对象的方法：

以上面的 html 中的 `ref` 为例：

```js
const myEditor = this.$refs.myeditor as MonacoEditor
const editor = myEditor.getEditor()
```

此时 `editor` 即为 `monaco.editor.IStandaloneEditor` 实例，可以参照 [API Docs](https://microsoft.github.io/monaco-editor/api/interfaces/monaco.editor.IStandaloneCodeEditor.html) 进行调用 