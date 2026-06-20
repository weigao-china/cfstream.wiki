# cfstream Wiki

> English version: [Home](Home)

欢迎来到 **cfstream** 官方 Wiki。

`cfstream` 是一个轻量级的 C/C++ 头文件库，用于更方便地进行文件输入输出重定向。它提供了简单的接口，用于重定向标准输入输出流、使用独立的 C++ 文件流，以及获取当前库版本。

本 Wiki 会提供 cfstream 的详细文档，包括使用教程、API 参考、示例代码、版本历史和常见问题。

## 项目概览

cfstream 当前提供两个头文件：

| 文件 | 语言 | 说明 |
|---|---|---|
| `cfs.hpp` | C++ | C++ 接口，支持 `cfs` 命名空间，并提供独立的 `cfs::cin` / `cfs::cout` |
| `cfs.h` | C | C 接口，用于简单的标准输入输出重定向 |

cfstream 适合以下场景：

- 算法竞赛
- 本地文件测试
- 简单的文件输入输出重定向
- 需要轻量级文件流辅助工具的小型 C/C++ 项目

## 当前版本

当前版本：**1.3.0**

详细版本更新记录请查看：

- [版本历史](Version-History-zh-CN)

## 文档导航

如果你是第一次使用 cfstream，建议从这里开始：

- [快速开始](Getting-Started-zh-CN)

如果你想查看不同语言的具体用法：

- [C++ 用法](Cpp-Usage-zh-CN)
- [C 用法](C-Usage-zh-CN)

如果你想查看完整函数说明：

- [API 参考](API-Reference-zh-CN)

如果你想查看实际代码示例：

- [示例代码](Examples-zh-CN)

如果你遇到问题或想了解常见注意事项：

- [常见问题](FAQ-zh-CN)

## 快速链接

- [项目仓库](https://github.com/weigao-china/cfstream)
- [版本发布](https://github.com/weigao-china/cfstream/releases)
- [问题反馈](https://github.com/weigao-china/cfstream/issues)

## 说明

README 用于快速介绍项目，而 Wiki 用于提供更完整、更详细的文档。

如果你只是想快速了解 cfstream 是什么，可以先阅读仓库 README。  
如果你想了解每个函数的具体行为、参数含义和使用细节，请继续阅读本 Wiki。