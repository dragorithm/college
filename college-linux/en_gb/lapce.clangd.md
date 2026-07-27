# Lapce clangd Configuration

Lapce = Lightning-fast And Powerful Code Editor

clang = C Language Daemon

## Procedure Steps

1. Install the clangd package
2. Install the lapce-clangd plugin
3. Configure the plugin

## 1. Install the clangd Package

Distributions other than Arch GNU/Linux have not been personally tested.

### Arch GNU/Linux

```sh
#/usr/bin/env bash
pacman -S clang
```

> Note: `clangd` is included in the `clang` package.

### Windows 10

#### Method 1: Using Chocolatey

```cmd
choco install llvm
```

#### Method 2: Using Scoop

```cmd
scoop install llvm
```

#### Method 3: Download the Official Installer Directly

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

## 2. Install the lapce-clangd Plugin

1. Click the `Plugins` icon.
2. If `Available` is collapsed, click it to expand the `Available` section.
3. If there is no cursor blinking in `Search extensions`, click it.
4. Enter `clang`.
5. Find the plugin with the display name `C/C++ (clangd)` and author `panekj`.
6. Click `Install`.

![step 1 to 2](../statics/lapce-clangd/02-01.png)
![step 3](../statics/lapce-clangd/02-02.png)
![step 4 to 6](../statics/lapce-clangd/02-03.png)

## 3. Configure the Plugin

### Configure Local clangd

The lapce-clangd plugin downloads its own version by default; to use the system-installed clangd, additional configuration is required.

Check the path to clangd:

```sh
#!/usr/bin/env fish
which clangd
```

Edit `~/.config/lapce-stable/settings.toml` and set `serverPath` to the path of clangd:

```toml
[lapce-cpp-clangd.volt]
serverPath = '/usr/sbin/clangd'
```

### How the Plugin Works

```sh
#!/usr/bin/env fish
cd /tmp/
mkdir dragon
cd dragon
git clone https://github.com/panekj/lapce-cpp-clangd.git

# Default clangd version code
sed -n '30p' lapce-clangd/src/main.rs

# Code checking volt.serverPath and volt.clangdVersion
sed -n '123,147p' lapce-clangd/src/main.rs | cat

# Code for building the clangd download URL
sed -n '171,190p' lapce-clangd/src/main.rs | cat
```

Default clangd version:

```rs
const CLANGD_VERSION: &str = "20.1.0";
```

It first checks `volt.serverPath`; if it exists and is non-empty, it uses it directly and ignores `volt.clangdVersion`;
    otherwise, it falls back to checking `volt.clangdVersion`; if that exists and is non-empty, it uses it; otherwise, it uses the default version.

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

It checks whether clangd already exists; if not, it constructs the download URL based on the operating system and prepares to download it.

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

From the code, the following flowchart can be derived (border-width = 10):

![flow](./lapce-clangd/03-01.svg)
