
# Week1 实验报告

## 1. 实验任务

本周实验旨在搭建机器人项目所需的 Linux 开发环境，并掌握基本的编程、调试、版本管理及技术文档编写方法。

主要任务：

- 安装 Ubuntu 并完成系统基础配置。
- 搭建 VSCode 和 C++ 开发环境。
- 完成程序编译、运行及 GDB 调试。
- 使用 Git 管理代码并上传至 GitHub。
- 使用 Markdown 记录实验过程。

### 实验环境

| 项目 | 配置 |
| --- | --- |
| 宿主系统 | macOS |
| 虚拟机 | UTM |
| 操作系统 | Ubuntu 20.04.6 LTS |
| 系统架构 | ARM64 |
| VSCode | 1.148.0 |
| GCC / G++ | 9.4.0 |
| GDB | 9.2 |
| Python | 3.8.10 |
| Git | 2.25.1 |
| CMake | 3.16.3 |

由于 Apple Silicon 的硬件架构限制，本次采用 UTM 虚拟机替代原生双系统安装，替代方案仍需老师确认。

## 2. 实现过程

### 2.1 Ubuntu 系统部署

通过 UTM 安装 Ubuntu 20.04 ARM64 系统，完成 EFI、SWAP 和 EXT4 磁盘分区配置，并安装图形桌面环境。

使用以下命令验证系统状态：

```bash
lsb_release -a
uname -m
lsblk -f
swapon --show
```

验证结果：

- Ubuntu 20.04.6 LTS 正常启动。
- 系统架构为 aarch64。
- 磁盘分区及交换空间正常。
- 图形桌面能够正常使用。

![系统版本验证](images/01_ubuntu.png)

![磁盘分区验证](images/02_partition.png)

![Ubuntu图形桌面](images/03_desktop.png)

### 2.2 Linux 基础环境配置

通过 macOS 终端建立 SSH 连接：

```bash
ssh student@192.168.64.2
```

将软件源更换为清华大学 Ubuntu Ports 镜像源，并更新软件包索引。

```bash
sudo apt update
```

![清华换源结果](images/04_mirror.png)

安装并检查 Git、Vim、Curl、GCC、G++、Make、GDB 和 CMake 等开发工具。

各工具均能够正常返回版本信息，基础开发环境配置成功。

![开发工具验证](images/05_environment.png)

### 2.3 VSCode 开发环境

安装 Linux ARM64 版本的 VSCode：

```bash
sudo apt install ./vscode.deb
```

配置 C/C++、Python、Pylance、CMake Tools 等扩展，并检查安装结果。

```bash
code --version
code --list-extensions
```

![VSCode环境验证](images/06_vscode.png)

### 2.4 C++ 编译与调试

在 Week1 工作目录中创建 hello.cpp：

```cpp
#include <iostream>

int main() {
    std::cout << "Hello World!" << std::endl;
    return 0;
}
```

编译并执行程序：

```bash
g++ -g hello.cpp -o hello
./hello
```

终端成功输出 Hello World!。

![C++运行结果](images/07_hello.png)

随后使用 VSCode 与 GDB 进行调试：

| 测试项目 | 验证结果 |
| --- | --- |
| 程序编译 | 成功生成可执行文件 |
| 程序运行 | 正确输出 Hello World! |
| 断点调试 | 程序在指定位置暂停 |
| Step Over | 当前执行位置正常移动 |
| 继续运行 | 程序正常结束 |

![断点暂停](images/08_breakpoint.png)

![单步执行](images/09_step.png)

### 2.5 Git 版本控制

配置个人 Git 用户身份，并完成本地仓库初始化及首次提交。

```bash
git init
git add hello.cpp
git commit -m "Add Hello World program"
git log --oneline
```

首次提交编号：`7c57060`。

![Git提交记录](images/10_git.png)

创建 GitHub 私有仓库并建立远程连接：

```bash
git remote add origin https://github.com/chl0412/week1.git
git branch -M main
git push -u origin main
```

通过个人访问令牌完成身份验证，成功将本地代码上传至 GitHub。

![远程仓库上传结果](images/11_push.png)

### 2.6 Markdown 文档编写

使用 Markdown 的标题、列表、表格、代码块及图片引用等语法组织实验记录。

通过 VSCode 的 Markdown 预览功能检查文档显示效果，实现实验过程与运行结果的统一记录。

## 3. 实验问题与解决方法

### 3.1 软件源检查

检查软件源时误将 grep 输入为 rep，导致命令执行失败。修正命令后发现软件源仍指向 Ubuntu 官方地址，随后完成清华换源并验证更新结果。

### 3.2 工作目录打开失败

VSCode 的 Select Folder 操作无响应，具体原因尚未确定。改用终端直接打开工作目录：

```bash
code --new-window ~/Week1
```

成功进入工作区并完成编程操作。

### 3.3 GitHub 身份验证失败

首次上传代码时出现 Authentication failed。

GitHub 不支持使用普通账户密码进行 HTTPS Git 上传。创建具有指定仓库读写权限的个人访问令牌后，重新执行 git push，成功完成上传。

### 3.4 中文输入问题

Ubuntu 中文输入环境尚未配置完成，因此暂时采用英文文件名，并通过复制粘贴完成中文报告编写。

## 4. 总结与心得

本次实验完成了从操作系统部署、开发环境配置到程序运行、调试及代码上传的基本开发流程。

通过实践，我理解了编译器与调试器的区别，以及 Git 工作区、暂存区、本地仓库和远程仓库之间的关系。

相比单纯安装软件，我认为验证每个工具是否正常运行更加重要。实验中出现的命令错误和身份验证问题，也让我认识到阅读终端输出及定位错误原因的重要性。

本周建立的 Linux、C++ 和 Git 开发环境，将为后续 RTAB-Map 建图及自主导航项目提供基础支持。
