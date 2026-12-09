# Lapce clangd 配置

Lapce = Lightning-fast And Powerful Code Editor

clang = C Language Daemon

## 过程步骤

1. 安装 clangd 软件包
2. 安装 lapce-clangd 插件
3. 配置插件

## 1. 安装 clangd 软件包

除了 Arch GNU/Linux 外的发行版没有亲自测试过

### Arch GNU/Linux

```sh
#/usr/bin/env bash
pacman -S clang
```

> 注: `clangd` 包含在 `clang` 软件包中

### Windows 10

#### 方式一: 使用 Chocolatey

```cmd
choco install llvm
```

#### 方式二: 使用 Scoop

```cmd
scoop install llvm
```

#### 方式三: 直接下载官方安装包

<https://github.com/clangd/clangd/releases>

### Red Hat GNU/Linux

```sh
#/usr/bin/env bash
dnf install clang-tools-extra
```

### SUSE GNU/Linux

```sh
#/usr/bin/env bash
zypper install clang-tools
```

### Debian GNU/Linux

```sh
#/usr/bin/env bash
apt install clangd
```

### Void GNU/Linux

```sh
#/usr/bin/env bash
xbps-install clang-tools-extra
```

### Clear GNU/Linux

```sh
#/usr/bin/env bash
swupd bundle-add llvm
```

### OpenBSD

```sh
#/usr/bin/env bash
pkg_add llvm
pkg_add clang-tools-extra
```

### FreeBSD

```sh
#/usr/bin/env bash
pkg_add llvm
pkg_add clang-tools-extra
```

### Illumos

```sh
#/usr/bin/env bash
pkg install llvm/clang-tools-extra
```

## 2. 安装 lapce-clangd 插件

1. 点击 `Plugins` 图标
2. 如果 `Available` 是收起的, 则点击, 展开 `Available` 的内容
3. 如果 `Search extensions` 中没有光标闪烁, 则点击
4. 输入 `clang`
5. 查找显示名称是 `C/C++ (clangd)`, 作者是 `panekj` 的插件
6. 点击 `Install`

![step 1 to 2](../statics/lapce-clangd/02-01.png)
![step 3](../statics/lapce-clangd/02-02.png)
![step 4 to 6](../statics/lapce-clangd/02-03.png)

## 3. 配置插件

### 配置本地 clangd

lapce-clang 插件缺省会自动下载, 要使用系统自带的 clangd 需要进行额外配置,

查看 clangd 的路径

```sh
#!/usr/bin/env fish
which clangd
```

编辑 `~/.config/lapce-stable/settings.toml`, 将 serverPath 的值填入 clangd 的路径

```toml
[lapce-cpp-clangd.volt]
serverPath = '/usr/sbin/clangd'
```

### 插件的工作方式

```sh
#!/usr/bin/env fish
cd /tmp/
mkdir dragon
cd dragon
git clone https://github.com/panekj/lapce-cpp-clangd.git

# 缺省 clangd 版本的代码
sed -n '30p' lapce-clangd/src/main.rs

# 检查 volt.serverPath 和 volt.clangdVersion 的代码
sed -n '123,147p' lapce-clangd/src/main.rs | cat

# clangd 构建下载链接的代码
sed -n '171,190p' lapce-clangd/src/main.rs | cat
```

缺省 clangd 版本

```rs
const CLANGD_VERSION: &str = "20.1.0";
```

优先检查 volt.serverPath, 如果存在且非空则直接使用并忽略 volt.clangdVersion;
否则回退检查 volt.clangdVersion, 如果存在且非空则使用它, 否则使用缺省版本

```rs
  if let Some(volt) = volt
    && let Some(server_path) = volt.get("serverPath").and_then(Value::as_str)
    && !server_path.is_empty()
  {
    let cmd = format!("{server_path} {}", server_args.join(" "));
    let server_uri = Url::parse(&format!("urn:{server_path}"))?;
    PLUGIN_RPC.start_lsp(
      server_uri,
      server_args,
      document_selector,
      params.initialization_options,
    );
    return Ok(cmd);
  }

  let mut clangd_version = CLANGD_VERSION;
  if let Some(volt) = volt
    && let Some(clangd_ver) = volt.get("clangdVersion").and_then(Value::as_str)
  {
    let clangd_ver = clangd_ver.trim();
    if !clangd_ver.is_empty() {
      clangd_version = clangd_ver;
    }
  }
  debug(format!("Requested clangd-{clangd_version}"));
```

检查 clangd 是否已存在, 若不存在则根据操作系统构建下载 URL 准备下载

```rs
  if !server_path.exists() {
    debug(format!("Downloading clangd-{clangd_version}"));

    // if buf.trim().is_empty() || buf.trim() != clangd_version {
    //   if buf.trim() != clangd_version {
    //     fs::remove_dir_all(&server_path)?;
    //   }

    let zip_file = match VoltEnvironment::operating_system().as_deref() {
      | Ok("macos") => PathBuf::from(format!("clangd-mac-{clangd_version}.zip")),
      | Ok("linux") => PathBuf::from(format!("clangd-linux-{clangd_version}.zip")),
      | Ok("windows") => PathBuf::from(format!("clangd-windows-{clangd_version}.zip")),
      | Ok(v) => return Err(anyhow!("Unsupported OS: {}", v)),
      | Err(e) => return Err(anyhow!("Error OS: {}", e)),
    };

    let download_url = format!(
      "https://github.com/clangd/clangd/releases/download/{clangd_version}/{}",
      zip_file.display()
    );
```

根据代码可得以下流程图 (border-width = 10)

![flow](./lapce-clangd/03-01.svg)

```mermaid
graph LR
    A[检查 volt 配置] --> B{serverPath 存在且非空?}
    B -->|TRUE| C[直接运行本地 clangd]
    B -->|FALSE| D[进入下载流程]
    D --> E{clangdVersion 存在且非空?}
    E -->|TRUE| F[下载指定版本 clangd]
    E -->|FALSE| G[下载 clangd 20.1.0]
```
