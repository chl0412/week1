# Week1 C++ 实验

## 1. 项目说明

本项目用于验证 C++ 开发环境、程序编译、
运行及 GDB 基础调试功能。

## 2. 开发环境

- Ubuntu 20.04 LTS
- ARM64
- G++ 9.4.0
- GDB 9.2
- Visual Studio Code

## 3. 环境依赖

```bash
sudo apt update
sudo apt install build-essential gdb
```

## 4. 编译与运行

进入 hello.cpp 所在的 code 目录，执行：

```bash
g++ -g hello.cpp -o hello
./hello
```

预期输出：

```text
Hello World!
```

## 5. GDB 调试

```bash
gdb ./hello
```

常用调试命令：

- break main：设置断点
- run：启动程序
- next：单步执行
- continue：继续运行
- quit：退出调试

## 6. 文件说明

- hello.cpp：C++ 程序源代码
- README.md：环境依赖及运行说明

完整实验报告位于 doc 目录，实验截图位于 imgs 目录。
