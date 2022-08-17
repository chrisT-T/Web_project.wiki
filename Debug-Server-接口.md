Debug Server 的 API 只由主程序调用，不对前端开放。前端需要调用 Flask 主程序（这部分通过 `import` 的方式，从 `python_debugger.py` 中引入）。

## POST 请求

使用 POST 请求时，`token` 字段填写 socket.id，初始化 debugger 时，不需要为其分配一个唯一的 token。

所有 POST 请求的格式均为 json。


### 开始调试

```py
@app.route('/pdb/debug', methods=['POST'])
def start_debug():
```

参数：
```
{
    token: string,
    filepath: string
}
```

### 执行 PDB 命令

```py
@app.route('/pdb/runcmd', methods=['POST'])
def runcmd():
```

参数:

```
{ 
  token: string, 
  cmd: string 
}
```

返回值:
```
{
  runflag: bool
}
```
表示命令是否被执行，注意不需要输入换行符。

### 获取当前 PDB 中程序运行栈的信息

```py
@app.route('/pdb/curframe', methods=['POST'])
def get_current_frame():
```

参数:

```
{ 
  token: string, 
}
```

返回值：

```
{
    'dirname': string,
    'filename': string,
    'file_listing': string,
    'current_line': int,
    'breakpoints': [int],
    'globals': string,
    'locals': string
}
```

### 获取程序调用栈信息

```py
@app.route('/pdb/getstack', methods=['POST'])
def getStack():
```

参数：
```json
{
    token: string
}
```

返回值: List of string

### 获取当前函数名称

```py
@app.route('/pdb/getfunc', methods=['POST'])
def getFunc():
```

参数：

```
{
    token: string
}
```

返回值: List of string

## SocketIO 的连接与断开

### 连接：`connect`

连接时会新建一个 PdbExt 类的实例，并将其（Pdb）输入输出用管道暴露

### 断开：`disconnect`



## SocketIO 事件

### 调试结束：`pdb_quit`

```py
socketio.emit("pdb_quit", {'token': token}, namespace="/pdb")
```

### 非正常退出：`pdb_terminated`

```py
socketio.emit("pdb_terminated", { 'token': key }, namespace="/pdb")
```

### PDB 新增输出：`pdb_output`

```py
socketio.emit("pdb_output", {"consoleOutput": output, 'token': token}, namespace="/pdb", to=token)
```