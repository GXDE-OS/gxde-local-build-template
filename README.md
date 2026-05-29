# gxde-local-build-template
脚本模板，用于在本地生成供调试的DEB包

# 如何使用
## 初次使用的配置
1. 把`build-deb`复制到项目的根目录。
2. 在开始使用之前，您需要为您的项目配置脚本。您需要修改的auto_install_deps()函数。在此函数中有一行`sudo apt install`指令（约位于第130行的位置），该函数用于安装deb包构建时需要的所有依赖，当前只安装必要的工具链，您需要根据项目实际工具链填写缺失的包。

## 正常使用`build-deb`脚本
* **用法**: `./build_deb <选项>`
* **选项**:
    * **`-b`, `--binary`**: 仅构建二进制包（也就是跳过源码包）
    * **`-s`, `--source`**: 构建时同时构建源码包
    * **`-d`, `--install-deps`**: 安装构建依赖
    * **`-c`, `--clean`**: 仅清理构建产物
    * **`-h`, `--help`**: 打印帮助信息

示例用法：
```bash
$ ./build-deb    # 仅构建二进制包（也就是跳过源码包）
```

```bash
$ ./build-deb -b    # 仅构建二进制包（也就是跳过源码包）
```

# 产物位置
构建产物应位于项目根目录的上级

例如，假设源码位于`/home/char/repositories/test/`，则构建产物应位于`/home/char/repositories/xxx.deb`.

```bash
char@wldev: ~repositories/test$ ls
build-deb  debian  LICENSE  Makefile  README.md  src
char@wldev: ~repositories/test$ cd ..
char@wldev: ~repositories$ ls
test
test_1.0.0_amd64.buildinfo
test_1.0.0_amd64.changes
test_1.0.0_amd64.deb
test_1.0.0_amd64.deb
```

# 许可证
Copyright (C) 2026 CharOfString

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program.  If not, see <https://www.gnu.org/licenses/>.