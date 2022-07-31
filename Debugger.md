## Debugger API

**执行 PDB 命令**

```py
@app.route('/pdb/runcmd', methods=['POST'])
def runcmd():
```

参数:

```json
{ 
  token: string, 
  cmd: string 
}
```

返回值:
```json
{
  runflag: bool
}
```
表示命令是否被执行，注意不需要输入换行符。

**获取当前 PDB 的信息**
```py
@app.route('/pdb/curframe', methods=['POST'])
def get_current_frame():
```

参数:

```json
{ 
  token: string, 
}
```

返回值：

```json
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

