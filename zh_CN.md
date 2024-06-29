# 入口
好吧，严格地讲，这个仓库只是一个库，封装了一些东西。
至于入口，你可以随便创建一个Lua文件，为了演示方便，我们就用`example.lua`
演示吧
```lua
local backup = require("bakup.bakup")
```
先把这一行写上总没错，目录应该长这样
```
├── bakup
│  ├── bakup.lua
│  ├── files.lua
│  ├── packages.lua
│  ├── types.lua
│  └── utils.lua
└── example.lua
```
至于 bakup 里面的文件，我们不去管它。
```lua
local t = bakup:new()
```
写个这个创建个对象，但似乎还不够。
# 配置
我们需要传入一个配置`BakupOption`，而且有一项是必需的。

例如，我是 Arch 那么我就需要写
```lua
local t = bakup:new({bakup.linux.pacman})
```
# 包
简单添加一点东西，

```lua
t:addPackage_list({
    { "package name" }, {...}
})
```
为了做样例，简单装个lua
```lua
t:addPackage_list({
    { "lua" }
})
简单说明一下，如果一次性要安装多个软件包而配置信息不变的话，可以这么写
```lua
t:addPackage_list({
    {"Package1", "Package2" ...},
    -- Config
})
```

```
好吧，就这些东西，安装一下。
```lua
t:install_packages()
```
在此之前，还可以更新一下
```lua
t:update()
```
# 样例文件展示
```lua
local backup = require("bakup.bakup")
local t = bakup:new({bakup.linux.pacman})

t:addPackage_list({
    { "lua" }
})
t:update()
t:install_packages()
```

# 所有函数表示
## 常量项
### SystemPackageManager
| 项名称 | 描述              | 值类型 |
|--------|-------------------|--------|
| pacman | archlinux包管理器 | table  |
## 配置项
### BakupOption
| 项名称   | 是否可选 | 值类型               | 描述         | 默认值 |
|----------|----------|----------------------|--------------|--------|
| [1]      | 必选     | SystemPackageManager | 系统包管理器 |        |
| Download | 可选     | DownloaderOption     | 下载项配置   | 见下   |
### DownloaderOption
| 项名称     | 是否可选 | 值类型          | 描述       | 默认值 |
|------------|----------|-----------------|------------|--------|
| Downloader | 可选     | DownloadOoption | 下载器配置 | 见下   |
| Git        | 可选     | GitOption       | Git配置    | 见下   |
| thread     | 可选     | boolean         | 启用多线程 | true   |
### DownloadOption
| 项名称    | 是否可选 | 值类型           | 描述         | 默认值 |
|-----------|----------|------------------|--------------|--------|
| app       | 必选     | string           | 下载程序     | curl   |
| arguments | 可选     | string或string[] | 下载程序参数 | -O %s  |
### GitOption
| 项名称 | 是否可选 | 值类型           | 描述        | 默认值 |
|--------|----------|------------------|-------------|--------|
| depth  | 可选     | integer          | Git克隆深度 | 1      |
| 参数   | 可选     | string或string[] | Git参数     |        |
### Package
| 项名称     | 是否可选 | 值类型             | 描述                                |
|------------|----------|--------------------|-------------------------------------|
| [1]        | 必选     | string             | 包名字                              |
| path       | 可选     | string             | 本地包地址。若写入，则定义为本地包  |
| version    | 可选     | string             | 版本                                |
| dependence | 可选     | function或boolean  | 若为true,则调用config和file的配置项 |
| config     | 可选     | function或string[] | 配置函数或命令组                    |
| file       | 可选     | string             | 单独的lua文件配置                   |
### File
| 项名称 | 是否可选 | 值类型 | 描述             |
|--------|----------|--------|------------------|
| [1]    | 必选     | string | 下载文件地址     |
| [2]    | 可选     | string | 下载文件保存地址 |
| branch | 可选     | string | Git克隆分支      |
## 函数项
### bakup.lua
```lua
require("bakup.bakup")
```
| 函数名称         | 参数              | 描述               |
|------------------|-------------------|--------------------|
| new              | BakupOption, 自身 | 返回新对象         |
| addPackage_list  | Package[]         | 添加包表单         |
| addGit_list      | File[]            | 添加Git项目        |
| addFile_list     | File[]            | 添加常规下载项目   |
| update           |                   | 升级软件包         |
| download_files   |                   | 下载项目、克隆仓库 |
| install_packages |                   | 安装所有软件包     |
| config_packages  |                   | 配置所有软件包     |
