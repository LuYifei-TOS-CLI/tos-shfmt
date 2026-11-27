# shfmt for TerraMaster TOS

使用 `shfmt` 格式化 POSIX Shell 和 Bash 等脚本。上游开发者为 Daniel Martí and the mvdan/sh contributors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-shfmt/releases)

用两个空格缩进，先预览格式化差异。确认后使用第二条命令写回脚本。

```sh
shfmt -i 2 -d ./backup.sh
shfmt -i 2 -w ./backup.sh
```

## 隐私与来源

命令在 TNAS 上读取本地脚本文本。预览差异输出到终端，`-w` 会改写指定的本地脚本。

可以通过应用中心卸载命令。TOS 安装包按 soarpkgs 版本清单校验上游 Linux 可执行文件的 SHA-256，并随包提供许可证。 [上游项目](https://github.com/mvdan/sh) · [对应上游源码](https://github.com/mvdan/sh/tree/v3.14.1)
